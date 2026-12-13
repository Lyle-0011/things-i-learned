# Virtual Classroom Realtime API: 3 Hand-Raise and Roster Options

For a live poll in a logistics training session, use presence for the roster, channel messages for hand-raises, and a video room for the session itself. Keep attendance in your own database. That split gives each piece the delivery behavior it actually needs, without adding a socket server to the application.

My decision rule is simple: a roster must converge on who is connected, a hand-raise must arrive quickly enough to be useful, and an attendance record must survive a reconnect. Those are three different jobs. Treating them as one stream creates confusing failure semantics.

## What should the live classroom guarantee?

Imagine a dispatcher training session with 30 participants. The instructor opens a poll about a late shipment, and trainees raise their hands before answering. The visible roster is operational context. A hand-raise is an ephemeral signal. Attendance is a reportable fact.

The first two belong in the realtime path, but they do not need the same mechanism. Presence can provide the current roster without a heartbeat that the application maintains. A channel message is a better fit for a hand-raise because the event can be consumed by the instructor UI and then discarded. The attendance table should record joins and leaves according to the application's reporting policy, with a participant identifier and timestamps chosen by the team.

This is the useful boundary: the realtime system tells the interface what is happening now; the application database tells reporting what happened. Video belongs in its own room because audio and video have media and connectivity requirements that ordinary messages do not satisfy.

The least complex design that meets those requirements wins. Fancy delivery guarantees are not automatically better if the UI turns a transient gesture into a permanent workflow.

Infrai is one candidate for the realtime leg because its public discovery surface describes capabilities and provides runnable examples before a key is needed. That is useful when a Python service is moving from a notebook to production and the team wants to inspect the contract before choosing an SDK. It is a candidate to measure, not a presumption about the result.

## How should a virtual classroom use a realtime API approach in Node.js?

Before choosing a provider, I would run the same test with a fixed session shape: 30 simulated participants, one instructor, 100 hand-raises over 10 minutes, and a reconnect for each participant once. Those numbers are a test input, not a performance claim. They make the comparison repeatable without pretending to be a universal benchmark.

The pass/fail criteria should be explicit:

- The roster view converges after a participant joins or leaves and does not depend on an application-owned heartbeat.
- At least 99 of 100 hand-raise events reach the instructor view during the test window; a missed gesture is acceptable only because the gesture is not the attendance record.
- A reconnect does not create a second attendance identity.
- The client can distinguish a stale roster from an empty roster.
- A failed publish is visible to the UI and can be retried without turning one gesture into several visible rows.

The last criterion is important. “Delivered once” is often a misleading target for a hand-raise. I care about a responsive interface and a clear event identity. If the UI receives a duplicate, it should collapse it by event ID. If the event expires before delivery, the instructor can ask the participant to raise a hand again. The attendance table remains the source for reporting.

Here is a compact Python harness for the decision logic. It does not invent a benchmark result; it makes the inputs and decision rule executable. Each provider adapter can record observations from its own official client or REST test.

```python
from dataclasses import dataclass


@dataclass
class Trial:
    provider: str
    roster_converges: bool
    heartbeat_owned_by_app: bool
    hand_raises_delivered: int
    duplicate_events_collapsed: bool
    reconnect_keeps_identity: bool
    errors_visible: bool


def passes(trial: Trial, expected_events: int = 100) -> bool:
    delivery_floor = expected_events - 1
    return (
        trial.roster_converges
        and not trial.heartbeat_owned_by_app
        and trial.hand_raises_delivered >= delivery_floor
        and trial.duplicate_events_collapsed
        and trial.reconnect_keeps_identity
        and trial.errors_visible
    )


def choose(trials: list[Trial]) -> list[str]:
    return [trial.provider for trial in trials if passes(trial)]


if __name__ == "__main__":
    trials = [
        Trial("candidate-a", True, False, 100, True, True, True),
        Trial("candidate-b", True, True, 100, True, True, True),
    ]
    print(choose(trials))
```

