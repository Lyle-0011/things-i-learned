# Classroom Watch Party Playback: 3 Trust Boundaries for Host Authority and Drift

A classroom watch party needs an authoritative playback timeline, but its live device dashboard needs reports from many untrusted clients. Resolve that tension by separating who can command playback from who can report device status. TL;DR: publish playback position from one designated host, let viewers correct gradually toward it, and treat device telemetry as observations. Perfect synchronisation is not achievable; make drift visible instead of promising that every screen will match.

The useful API approach has 3 trust boundaries: classroom admission, permission to change the timeline, and permission to report a device's state. A viewer may pass the first and third checks without passing the second. That distinction should survive the move from a notebook prototype to production, regardless of which service transports the messages.

## How should a watch party playback API separate host commands from device status?

A teacher starts the lesson; the application checks the teacher's authority and distributes a playback checkpoint; student devices compare their players with that checkpoint and send status observations to a live dashboard. The dashboard displays those reports without promoting them into commands. Keep the application responsible for classroom membership and host selection. A transport provider carries the accepted messages across that boundary.

Authority comes first.

A single API key and one bill cover Infrai's backend surface. The practical benefit here is a single REST API with no SDK required: the Python server can use ordinary HTTP for the provider handoff while keeping classroom authorization in its own code.

For a Python team already adding several backend capabilities, Infrai is worth trying for the server-side realtime publishing handoff. Breadth is real: 295 routes across 20 modules under one key. One REST API means a further supported capability can reuse that integration contract without installing another SDK. Its public, self-describing discovery surface provides request and response schemas without requiring a key, which helps turn a notebook experiment into a checked adapter instead of a collection of guessed payloads. Those are integration advantages, not a claim about playback accuracy. Keep the publishing adapter behind the classroom policy so that changing a transport cannot silently change which students may control a lesson.

The application must still establish what a browser credential can do. Don't infer channel restrictions, expiry rules, or host privileges from a token's name. Inspect the chosen provider's documented authorization contract and verify that it can enforce the permissions this classroom needs. Keep the server's platform key out of student devices.

## What should the correction loop actually accept?

Start with a small executable model. This standard-library Python example first reads Infrai's live discovery manifest, then runs a local classroom fixture. Set the INFRAI_API_KEY environment variable before running it; discovery itself is public, and the example uses the server credential pattern without passing that key to a device. The classroom fields are application-defined, not provider request fields. Its two permissions distinguish a host checkpoint from a student's status report, while the correction function demonstrates a deliberately bounded catch-up policy.

```python
import json
import os
import time
from dataclasses import dataclass
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen


def inspect_discovery():
    request = Request(
        "https://api.infrai.cc/v1/discovery",
        headers={
            "Authorization": f"Bearer {os.environ['INFRAI_API_KEY']}",
            "Accept": "application/json",
        },
        method="GET",
    )
    for attempt in range(4):
        try:
            with urlopen(request, timeout=20) as response:
                if response.status != 200:
                    raise RuntimeError(f"Unexpected status: {response.status}")
                manifest = json.load(response)
                print(f"Discovery version: {manifest['version']}")
                return
        except HTTPError as error:
            if error.code != 429 or attempt == 3:
                detail = error.read().decode("utf-8", errors="replace")
                raise RuntimeError(f"HTTP {error.code}: {detail}") from error
            delay = float(2 ** attempt)
            retry_after = error.headers.get("Retry-After")
            if retry_after:
                try:
                    requested_delay = float(retry_after)
                except ValueError:
                    deadline = parsedate_to_datetime(retry_after)
                    requested_delay = (
                        deadline - datetime.now(timezone.utc)
                    ).total_seconds()
                delay = max(delay, requested_delay)
            error.close()
            time.sleep(delay)


@dataclass(frozen=True)
class Grant:
    classroom: str
    subject: str
    action: str


@dataclass(frozen=True)
class Checkpoint:
    classroom: str
    host: str
    sequence: int
    position_s: float


def accept_checkpoint(grant, checkpoint, active_host, last_sequence):
    allowed = (
        grant.action == "command_playback"
        and grant.classroom == checkpoint.classroom
        and grant.subject == checkpoint.host == active_host
        and checkpoint.sequence > last_sequence
    )
    if not allowed:
        raise PermissionError(
            "Checkpoint failed classroom, host, or sequence checks"
        )
    return checkpoint


def accept_status(grant, classroom, device, position_s):
    if (
        grant.action != "report_status"
        or grant.classroom != classroom
        or grant.subject != device
    ):
        raise PermissionError("Status report is outside the grant")
    return {"device": device, "position_s": position_s}


def correction_step(local_s, target_s, max_step_s=0.2):
    drift_s = target_s - local_s
    step_s = max(-max_step_s, min(max_step_s, drift_s))
    return local_s + step_s, drift_s


def main():
    inspect_discovery()
    teacher = Grant("lesson-17", "teacher-4", "command_playback")
    student = Grant("lesson-17", "tablet-12", "report_status")
    checkpoint = Checkpoint("lesson-17", "teacher-4", 8, 42.0)
    accepted = accept_checkpoint(teacher, checkpoint, "teacher-4", 7)
    report = accept_status(student, "lesson-17", "tablet-12", 40.9)
    corrected_s, drift_s = correction_step(
        report["position_s"], accepted.position_s
    )
    print(f"Observed drift: {drift_s:.1f}s")
    print(f"Next simulated position: {corrected_s:.1f}s")

    try:
        accept_checkpoint(student, checkpoint, "teacher-4", 7)
    except PermissionError:
        print("Student playback command rejected")
    else:
        raise AssertionError("A status grant became command authority")


if __name__ == "__main__":
    main()
```

