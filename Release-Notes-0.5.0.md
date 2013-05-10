[Eventsourced](https://github.com/eligosource/eventsourced/tree/0.5.0) is a library that adds scalable actor state persistence and at-least-once message delivery guarantees to [Akka](http://akka.io). Its relation to [event-sourcing](http://martinfowler.com/eaaDev/EventSourcing.html) is described [here](FAQ#wiki-event-sourcing-comparison).

## Documentation

- [Installation](Installation)
- [User guide](https://github.com/eligosource/eventsourced/tree/0.5.0#readme)
  - [Overview](https://github.com/eligosource/eventsourced/tree/0.5.0#overview)
  - [First steps](https://github.com/eligosource/eventsourced/tree/0.5.0#first-steps)
  - [Examples](https://github.com/eligosource/eventsourced/tree/0.5.0#further-examples)
- [API docs](http://eligosource.github.com/eventsourced/api/0.5.0/#org.eligosource.eventsourced.core.package)
- [Reference application](https://github.com/eligosource/eventsourced-example/tree/0.5.0)

## Repositories

- [Releases repository](http://repo.eligotech.com/nexus/content/repositories/eligosource-releases/)
- [Snapshots repository](http://repo.eligotech.com/nexus/content/repositories/eligosource-snapshots/)

## Changes 

### Since 0.5-M2

Snapshots:

- [Snapshotting](https://github.com/eligosource/eventsourced/tree/0.5.0#snapshots) is currently supported by the following journals (others to follow in upcoming releases):
  - [HBase journal](http://eligosource.github.com/eventsourced/api/0.5/#org.eligosource.eventsourced.journal.hbase.HBaseJournalProps): saves snapshots to a configurable Hadoop [`FileSystem`](http://hadoop.apache.org/docs/r1.1.2/api/org/apache/hadoop/fs/FileSystem.html).
  - [LevelDB journal](http://eligosource.github.com/eventsourced/api/0.5/#org.eligosource.eventsourced.journal.leveldb.LeveldbJournalProps): saves snapshots to the local filesystem.
  - [Journal.IO journal](http://eligosource.github.com/eventsourced/api/0.5/#org.eligosource.eventsourced.journal.journalio.JournalioJournalProps): saves snapshots to the local filesystem.
  - [In-memory journal](http://eligosource.github.com/eventsourced/api/0.5/#org.eligosource.eventsourced.journal.inmem.InmemJournalProps): keeps snapshots in-memory only.
- Redesigned [recovery API](https://github.com/eligosource/eventsourced/tree/0.5.0#replay-parameters) to include snapshot-based recovery.

Journals:

- New [MongoDB journal](https://github.com/eligosource/eventsourced/blob/0.5.0/es-journal/es-journal-mongodb-reactive/readme.md#mongodb-reactive-journal) using the [ReactiveMongo](http://reactivemongo.org/) driver.

Channels:

- [Standalone channel usage](https://github.com/eligosource/eventsourced/tree/0.5.0#standalone-usage)

Bug fixes:

- Erroneous sequence number recovery with Journal.IO ([#95](https://github.com/eligosource/eventsourced/issues/95))
- Erroneous sequence number recovery with HBase journal ([#74](https://github.com/eligosource/eventsourced/issues/74))

### Since 0.5-M1

TODO

### Since [0.4.1](Release-Notes-0.4.1)

TODO

## Contributors

**TODO**

Many thanks to all contributors!