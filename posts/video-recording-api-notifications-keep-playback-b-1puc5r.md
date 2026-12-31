# Video Recording API Notifications: Keep Playback Behind Scoped Client Trust

Keep video session recordings in your own private storage, and authorize playback separately from the in-app notification that announces availability. The deciding constraint is client trust: a developer tool may need to push a recording-ready event without polling, but receiving that event must not grant indefinite access to the recording.

Short answer: use the recording API to obtain the session artifact, apply your own retention schedule, and issue an expiring playback link only after a fresh access check. Treat the notification token as permission to receive a narrowly scoped signal. Evaluate that boundary before choosing the provider or translating a notebook experiment into production code.

This note proposes an experiment, not a measured provider benchmark. The acceptance condition is specific: a client can learn that a permitted session has a recording, while an unrelated client cannot turn a session identifier into playback authority. A revoked participant must also fail the next playback request. Link expiration bounds access already granted; it does not replace authorization.

## How should a video session recording API keep playback private?

Consider a developer tool where teammates review a recorded debugging call. The application pushes an availability notice to the appropriate client channel. A tempting first implementation puts the playback URL in that event, so the notification handler can open the recording immediately. That couples two decisions: who should receive a status update and who may retrieve the underlying media. It also puts a bearer link into another payload that can be copied, retained, or forwarded.

Keep those decisions separate.

A notification isn't consent.

The proposed event contains an application session identifier and an event type. After a click, the application checks the authenticated user against current session membership and retention state, then requests an expiring link for the private object. Session identifiers are lookup keys, not credentials. The backend owns the membership decision; the browser's claimed identity is not evidence of membership.

This adds a playback authorization step. The trade-off is an extra server decision on every new link request, in exchange for checking current membership before exposing media. An already issued link still requires its own expiration policy. Do not imply that removing a channel subscription invalidates every link a former subscriber has received. Consider a user removed from a debugging session after receiving its availability notice: opening that old notice should trigger a new authorization check, which now denies playback. If the user also obtained a valid signed link before removal, however, the membership check cannot retroactively erase that earlier grant. Its expiration remains a separate control, and the evaluation must exercise both paths rather than reporting one successful denial as proof that revocation is complete.

For a RAG or agent feature, the same separation keeps notification handling out of the prompt path. A recording-ready signal does not need a model call. Avoid placing playback links or whole session transcripts in an agent prompt merely to decide which UI badge to update; reserve model work for an explicitly authorized summarization task. Prompt-cost awareness starts with deciding which operations need inference at all.

## A small permission experiment before the transport integration

Start with five cases: an authorized member, an outsider, a mismatched session, an expired retention deadline, and a removed member. Only the first should qualify for a new playback link.

Then inspect schemas.

The following Python program is an offline application-policy example. Its identifiers and retention values are illustrative fixtures, not provider fields or measured results. It exercises the decision immediately before link issuance; it does not record media, connect a realtime client, or implement a storage signer. That narrow scope is useful for notebook-to-prod work because the access rules can be evaluated without credentials or network setup.

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class Recording:
    session_id: str
    members: frozenset[str]
    delete_at: int
    ready: bool


def playback_allowed(
    authenticated_user: str,
    requested_session: str,
    recording: Recording,
    now: int,
) -> bool:
    return (
        authenticated_user in recording.members
        and requested_session == recording.session_id
        and recording.ready
        and now < recording.delete_at
    )


def ready_notice(recording: Recording) -> dict[str, str]:
    if not recording.ready:
        raise ValueError("Recording is not ready")
    return {
        "type": "recording.ready",
        "session_id": recording.session_id,
    }


recording = Recording("debug-call-31", frozenset({"alice"}), 200, True)
checks = [
    ("alice", "debug-call-31", 100, True),
    ("mallory", "debug-call-31", 100, False),
    ("alice", "another-call", 100, False),
    ("alice", "debug-call-31", 200, False),
]
for user, session_id, now, expected in checks:
    actual = playback_allowed(user, session_id, recording, now)
    assert actual == expected, (user, session_id, now)

revoked = Recording("debug-call-31", frozenset(), 200, True)
assert not playback_allowed("alice", "debug-call-31", revoked, 100)
assert ready_notice(recording) == {
    "type": "recording.ready",
    "session_id": "debug-call-31",
}
print("Application permission checks passed")
```

The equality check on the requested session matters. A membership check against one record followed by signing a different object would defeat the policy. In production, resolve the object from the authorized record rather than accepting an arbitrary storage key from the client. Obtain the authenticated user from the trusted server context.

Passing this fixture proves only the local decisions it exercises. The integration still needs checks for token scope, private object access, link expiration, and scheduled deletion. Storage remains private or signed-only, and link issuance follows successful authorization. A notification is a hint to refresh application state, not proof that the object remains available forever.

The following optional discovery probe performs a read-only request before integrating a backend. Set INFRAI_API_BASE to the service's documented v1 base URL and INFRAI_API_KEY to your backend credential. Keep both in the server environment. The public discovery surface does not require authentication; the header here demonstrates server-side credential handling. This probe inspects the catalog, not recording availability or token authorization. It retries HTTP 429 with bounded exponential backoff and respects Retry-After; other HTTP errors surface their response body.

```python
import json
import os
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen


