## Snapshots

[Snapshot support](https://github.com/eligosource/eventsourced/issues/8) is currently developed on branch [wip-8-snapshots](https://github.com/eligosource/eventsourced/commits/wip-8-snapshots). The following gives an overview of proposed snapshot API. The snapshot API allows applications to store snapshots of `Eventsourced` processor state. Snapshots represent processor state at a certain point in time. 

Recovering current processor state can be done either by replaying the full event message history or by initializing processor state with a snapshot and replaying only the remaining event messages that are not covered by the snapshot. Processor state recovery using snapshots can dramatically reduce recovery times.
