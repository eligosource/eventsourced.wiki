## Snapshots

[Snapshot support](https://github.com/eligosource/eventsourced/issues/8) is currently developed on branch [wip-8-snapshots](https://github.com/eligosource/eventsourced/commits/wip-8-snapshots). The following gives an overview of proposed snapshot API. The snapshot API allows applications to store snapshots of `Eventsourced` processor state. Snapshots represent processor state at a certain point in time. 

Recovering current processor state can be done either by replaying the full event message history or by initializing processor state with a snapshot and replaying only the remaining event messages that are not covered by the snapshot. Processor state recovery using snapshots can dramatically reduce recovery times.

### Snapshot creation

Applications can request the storage of a processor state snapshot by sending a processor the `Snapshot` message.

    import org.eligosource.eventsourced.core._
    // ...

    val processor: ActorRef = ...

    processor ! Snapshot

This will create and save a snapshot of `processor`'s state. The sender can also be notified about the successful storage of the snapshot.

    processor ? Snapshot onComplete {
      case Success(SnapshotSaved(pid, snr)) => ...
      case Failure(e)                       => ...
    }

Alternatively, applications may also use the `EventsourcingExtension` to request the storage of a snapshot.

    val extension: EventsourcingExtension = ...

    extension.snapshot(Set(1, 2)) onComplete {
      case Success(_) => ...
      case Failure(_) => ...
    }

This will create state snapshots of processors with ids `1` and `2`. The returned future successfully completes when the snapshots of both processors have been successfully stored.

To support snapshotting, a processor must handle `SnapshotRequest` messages by calling the `process` method with the current state as argument:

    class Processor extends Actor {
      var state = ...

      def receive = {
        case sr: SnapshotRequest => sr.process(state)
      }
    }

Calling `process` will asynchronously store the `state` argument together with metadata such as `Eventsourced` processor `id` and the sequence number covered by that snapshot.

### Snapshot based recovery

