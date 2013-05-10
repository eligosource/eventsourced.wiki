[Eventsourced](https://github.com/eligosource/eventsourced/tree/0.5-M2) is a library that adds scalable actor state persistence and at-least-once message delivery guarantees to [Akka](http://akka.io). Its relation to [event-sourcing](http://martinfowler.com/eaaDev/EventSourcing.html) is described [here](FAQ#wiki-event-sourcing-comparison).

## Documentation

- [Installation](Installation)
- [User guide](https://github.com/eligosource/eventsourced/tree/0.5-M2#readme)
  - [Contents](https://github.com/eligosource/eventsourced/tree/0.5-M2#contents)
  - [Overview](https://github.com/eligosource/eventsourced/tree/0.5-M2#overview) (completely re-written)
  - [First steps](https://github.com/eligosource/eventsourced/tree/0.5-M2#first-steps)
  - [Examples](https://github.com/eligosource/eventsourced/tree/0.5-M2#further-examples)
- [API docs](http://eligosource.github.com/eventsourced/api/0.5-M2/#org.eligosource.eventsourced.core.package)
- [Reference application](https://github.com/eligosource/eventsourced-example)

## Repositories

- [Releases repository](http://repo.eligotech.com/nexus/content/repositories/eligosource-releases/)
- [Snapshots repository](http://repo.eligotech.com/nexus/content/repositories/eligosource-snapshots/)

## Changes 

Since version [0.5-M1](Release-Notes-0.5-M1).

### Journals

- New journals (fully functional but not sufficiently tested yet for production use)
  - [DynamoDB journal](https://github.com/eligosource/eventsourced/blob/0.5-M2/es-journal/es-journal-dynamodb/readme.md#dynamodb-journal)
  - [HBase journal](https://github.com/eligosource/eventsourced/blob/0.5-M2/es-journal/es-journal-hbase/readme.md#hbase-journal)
  - [MongoDB journal](https://github.com/eligosource/eventsourced/blob/0.5-M2/es-journal/es-journal-mongodb-casbah/readme.md#mongodb-casbah-journal) (using Casbah)
- Journal implementation support further extended
  - [AsynchronousWriteReplaySupport](https://github.com/eligosource/eventsourced/blob/0.5-M2/es-journal/es-journal-common/src/main/scala/org/eligosource/eventsourced/journal/common/AsynchronousWriteReplaySupport.scala#L28). Support trait for journals that make concurrent, asynchronous writes to the storage backend. Usually implemented by journals that communicate with a distributed datastore.
  - [SynchronousWriteReplaySupport](https://github.com/eligosource/eventsourced/blob/0.5-M2/es-journal/es-journal-common/src/main/scala/org/eligosource/eventsourced/journal/common/SynchronousWriteReplaySupport.scala#L22). Support trait for journals that make sequential, synchronous writes to the storage backend. Mainly used with local storage backends that do not provide an asynchronous API.
- Bug fixes
  - Sequence-structured LevelDB journal recovery and replay don't work properly ([#48](https://github.com/eligosource/eventsourced/issues/48))

### Channels

- New [reliable request-reply channel](https://github.com/eligosource/eventsourced/tree/0.5-M2#reliable-request-reply-channel) and [usage example](http://krasserm.blogspot.com/2013/01/event-sourcing-and-external-service.html)
- [Reliable channel](https://github.com/eligosource/eventsourced/tree/0.5-M2#reliablechannel) enhancements
  - Sender references are now persisted ([#50](https://github.com/eligosource/eventsourced/issues/50))
  - Redelivery policy enhancements ([#39](https://github.com/eligosource/eventsourced/issues/39))
- [Reliable channel](https://github.com/eligosource/eventsourced/tree/0.5-M2#reliablechannel) bug fixes
  - Redelivery counter of reliable channel not reset on confirmation ([#45](https://github.com/eligosource/eventsourced/issues/45))
  - Restart counter of reliable channel not reset on successful delivery ([#51](https://github.com/eligosource/eventsourced/issues/51))

### Message

- `timestamp` field added and set by journal for input messages ([#54](https://github.com/eligosource/eventsourced/issues/54))

### Project

- Eventsourced is now a multi-module project ([#29](https://github.com/eligosource/eventsourced/issues/29))
- Target JVM version set to 1.6 ([#38](https://github.com/eligosource/eventsourced/issues/38))
- Upgrades
  - Scala 2.10.1
  - Akka 2.1.2
  - Journal.IO 1.3
  - leveldbjni 1.6

## Contributors

- [2beaucoup](https://github.com/2beaucoup) (documentation fixes)
- [Dmitry Kulikov](https://github.com/kulikov) (build enhancements, fix compiler warnings, code cleanup)
- [Duncan DeVore](https://github.com/ddevore) ([MongoDB journal](https://github.com/eligosource/eventsourced/blob/0.5-M2/es-journal/es-journal-mongodb-casbah/readme.md#mongodb-casbah-journal))
- [Scott Clasen](https://github.com/sclasen) ([DynamoDB journal](https://github.com/eligosource/eventsourced/blob/0.5-M2/es-journal/es-journal-dynamodb/readme.md#dynamodb-journal))
- [Stig Brautaset](https://github.com/stig) (documentation fixes)

Many thanks to all contributors!