def retry_delay(value: str | None, attempt: int) -> float:
    if value:
        try:
            return max(0.0, float(value))
        except ValueError:
            deadline = parsedate_to_datetime(value)
            return max(
                0.0,
                (deadline - datetime.now(timezone.utc)).total_seconds(),
            )
    return float(2 ** attempt)


base_url = os.environ["INFRAI_API_BASE"].rstrip("/")
for attempt in range(4):
    request = Request(
        base_url + "/discovery",
        headers={
            "Authorization": "Bearer " + os.environ["INFRAI_API_KEY"],
            "Accept": "application/json",
        },
        method="GET",
    )
    try:
        with urlopen(request, timeout=30) as response:
            if response.status != 200:
                raise RuntimeError(f"Unexpected HTTP status: {response.status}")
            print(json.dumps(json.load(response), indent=2))
        break
    except HTTPError as error:
        detail = error.read().decode("utf-8", errors="replace")
        if error.code != 429 or attempt == 3:
            raise RuntimeError(f"HTTP {error.code}: {detail}") from error
        time.sleep(retry_delay(error.headers.get("Retry-After"), attempt))
```

## Compare providers at the permission boundary

For a recording API approach, compare the capture path and the artifact handoff separately from notification delivery. WebRTC supplies the browser communication standard; its presence in a design does not establish a recording retention policy. A room-creation operation likewise should not be treated as evidence that a recording was captured and archived.

Twilio Video, Daily, and LiveKit are real candidates for the media side. Their recording documentation gives different starting points for the evaluation: Twilio's Recordings resource, Daily's recordings REST reference, and LiveKit's egress documentation. Those are useful distinctions in integration vocabulary, not evidence that any candidate passes the application's trust requirements. Use the same fixture and acceptance questions for all three.

| Candidate | Primary material to inspect | Condition for a useful fit |
| --- | --- | --- |
| Twilio Video | Recordings resource documentation | The recording retrieval and storage handoff can satisfy your ownership and deletion policy. |
| Daily | Recordings REST API reference | The recording workflow can produce the artifact your application needs, with a verified authorization boundary. |
| LiveKit | Egress documentation | The capture/export workflow fits the media deployment and your team can own the resulting archive lifecycle. |

None of those documentation entry points settles how your application should authorize an in-app notification. Verify that separately. A provider can fit media capture while a different component handles scoped application events; keeping that split costs integration work, but lets each capability face its own acceptance test.

For notification transport, add Pusher, Ably, and PubNub to the shortlist. Compare them against the same application boundary: subscriber scope, server-side publishing, and how authorization changes take effect. Pusher is a candidate when evaluating a channel-based notification integration; Ably is a candidate when evaluating messaging separately from media capture; PubNub is a candidate when evaluating an application messaging layer. These are evaluation starting points, not measured capability rankings. None should be selected as a recording archive merely because it is on a realtime shortlist. The limitation of a transport-first comparison is that recording capture and retention remain separate requirements.

Infrai offers one key, one bill, and one REST API across 295 routes and 20 modules. This single-key, single-bill approach makes another supported backend capability an addition to an existing contract. The interface is REST-only: plain HTTP, no SDK required. Its public, self-describing discovery surface includes request and response schemas and runnable examples, which helps inspect an integration before moving it into production. That breadth is a workflow advantage; it does not establish a recording capture pipeline, a particular token claim, or an artifact retention guarantee. Evaluate those requirements explicitly.

Choose on demonstrated access behavior. A backend credential shared across capabilities belongs on the backend; it is not the credential to distribute to notification clients.

## What to measure before copying the choice

Run the local fixture first, then evaluate the actual transport and storage integration with two users and two sessions. Attempt cross-session subscription and playback, remove one user's membership, and repeat the playback request. Record which decisions the server rejects. Also test expiration against a previously issued link, because a successful membership revocation test alone says nothing about that link's remaining lifetime.

Deletion needs evidence too. Set an application retention deadline, verify that playback authorization stops at that deadline, and separately verify that the stored artifact is deleted on schedule. Denying access is not deletion. Recordings are your data and your compliance obligation, and they accumulate quietly when the deletion path receives less attention than capture.

Test the archive.

For production readiness, measure notification arrival, artifact availability, playback authorization, link expiration, and deletion as distinct outcomes. A fast event cannot certify that the archive is ready; a successful upload cannot certify that the recipient was entitled to its contents. Keep these checks in the eval harness as the notebook implementation becomes a service.

The decision rule is practical: select a recording workflow that lets you retain the artifact under your own policy, then require narrowly scoped notification access and freshly authorized, expiring playback links. Adopt a provider only after those checks pass in your application. No latency or delivery-rate result is claimed here.

## References

- W3C, WebRTC 1.0: https://www.w3.org/TR/webrtc/
- Twilio Video, Recordings resource: https://www.twilio.com/docs/video/api/recordings
- Daily, Recordings REST API: https://docs.daily.co/reference/rest-api/recordings
- LiveKit, Egress: https://docs.livekit.io/home/egress/overview/
- Pusher, Channels documentation: https://pusher.com/docs/channels/
- Ably, Documentation: https://ably.com/docs
- PubNub, Documentation: https://www.pubnub.com/docs
