# Node.js Logistics Chat: Batch Publish Receipts for Simultaneous Realtime Updates

For a logistics chat room that must survive reconnects, start with individual event delivery and explicit replay cursors. Add bounded batches when the dispatch dashboard needs to move many simultaneous updates, while keeping a separate identity and receipt for every event. Short answer: batch publish changes the submission envelope; the delivery guarantee must still describe what each recipient can recover.

A Node.js publisher and a Python agent consumer need the same contract.

A successful submission should mean precisely what the service promises at its acceptance boundary. It should never silently stand in for every dispatcher's receipt. The useful decision axis is recipient progress during fan-out, especially when one warehouse reconnects while other rooms keep moving.

## Put recipient progress inside the data flow

Treat the following as a proposed application protocol. A producer assigns an event identity, the service records an accepted event in its room history, and fan-out delivers that event to authorized recipients. Each recipient records the highest contiguous sequence it has applied in that room. After reconnecting, it asks for the events beyond that sequence. A batch wraps several events for submission; it leaves their identities, room boundaries, and receipt rules intact.

Keep the distinction sharp.

The example below uses synthetic dispatch events and an in-memory history to make that protocol inspectable. It models one recipient subscribed to two rooms, with one copy of its application state and cursors. It intentionally has no network or persistence layer. Run it as a Python script or a notebook cell; the assertions check a reconnect, a duplicate delivery, and an event published while the recipient was away. Those are a useful starting point for a notebook-to-prod eval harness.

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class Event:
    room: str
    seq: int
    event_id: str
    text: str


history: dict[str, list[Event]] = {}
cursor: dict[str, int] = {}
applied: dict[tuple[str, str], str] = {}


def publish(events: list[Event]) -> None:
    # Validate the whole envelope before changing this toy history.
    staged = {room: list(items) for room, items in history.items()}
    for event in events:
        room_history = staged.setdefault(event.room, [])
        if any(old.event_id == event.event_id for old in room_history):
            raise ValueError("Repeated event identity")
        if event.seq != len(room_history) + 1:
            raise ValueError("Expected the next room sequence")
        room_history.append(event)
    history.clear()
    history.update(staged)


def apply(event: Event) -> None:
    position = cursor.get(event.room, 0)
    if event.seq <= position:
        return
    if event.seq != position + 1:
        raise ValueError("Gap: replay before advancing the cursor")
    applied[(event.room, event.event_id)] = event.text
    cursor[event.room] = event.seq


def replay(room: str) -> list[Event]:
    position = cursor.get(room, 0)
    return [event for event in history.get(room, [])
            if event.seq > position]


publish([
    Event("dock-east", 1, "e1", "Trailer checked in"),
    Event("dock-east", 2, "e2", "Dispatcher assigned bay 4"),
    Event("dock-west", 1, "w1", "Pallet inspection requested"),
])
apply(history["dock-east"][0])
apply(history["dock-west"][0])

# The recipient disconnects before receiving east sequence 2.
publish([Event("dock-east", 3, "e3", "Bay assignment confirmed")])
assert [event.seq for event in replay("dock-east")] == [2, 3]
for event in replay("dock-east"):
    apply(event)

