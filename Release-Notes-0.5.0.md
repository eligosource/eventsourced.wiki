[Eventsourced](https://github.com/eligosource/eventsourced/tree/0.5.0) is a library that adds scalable actor state persistence and at-least-once message delivery guarantees to [Akka](http://akka.io). Its relation to [event-sourcing](http://martinfowler.com/eaaDev/EventSourcing.html) is described [here](FAQ#wiki-event-sourcing-comparison).

## Documentation

- [Installation](Installation)
- [User guide](https://github.com/eligosource/eventsourced/tree/0.5.0#readme)
  - [Overview](https://github.com/eligosource/eventsourced/tree/0.5.0#overview)
  - [First steps](https://github.com/eligosource/eventsourced/tree/0.5.0#first-steps)
  - [Examples](https://github.com/eligosource/eventsourced/tree/0.5.0#further-examples)
- [API docs](http://eligosource.github.com/eventsourced/api/0.5.0/#org.eligosource.eventsourced.core.package)
- [Reference application](https://github.com/eligosource/eventsourced-example/tree/0.5.0)

## Mailing lists

- [eventsourced](http://groups.google.com/group/eventsourced)
- [eventsourced-dev](http://groups.google.com/group/eventsourced-dev)

## Repositories

- [Releases repository](http://repo.eligotech.com/nexus/content/repositories/eligosource-releases/)
- [Snapshots repository](http://repo.eligotech.com/nexus/content/repositories/eligosource-snapshots/)

## Changes 

### Since 0.5-M2

Snapshots:

- [Snapshotting](https://github.com/eligosource/eventsourced/tree/0.5.0#snapshots) is currently supported by the following journals (others to follow in upcoming releases)
  - [HBase journal](http://eligosource.github.com/eventsourced/api/0.5/#org.eligosource.eventsourced.journal.hbase.HBaseJournalProps): saves snapshots to a configurable Hadoop [`FileSystem`](http://hadoop.apache.org/docs/r1.1.2/api/org/apache/hadoop/fs/FileSystem.html)
  - [LevelDB journal](http://eligosource.github.com/eventsourced/api/0.5/#org.eligosource.eventsourced.journal.leveldb.LeveldbJournalProps): saves snapshots to the local filesystem
  - [Journal.IO journal](http://eligosource.github.com/eventsourced/api/0.5/#org.eligosource.eventsourced.journal.journalio.JournalioJournalProps): saves snapshots to the local filesystem
  - [In-memory journal](http://eligosource.github.com/eventsourced/api/0.5/#org.eligosource.eventsourced.journal.inmem.InmemJournalProps): keeps snapshots in-memory only
- Redesigned [recovery API](https://github.com/eligosource/eventsourced/tree/0.5.0#replay-parameters) to include snapshot-based recovery.

Journals:

- New [MongoDB journal](https://github.com/eligosource/eventsourced/blob/0.5.0/es-journal/es-journal-mongodb-reactive/readme.md#mongodb-reactive-journal) using the [ReactiveMongo](http://reactivemongo.org/) driver
- Throttled replay discontinued for LevelDB journal ([#87](https://github.com/eligosource/eventsourced/issues/87))

Channels:

- [Standalone channel usage](https://github.com/eligosource/eventsourced/tree/0.5.0#standalone-usage)

Bug fixes:

- Erroneous sequence number recovery with Journal.IO journal ([#95](https://github.com/eligosource/eventsourced/issues/95))
- Erroneous sequence number recovery with HBase journal ([#74](https://github.com/eligosource/eventsourced/issues/74))

### Since 0.5-M1

Journals:

- New journals (fully functional but not sufficiently tested yet for production use)
  - [DynamoDB journal](https://github.com/eligosource/eventsourced/blob/0.5.0/es-journal/es-journal-dynamodb/readme.md#dynamodb-journal)
  - [HBase journal](https://github.com/eligosource/eventsourced/blob/0.5.0/es-journal/es-journal-hbase/readme.md#hbase-journal)
  - [MongoDB journal](https://github.com/eligosource/eventsourced/blob/0.5.0/es-journal/es-journal-mongodb-casbah/readme.md#mongodb-casbah-journal) (using Casbah)
- Journal implementation support further extended
  - [AsynchronousWriteReplaySupport](https://github.com/eligosource/eventsourced/blob/0.5.0/es-journal/es-journal-common/src/main/scala/org/eligosource/eventsourced/journal/common/AsynchronousWriteReplaySupport.scala#L26). Support trait for journals that make concurrent, asynchronous writes to the storage backend. Usually implemented by journals that communicate with a distributed datastore.
  - [SynchronousWriteReplaySupport](https://github.com/eligosource/eventsourced/blob/0.5.0/es-journal/es-journal-common/src/main/scala/org/eligosource/eventsourced/journal/common/SynchronousWriteReplaySupport.scala#L25). Support trait for journals that make sequential, synchronous writes to the storage backend. Mainly used with local storage backends that do not provide an asynchronous API.

Channels:

- New [reliable request-reply channel](https://github.com/eligosource/eventsourced/tree/0.5.0#reliable-request-reply-channel) and [usage example](http://krasserm.blogspot.com/2013/01/event-sourcing-and-external-service.html)
- [Reliable channel](https://github.com/eligosource/eventsourced/tree/0.5.0#reliablechannel) enhancements
  - Sender references are now persisted ([#50](https://github.com/eligosource/eventsourced/issues/50))
  - Redelivery policy enhancements ([#39](https://github.com/eligosource/eventsourced/issues/39))

Message:

- `timestamp` field added and set by journal for input messages ([#54](https://github.com/eligosource/eventsourced/issues/54))

Project:

- Eventsourced is now a multi-module project ([#29](https://github.com/eligosource/eventsourced/issues/29))
- Target JVM version set to 1.6 ([#38](https://github.com/eligosource/eventsourced/issues/38))
- Upgrades
  - Scala 2.10.1
  - Akka 2.1.2
  - Journal.IO 1.3
  - leveldbjni 1.6

Bug fixes:
  - Redelivery counter of [reliable channel](https://github.com/eligosource/eventsourced/tree/0.5.0#reliablechannel) not reset on confirmation ([#45](https://github.com/eligosource/eventsourced/issues/45))
  - Restart counter of [reliable channel](https://github.com/eligosource/eventsourced/tree/0.5.0#reliablechannel) not reset on successful delivery ([#51](https://github.com/eligosource/eventsourced/issues/51))
  - Sequence-structured LevelDB journal recovery/replay doesn't work properly ([#48](https://github.com/eligosource/eventsourced/issues/48))

### Since [0.4.1](Release-Notes-0.4.1)

Journals:

- Journal config APIs
  - [LeveldbJournalProps](http://eligosource.github.com/eventsourced/api/0.5/index.html#org.eligosource.eventsourced.journal.LeveldbJournalProps)
  - [JournalioJournalProps](http://eligosource.github.com/eventsourced/api/0.5/index.html#org.eligosource.eventsourced.journal.JournalioJournalProps)
- Journal [provider API](http://eligosource.github.com/eventsourced/api/0.5/#org.eligosource.eventsourced.core.Journal)
- [Throttled replay](http://eligosource.github.com/eventsourced/api/0.5/#org.eligosource.eventsourced.journal.LeveldbJournalProps) (LeveldbJournal only)
- LeveldbJournal now running on Windows too ([#23](https://github.com/eligosource/eventsourced/issues/23))

Processors and channels:

- Channel config API extensions
  - [ReliableChannelProps](http://eligosource.github.com/eventsourced/api/0.5/#org.eligosource.eventsourced.core.ReliableChannelProps) (incl. more redelivery options)
  - [DefaultChannelProps](http://eligosource.github.com/eventsourced/api/0.5/#org.eligosource.eventsourced.core.DefaultChannelProps)
- Automatically deregister stopped processors and channels from [EventsourcingExtension](http://eligosource.github.com/eventsourced/api/0.5/#org.eligosource.eventsourced.core.EventsourcingExtension)

Message:

- `senderMessageId` field removed from `Message` ([#44](https://github.com/eligosource/eventsourced/issues/44), see also [idempotency](https://github.com/eligosource/eventsourced/tree/0.5.0#idempotency))

Misc:

- [Custom serialization](https://github.com/eligosource/eventsourced/tree/0.5.0#serialization)
- [Non-blocking recovery](https://github.com/eligosource/eventsourced/tree/0.5.0#non-blocking-recovery)

Project:

- OSGi metadata ([#34](https://github.com/eligosource/eventsourced/pull/34))
- Upgrades
  - Scala 2.10.0
  - Akka 2.1.0 
- Further examples
  - [Eventsourced state machines](https://github.com/eligosource/eventsourced/tree/0.5.0#state-machines)
  - [Eventsourced actor clustering](https://github.com/eligosource/eventsourced/tree/0.5.0#clustering)
- Documentation
  - [User guide](https://github.com/eligosource/eventsourced/tree/0.5.0#readme) enhancements
  - [FAQ page](https://github.com/eligosource/eventsourced/wiki/FAQ) started

## Contributors

- [2beaucoup](https://github.com/2beaucoup) (documentation fixes)
- [Alex Henning Johannessen](https://github.com/ahjohannessen) (preparation work for a project site, documentation fixes)
- [Dmitry Kulikov](https://github.com/kulikov) (build enhancements, fix compiler warnings, code cleanup)
- [Duncan DeVore](https://github.com/ddevore) ([MongoDB Casbah journal](https://github.com/eligosource/eventsourced/blob/0.5.0/es-journal/es-journal-mongodb-casbah/readme.md#mongodb-casbah-journal), [MongoDB Reactive journal](https://github.com/eligosource/eventsourced/blob/0.5.0/es-journal/es-journal-mongodb-reactive/readme.md#mongodb-reactive-journal))
- [Raman Gupta](https://github.com/rocketraman) (configurable dispatchers for journals, OSGi metadata)
- [Scott Clasen](https://github.com/sclasen) ([DynamoDB journal](https://github.com/eligosource/eventsourced/blob/0.5.0/es-journal/es-journal-dynamodb/readme.md#dynamodb-journal))
- [Stig Brautaset](https://github.com/stig) (documentation fixes)
- [Valerian](https://github.com/etaty) (documentation fixes)

Many thanks to all contributors!