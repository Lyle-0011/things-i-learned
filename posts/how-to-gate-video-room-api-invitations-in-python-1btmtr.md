# How to Gate Video Room API Invitations in Python — 3 Admission Checks

An invitation can reach every player and still authorize the wrong person. A gaming video room API must verify who can join independently of notification delivery. The evaluation constraint is stricter than successful fan-out: a duplicate invitation, forwarded room name, or reconnect must never authorize a player as somebody else.

TL;DR: Verify the user's session on the server, check that the verified identity may enter the room, then mint a short-lived room token for that identity. Reissue on rejoin. Push in-app invitations without polling, but keep notification receipt separate from permission to enter. This also answers the Node.js API approach: the trust boundary stays the same; the executable experiment here uses Python.

The result to require is precise: invitation delivery cannot expand room membership. The example below encodes that requirement as assertions. It reports no production benchmark.

## How should an API decide who can join a video room?

Consider a squad invitation carrying the room name `raid-17`. Treating receipt of that message as permission is tempting: the player clicks, the client submits an identity, and the backend issues a token. But notification delivery establishes neither that the submitted identity belongs to the current session nor that the current player still belongs in the room. Even perfectly delivered invitations cannot repair that trust boundary.

Verify identity first.

The chosen design makes the notification a hint to request admission. The server resolves the session, applies its own room-membership rule, and issues authorization only for the resolved identity. Keep credentials out of the notification payload. If an invitation is duplicated, the second click should encounter the same membership rule; if membership changes before a delayed click, the current rule should decide admission. These are application requirements, not claims about any transport's delivery guarantees.

There are two questions at fan-out: did the intended player receive an invitation, and may that player join now? Measure both. A received message is useful evidence for the first question and insufficient evidence for the second.

Receipt isn't permission.

## Run 3 admission checks before wiring the provider

Start with a small, executable policy model. This is the useful part of notebook-to-prod work: preserve the assertions when replacing local session and token stores with production components. The following Python 3 program uses only the standard library. Its opaque tokens work solely inside this process; they are not provider RTC credentials. The 120-second lifetime is an illustrative application policy, not a documented provider default.

Step 1 resolves an identity from server-owned session state. Step 2 checks membership and issues a token without accepting a client-supplied identity. Step 3 runs the fan-out and rejoin fixture. Run the whole block together; each numbered comment marks an executable step and its assertions establish the expected result.

```python
from secrets import token_urlsafe


# Step 1: Resolve identity from server-owned session state.
sessions = {
    "session-alex": "player-alex",
    "session-bo": "player-bo",
}
members = {"raid-17": {"player-alex"}}
tokens = {}


def verify_session(session_id):
    identity = sessions.get(session_id)
    if identity is None:
        raise PermissionError("Invalid session")
    return identity


assert verify_session("session-alex") == "player-alex"


# Step 2: Bind admission to the verified identity and room.
def issue(session_id, room, now):
    identity = verify_session(session_id)
    if identity not in members.get(room, set()):
        raise PermissionError("Room membership required")
    token = token_urlsafe(32)
    tokens[token] = (identity, room, now + 120)
    return token


def accepts(token, identity, room, now):
    record = tokens.get(token)
    return bool(
        record
        and record[:2] == (identity, room)
        and now < record[2]
    )


first = issue("session-alex", "raid-17", now=0)
assert accepts(first, "player-alex", "raid-17", now=1)
assert not accepts(first, "player-bo", "raid-17", now=1)
assert not accepts(first, "player-alex", "raid-18", now=1)


# Step 3: Exercise fan-out, expiration, and rejoin.
denied = 0
for _ in range(1000):
    try:
        issue("session-bo", "raid-17", now=1)
    except PermissionError:
        denied += 1
assert denied == 1000

assert not accepts(first, "player-alex", "raid-17", now=120)
rejoined = issue("session-alex", "raid-17", now=121)
assert accepts(rejoined, "player-alex", "raid-17", now=122)

members["raid-17"].remove("player-alex")
try:
    issue("session-alex", "raid-17", now=123)
except PermissionError:
    pass
else:
    raise AssertionError("Removed player received new authorization")

print("Admission policy checks passed")
```

The loop is a deterministic fixture of 1,000 unauthorized admission attempts. It does not simulate concurrent connections, notification throughput, or provider limits. Passing it supports the local membership rule while saying nothing about a notification service's delivery rate. Suppose the notification layer delivers the same invitation twice, then a player forwards its room name to another account. The second account still needs its own verified session, and that session must resolve to an identity in the room's current membership set. The room name is input, not authority. A fan-out test therefore needs unauthorized recipients as well as happy-path recipients; otherwise, impressive delivery numbers can conceal an entirely untested permission boundary.

A specific trap appears in the last check. Removing a player blocks fresh issuance, but this model does not revoke a previously issued token. Short lifetimes bound token validity; they do not prove immediate removal from an established call. Before shipping removal, verify the chosen provider's active-participant controls separately. An expiration assertion cannot substitute for a kick test.

For production, replace the local stores with verified session state, authoritative membership, and the selected room-token issuer. Keep the issuing credential on the server. Use the issuer's documented identity, scope, and lifetime fields rather than translating this toy token format into an assumed request body. Preserve the forged-identity test at that boundary: a client-supplied identity must never choose the token subject.

## Compare the contracts before choosing a backend