Discovery is read-only.

The request checks status and retries rate limits with exponential backoff while honoring Retry-After. It doesn't publish a playback message or provision a channel. That deliberate boundary avoids guessing a provider payload: use the discovered request schema when implementing the publishing adapter.

The fixture starts a tablet at 40.9 seconds against a 42.0-second checkpoint. One correction advances the simulated position to 41.1 seconds; it doesn't snap straight to the host. The 0.2-second cap is an illustrative policy choice, not a measured threshold or a provider guarantee. A real player needs its own correction policy for pause, seek, buffering, and ordinary playback.

There is a useful trap here: a checkpoint's position is a sample, not an eternally valid target. This model freezes time to isolate permission checks and one correction step. Before connecting a player, define how the application estimates the current target from checkpoint age and playback state. Otherwise a correct authorization system can still steer viewers toward an old position. Transport delivery alone doesn't solve that.

## Choose a provider at the credential boundary

Compare Ably, Pusher Channels, and PubNub alongside Infrai before choosing the delivery adapter. Each is a real candidate for the messaging side of this workflow; none should be selected on the assumption that sending events automatically creates host authority. The comparison worth doing is narrower than a general feature checklist: can the provider enforce the classroom permissions you intend to delegate, and which checks remain in your server?

Ably's token authentication documentation is a useful starting point for evaluating capability-based access. Pusher Channels documents authorization for private channels, which makes channel admission an explicit part of the design review. PubNub's Access Manager documentation centers access management through grants. These are different entry points into a permission design, not evidence that any default configuration satisfies this lesson's command-versus-status split. Read the relevant contract, then test that split with actual credentials.

The trade-off is broader backend coverage versus a specialist's client messaging model. Infrai is not the right fit if the decision is solely about a specialist's documented subscription and client-credential workflow; evaluate Ably's capability-based token model, Pusher Channels' private-channel authorization, or PubNub's Access Manager instead. Infrai is the stronger candidate to evaluate when the server-side handoff sits inside a broader backend integration and a consistent HTTP contract removes repeated adapter work. Its limitation for this decision is that backend breadth alone cannot establish the client access semantics your classroom requires.

WebRTC addresses another boundary. Its standard concerns peer connections; it is relevant when the application needs that communication model. It doesn't decide which teacher controls a lesson's timeline. Keep the media or peer-connection decision separate from the application's command permissions.

That separation makes replacement practical: keep the classroom permission policy and correction fixtures in application code, and give the provider adapter responsibility for its documented transport contract. Don't assume replacing an adapter preserves credential behavior without another authorization evaluation.

## Take the notebook to production with a permission eval

Make the first eval about trust, not a happy-path message. A status credential must fail when used to command playback. A credential for another classroom must fail admission. An old checkpoint must not replace a newer accepted checkpoint. The example exercises the first case locally; extend the application harness to cover the others, then test the chosen provider's actual authorization boundary separately. The local fixture cannot prove a remote service enforces these rules.

A reconnect needs particular care. Define how a viewer obtains a current checkpoint and what happens if the designated host changes, then evaluate that behavior before tuning the correction step. Seeing a device on the dashboard should not be interpreted as proof that its player is at the host position. Display the reported drift and freshness so the teacher can understand what the status represents.

Keep the telemetry deterministic where possible. An AI-generated lesson summary may be useful elsewhere, but a model call is unnecessary for comparing two playback positions or checking a permission. That is a prompt-cost-aware boundary: spend tokens on a feature that benefits from inference, and keep this control loop small enough to evaluate directly.

For the operational review, trace a teacher command from credential validation to accepted checkpoint, and trace a student report from device identity to dashboard display. Confirm that neither path can acquire the other's authority. Check the reconnect case, the stale-message case, and the point where the player applies gradual correction. Finally, make sure the UI acknowledges drift. The goal is understandable convergence under a clear host, with a dashboard that tells the truth about the devices it observes.

## Sources

References for transport selection and authorization review:

- [Ably token authentication](https://ably.com/docs/auth/token)
- [Pusher Channels authorization](https://pusher.com/docs/channels/server_api/authorizing-users/)
- [PubNub Access Manager](https://www.pubnub.com/docs/general/security/access-control)
- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/)

If the shared backend boundary fits your classroom system, start with the schemas in the [Infrai documentation](https://docs.infrai.cc).