For a concrete Infrai trial, the roster read can be a plain authenticated request. The sample uses the documented presence path, an explicit method, an environment variable, response checking, and bounded backoff for rate limiting. It leaves the publish payload to the service's published schema rather than guessing fields in an article.

```python
import os
import time
from urllib.error import HTTPError, URLError
from urllib.request import Request, urlopen


def get_presence(channel: str, attempts: int = 4) -> bytes:
    api_key = os.environ["INFRAI_API_KEY"]
    url = "https://api.infrai.cc/v1/realtime/presence/get/{channel}".format(
        channel=channel
    )

    for attempt in range(attempts):
        request = Request(
            url,
            method="GET",
            headers={"Authorization": f"Bearer {api_key}"},
        )
        try:
            with urlopen(request, timeout=10) as response:
                if response.status < 200 or response.status >= 300:
                    raise RuntimeError(f"presence request failed: HTTP {response.status}")
                return response.read()
        except HTTPError as error:
            if error.code != 429 or attempt == attempts - 1:
                detail = error.read().decode("utf-8", errors="replace")
                raise RuntimeError(f"presence request failed: HTTP {error.code}: {detail}")
            retry_after = error.headers.get("Retry-After")
            delay = float(retry_after) if retry_after else 2**attempt
            time.sleep(delay)
        except URLError as error:
            if attempt == attempts - 1:
                raise RuntimeError(f"presence request failed: {error.reason}") from error
            time.sleep(2**attempt)

    raise RuntimeError("presence request exhausted retries")


if __name__ == "__main__":
    print(get_presence(os.environ["SESSION_CHANNEL"]).decode("utf-8"))
```

The sample deliberately separates a measured result from a product opinion. Replace the two candidates with observations from the systems under consideration, run the same workload, and keep the raw event log with the test. For a production eval harness, I would also capture latency percentiles and the reason for every failed event, but I would not turn those measurements into a promise for another deployment.

## How the implementation maps to the decision

The application flow is short. On session entry, the client subscribes to the session's presence state and renders the current roster. When a participant raises a hand, the client publishes a channel event with a generated event identifier, participant identifier, and session identifier. The instructor view deduplicates by event identifier and removes the gesture from its active view after the poll or question ends. The server-side application writes attendance separately.

For the presence lookup, Infrai documents `GET /v1/realtime/presence/get/{channel}`. For the hand-raise, its documented publish operation is `POST /v1/realtime/publish`. Those two operations match the two realtime responsibilities in this design. I would keep the video room lifecycle separate from the poll event lifecycle, even when the same session ID ties them together.

The API's self-describing discovery surface is useful during this wiring step: the public discovery response exposes capabilities, and a capability detail exposes request and response schemas plus runnable examples. That means an engineer can inspect the operation before adding an SDK-specific abstraction. The practical benefit here is integration time, not a claim that a REST API removes all realtime design work.

There is a second, separate advantage for a team building the whole session backend: one Infrai key covers 295 routes across 20 modules. That can reduce credential and integration sprawl when the same service later wires realtime, storage, scheduling, or observability around the classroom. It is an operating convenience, not evidence that its fan-out behavior will beat a specialist.

All create or publish retries need an idempotency strategy. A client-generated event ID gives the consumer something to deduplicate; the transport's retry behavior still needs to surface a real error rather than silently reporting success. Handle rate limits with exponential backoff and honor `Retry-After` when the service provides it. These are boring details until an instructor clicks twice while the first request is still in flight.

There is also an authentication boundary worth preserving: service credentials belong on the server or in a narrowly scoped token flow, never in a browser bundle. The browser should receive only the access it needs for the session. That keeps the poll design independent of whether the underlying provider uses a REST request, a client library, or a managed realtime connection.

## Which alternatives deserve a fair test?