apply(history["dock-east"][1])  # A late duplicate changes nothing.
assert cursor == {"dock-east": 3, "dock-west": 1}
assert len(applied) == 4
assert replay("dock-east") == []
```

The fixture has 4 events across 2 rooms.

The batch contains three initial events. The east recipient has applied only one when it disconnects. Its next read therefore returns sequences 2 and 3, even though the first submission also contained an unrelated west-room event. That is the behavior to preserve when replacing the list with a durable implementation.

## How should batch publish handle simultaneous realtime updates after reconnects?

Define three boundaries separately: accepted by the service, available for replay, and applied by a particular recipient. In this design, acceptance should follow durable recording. A recipient receipt belongs to the third boundary. Neither a successful envelope submission nor a room-level fan-out attempt should advance another recipient's cursor.

This is where the tempting shortcut hurts: storing one delivered flag on the entire batch.

Suppose the dispatcher receives east sequence 1, the west recipient completes its event, and the east connection drops. A shared flag cannot express that state. Retrying everything then requires duplicate handling; skipping everything loses the east recipient's outstanding messages. Per-recipient, per-room progress makes the recovery request explicit.

Choose the submission failure policy as well. The example validates the complete envelope before changing its history, so one invalid sequence rejects the whole submission. That is a toy validation rule, not a promise of crash-safe atomicity. A production contract may instead return a result for each event. Under that contract, retry only unresolved items with their original identities, and define what happens if an existing identity arrives with a different payload.

The transport specification provides a useful boundary check. The W3C WebRTC specification defines data-channel ordering and retransmission options, including `ordered`, `maxRetransmits`, and `maxPacketLifeTime`. Those settings describe channel delivery behavior; they do not define this application's durable room history or recipient cursor. Even with an ordered channel, establish what survives a new connection.

## Choose the envelope by message meaning

For durable chat messages, preserve each event. A dispatch instruction and its later confirmation are different pieces of conversation, even if they arrive during the same dashboard refresh. For an explicitly replaceable dashboard value, such as a current room summary, a separate snapshot contract may permit sending only the latest state. Do not apply that rule to the chat history by accident.

Start with individual submissions when each event needs immediate dispatch or when a simple failure boundary makes operations easier. Consider bounded batching when simultaneous events can share an envelope without violating the application's waiting budget. Specify both a maximum event count and a maximum wait, then measure receipt latency under representative fan-out. These are tunable application limits, not universal values.

There is a real trade-off: waiting to fill an envelope delays its earliest event, while a larger envelope gives one retry more work to repeat. Batching can consolidate submissions, but this protocol still requires event identities and recipient progress.

Don't infer an end-to-end speedup from a smaller submission count.

For a Python agent consuming logistics conversations, the prompt-cost question comes later. Keep replayed transport duplicates out of the agent's input before evaluating whether a room summary can replace older conversation context. Replayed text should not trigger another agent action merely because the connection changed. A transport receipt alone cannot make a separate external action exactly once; that action needs its own deduplication contract.

## Graduate the replay model with an operational checklist

Keep the small example as an executable specification, then test the implementation at the boundaries it omits. Disconnect after acceptance but before a receipt. Deliver an event twice. Send sequence 3 before sequence 2. Restart the recipient after applying a message but before saving its cursor. The pass condition should inspect applied event identities and recovered room state, with timing measured separately. A fast replay that skips an instruction fails.

Before deployment, decide how application effects and cursor persistence commit together. The in-memory assignment above cannot prove crash recovery. Where a shared transaction is available, use it for the local effect and progress update; where effects leave that boundary, define an idempotent operation identity and test the uncertain outcome. Keep the demo's repeated-identity rejection distinct from the production retry contract: a retry must be able to discover the original acceptance result. Check authorization on replay as well as live delivery. Define history retention and an explicit response for a cursor older than retained history. A current dashboard snapshot may restore a view, but the product must decide how users recover missing conversation. Silently advancing the cursor hides that decision.

Finally, observe accepted events, recipient cursor lag, duplicate deliveries, replay volume, and the age of the oldest undelivered event separately. Exercise a slow recipient while other recipients progress, and set a bounded buffering policy with a documented recovery path. Version the envelope and receipt schema before rolling out a change across publishers and consumers. For logistics chat, choose the submission shape only after these recovery checks pass: the envelope is useful packaging, while recoverable recipient progress is the delivery contract.

## References

The transport discussion draws on the W3C WebRTC specification, particularly its data-channel ordering and reliability configuration. The room histories, identities, and receipt rules above are an application design illustrated by the executable example.

## Further reading

- W3C WebRTC 1.0, data channels and delivery configuration: https://www.w3.org/TR/webrtc/
