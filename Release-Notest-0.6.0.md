[Eventsourced](https://github.com/eligosource/eventsourced/tree/0.6.0) is a library that adds scalable actor state persistence and at-least-once message delivery guarantees to [Akka](http://akka.io). Its relation to [event-sourcing](http://martinfowler.com/eaaDev/EventSourcing.html) is described [here](FAQ#wiki-event-sourcing-comparison).

## Documentation

- [Installation](Installation)
- [User guide](https://github.com/eligosource/eventsourced/tree/0.6.0#readme)
  - [Overview](https://github.com/eligosource/eventsourced/tree/0.6.0#overview)
  - [First steps](https://github.com/eligosource/eventsourced/tree/0.6.0#first-steps)
  - [Examples](https://github.com/eligosource/eventsourced/tree/0.6.0#further-examples)
- [API docs](http://eligosource.github.com/eventsourced/api/0.6/#org.eligosource.eventsourced.core.package)
- [Reference application](https://github.com/eligosource/eventsourced-example/tree/0.6.0)

## Mailing lists

- [eventsourced](http://groups.google.com/group/eventsourced)
- [eventsourced-dev](http://groups.google.com/group/eventsourced-dev)

## Repositories

- [Releases repository](http://repo.eligotech.com/nexus/content/repositories/eligosource-releases/)
- [Snapshots repository](http://repo.eligotech.com/nexus/content/repositories/eligosource-snapshots/)

## Changes 

### Since [0.5.1](Release-Notes-0.5.1)

API:

- New Java API (links to examples in [this post](https://groups.google.com/d/msg/eventsourced/3rHOojAdSTI/zs7F9g_ckQEJ))
- Journal creation: `XXXJournalProps(...).createJournal` instead of `Journal(XXXJournalProps(...))` (deprecated)

Journals:

- LevelDB Java port ([#43](https://github.com/eligosource/eventsourced/issues/43), `native` configuration property of [`LeveldbJournalProps`](http://eligosource.github.io/eventsourced/api/0.6/#org.eligosource.eventsourced.journal.leveldb.LeveldbJournalProps))

Snapshots:

- All journals now [support snapshotting](https://github.com/eligosource/eventsourced#configuration) based on the Hadoop `FileSystem` abstraction (incl. local filesystem)

Bug fixes:

- `Message.confirm()` doesn't work for remote channel destinations ([#107](https://github.com/eligosource/eventsourced/issues/107))

Project:

- Upgrades
  - Scala 2.10.2
  - Akka 2.2.0
  - MongoDB Casbah Driver to version 2.6.2
  - Reactivemongo Driver to version 0.9 using Akka 2.2.0
- Documentation
  - Enhancements and additions to user guide sections [channels](https://github.com/eligosource/eventsourced#channels) and [channel recovery](https://github.com/eligosource/eventsourced#channel-recovery-and-usage)

## Contributors

- [choedl](https://github.com/choedl) (dependency fixes, documentation enhancements)
- [cluelessjoe](https://github.com/cluelessjoe) (documentation enhancements)
- [Duncan DeVore](https://github.com/ddevore) ([MongoDB Casbah journal](https://github.com/eligosource/eventsourced/blob/0.6.0/es-journal/es-journal-mongodb-casbah/readme.md#mongodb-casbah-journal) and [MongoDB Reactive journal](https://github.com/eligosource/eventsourced/blob/0.6.0/es-journal/es-journal-mongodb-reactive/readme.md#mongodb-reactive-journal) enhancements)
- [Nicolas Deverge](https://github.com/ndeverge) (documentation enhancements)
- [Scott Clasen](https://github.com/sclasen) ([DynamoDB journal](https://github.com/eligosource/eventsourced/blob/0.6.0/es-journal/es-journal-dynamodb/readme.md#dynamodb-journal) enhancements)

Many thanks to all contributors!