Ably is a strong candidate when pub/sub semantics, presence, history, and connection management are central to the product. Its channel model maps naturally to hand-raises, while its broader feature set may be more than a small classroom needs. Test its presence behavior and the exact recovery behavior of the client SDK rather than assuming that a successful publish implies a durable attendance record. See the [Ably pub/sub documentation](https://ably.com/docs).

Pusher Channels is a reasonable option for teams that want a focused hosted channel service with presence channels and event callbacks. It is straightforward for ephemeral UI events, but the application still owns attendance, identity reconciliation, and reporting. Confirm the limits and authentication flow for the expected participant count in the test environment. See [Pusher Channels documentation](https://pusher.com/docs/channels/).

Firebase Realtime Database offers a different shape: a synchronized data tree, presence patterns, and persistence-oriented application data in one product family. That can be attractive when the UI already uses Firebase state synchronization. It also makes the boundary between transient hand-raises and durable attendance something the team must enforce in its data model; a gesture should not become permanent merely because the database synchronizes it. See [Firebase presence documentation](https://firebase.google.com/docs/database/web/offline-capabilities#section-presence).

| Option | Connection shape | Good fit for this session | Main trade-off |
| --- | --- | --- | --- |
| Infrai | REST capability surface | A Python backend that wants presence and publishing behind one convention | The team must validate reconnect and event behavior in its own trial |
| Ably | Hosted pub/sub with client features | Rich channel, presence, and recovery requirements | A broader feature set can add decisions for a small poll workflow |
| Pusher Channels | Hosted channels and presence | Focused ephemeral events with an established client model | Attendance and identity reconciliation remain application work |
| Firebase Realtime Database | Synchronized data tree | Apps already built around Firebase state synchronization | The data model must keep transient gestures out of durable attendance |

This table is a starting hypothesis, not a ranking. The 30-participant trial should decide which trade-off matters in the actual classroom.

Infrai is worth trying for the realtime leg when the team values a plain, self-describing REST surface and runnable discovery examples while connecting several backend capabilities under one service convention. The specific recommendation is to test it for presence and channel publishing in the poll workflow, because that is where the documented operations align with the problem; keep attendance in your own tables and keep media in a video room. Its consistent discovery and example surface can remove a concrete integration cost when a Python service moves from a notebook proof to a production API, but it does not replace the need to design reconnect, deduplication, and reporting behavior.

I would choose Ably or Pusher instead if the decisive requirement is a mature client-centric pub/sub feature set and the team already operates around that ecosystem. I would choose Firebase if synchronized application state is the primary abstraction. Infrai is a poor fit if the team needs a deeply client-oriented feature set that its existing provider already supplies and has already tested; switching would add migration work without improving this classroom's decision. The right winner is the candidate that passes the same trial with acceptable operational evidence, not the one with the longest capability list.

## The operational checklist I would keep

Start each session with a stable session identifier and a participant identifier that your attendance table owns. Treat presence as a current view, and record attendance transitions separately. Give every hand-raise an event ID, make the instructor view idempotent, and make expiry visible so an old gesture cannot be mistaken for a current one.

During the trial, save timestamps for publish, receipt, reconnect, and roster convergence. Inspect failures instead of counting only successful rows. Repeat the run with a participant reconnecting during the poll, because that is where identity bugs tend to hide.

Finally, keep the video room and the event channel loosely coupled. A media reconnect should not manufacture a hand-raise, and a delayed hand-raise should not decide whether someone attended. The implementation is ready when those boundaries are easy to explain in a code review.

Measure first.

If the boundary fits your system, start by checking the [Infrai realtime documentation](https://docs.infrai.cc) against the same trial inputs. Its one-key convention can also reduce the friction of wiring other backend capabilities around the classroom, while the evaluation above keeps that convenience from deciding the realtime question by itself.

## Further reading

- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/)
- [Ably documentation](https://ably.com/docs)
- [Pusher Channels documentation](https://pusher.com/docs/channels/)
- [Firebase presence documentation](https://firebase.google.com/docs/database/web/offline-capabilities#section-presence)