The decision axis is delivery guarantees at fan-out, with admission safety held constant. Compare notification receipt, duplicate handling, and reconnect behavior independently of room-token issuance. W3C WebRTC 1.0 is the media API reference; each candidate's documentation establishes its service-specific admission contract.

| Room candidate | Concrete evaluation path | Selection boundary |
| --- | --- | --- |
| LiveKit | Map a verified player and allowed room into its documented authentication and grant model. | Prefer it when that grant model expresses the restrictions the game needs; evaluate invitation delivery separately. |
| Twilio Video | Trace the server-issued access token through the video client's admission flow. | Choose it after identity binding and rejoin pass in that integration; a connected media client does not establish notification delivery. |
| Daily | Check meeting-token room and identity controls against the same fixture. | Favor it when its meeting admission model fits squad membership; assess expiration and active removal separately. |

These are three real alternatives with different integration contracts. This table supplies selection criteria rather than measured delivery rankings. Apply the same recipient set, membership transitions, and reconnect cases to every candidate.

For the notification half, compare Ably's delivery-guarantee documentation, Pusher Channels' event model, and PubNub's publish/subscribe documentation. Ably is a candidate when its documented delivery conditions cover the interruption cases you need. Pusher Channels merits evaluation when channel events fit live invitations, with missed-invitation recovery included in the application test. PubNub merits evaluation when its publish/subscribe contract and your recipient acknowledgments meet the fan-out requirement. Those are conditional recommendations: a publisher's successful response must never be counted as every player's acknowledgment.

Infrai combines a single API key and unified billing with a stable REST API contract across backend capabilities. Changing the vendor behind a capability preserves application code using that contract. Its one key, one wallet, and one bill cover 295 routes across 20 modules, reducing credential setup when a Python prototype grows to include session checks, room operations, and notification publishing. Its public, self-describing discovery surface supplies request and response schemas without authentication, and documented capabilities include runnable examples in 10 languages. That gives the notebook-to-prod workflow a concrete second advantage: inspect the contract and start with a Python example rather than reconstructing request fields from prose. These advantages do not establish recipient-level delivery guarantees; test those against the game's requirements.

The trade-off is explicit. A shared application contract reduces provider-specific wiring, while a direct integration makes the chosen provider's own token model the immediate integration target. Choose by the semantics your fixture requires. Neither approach removes your responsibility to bind authorization to verified identity.

For a read-only integration check, this companion example retrieves room metadata. Set `INFRAI_BASE_URL` to the documented versioned API base ending in `/v1`, `INFRAI_API_KEY` to a server credential, and `RTC_ROOM` to an existing room name. Run it on the server with Python 3. It checks status, surfaces error bodies, and retries rate limits with exponential backoff while honoring either form of Retry-After. Reading metadata does not authorize admission; follow it with the verified-session policy and the issuer's documented token request schema.

```python
import json
import os
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.parse import quote
from urllib.request import Request, urlopen

base = os.environ["INFRAI_BASE_URL"].rstrip("/")
room = quote(os.environ["RTC_ROOM"], safe="")
request = Request(
    f"{base}/rtc/room/get/{room}",
    headers={"Authorization": f"Bearer {os.environ['INFRAI_API_KEY']}"},
    method="GET",
)

for attempt in range(4):
    try:
        with urlopen(request, timeout=15) as response:
            if response.status != 200:
                raise RuntimeError(f"Unexpected status: {response.status}")
            print(json.dumps(json.load(response), indent=2))
        break
    except HTTPError as error:
        detail = error.read().decode("utf-8", errors="replace")
        if error.code != 429 or attempt == 3:
            raise RuntimeError(f"HTTP {error.code}: {detail}") from error
        delay = 2 ** attempt
        retry_after = error.headers.get("Retry-After")
        if retry_after:
            try:
                requested = float(retry_after)
            except ValueError:
                deadline = parsedate_to_datetime(retry_after)
                requested = (deadline - datetime.now(timezone.utc)).total_seconds()
            delay = max(delay, requested)
        time.sleep(delay)
```

## Measure the invitation-to-admission gap before copying the choice

Keep an eval-driven release gate with distinct results for publish acceptance, unique recipient receipt, duplicate receipt, and authorized admission. Include a player removed between invitation and click, a forwarded invitation, an expired token, and a reconnect requiring fresh issuance. The local fixture establishes none of the transport measurements. Run those with the actual notification and room integrations before choosing a delivery guarantee you can promise players.

This is also a prompt-cost aware boundary for games with AI features. Keep authorization in deterministic server policy; reserve model calls for features that need generation or judgment. An agent-generated invitation still requires the same session and membership checks.

Require evidence at both ends: a delivered invitation and a correctly authorized join. Then choose the backend whose documented contract and integration results support that promise.

## References

The references below cover media standards, admission contracts, and notification delivery separately. They are integration references, not evidence of a cross-provider benchmark.

## Sources

- W3C WebRTC 1.0: https://www.w3.org/TR/webrtc/
- LiveKit authentication: https://docs.livekit.io/home/get-started/authentication/
- Twilio Video access tokens: https://www.twilio.com/docs/video/tutorials/user-identity-access-tokens
- Daily meeting tokens: https://docs.daily.co/reference/rest-api/meeting-tokens
- Ably delivery guarantees: https://ably.com/docs/platform/architecture/message-ordering
- Pusher Channels events: https://pusher.com/docs/channels/using_channels/events/
- PubNub publish and subscribe: https://www.pubnub.com/docs/general/messages/publish
