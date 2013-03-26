(originally posted [here](https://groups.google.com/d/msg/eventsourced/qhX5zuOGsBM/catBM3DlSx4J))

[Eventsourced](https://github.com/eligosource/eventsourced/tree/0.5-M1) is a library that adds [event-sourcing](http://martinfowler.com/eaaDev/EventSourcing.html) to [Akka](http://akka.io) actors via stackable traits. 

## Documentation

- [User guide](https://github.com/eligosource/eventsourced/tree/0.5-M1#readme)
- [API docs](http://eligosource.github.com/eventsourced/api/0.5/#org.eligosource.eventsourced.core.package)
- [Installation](Installation)

## Repositories

- [Releases repository](http://repo.eligotech.com/nexus/content/repositories/eligosource-releases/)
- [Snapshots repository](http://repo.eligotech.com/nexus/content/repositories/eligosource-snapshots/)

## Changes

since version [0.4.1](Release-Notes-0.4.1).

### Journals

- Journal config APIs
  - [LeveldbJournalProps](http://eligosource.github.com/eventsourced/api/0.5/index.html#org.eligosource.eventsourced.journal.LeveldbJournalProps)
  - [JournalioJournalProps](http://eligosource.github.com/eventsourced/api/0.5/index.html#org.eligosource.eventsourced.journal.JournalioJournalProps)
- Journal [provider API](http://eligosource.github.com/eventsourced/api/0.5/#org.eligosource.eventsourced.core.Journal)
- [Throttled replay](http://eligosource.github.com/eventsourced/api/0.5/#org.eligosource.eventsourced.journal.LeveldbJournalProps) (LeveldbJournal only)
- LeveldbJournal now [running on Windows](https://github.com/eligosource/eventsourced/issues/23) (in addition to Mac and Linux)

### Processors and channels

- Channel config API extensions
  - [ReliableChannelProps](http://eligosource.github.com/eventsourced/api/0.5/#org.eligosource.eventsourced.core.ReliableChannelProps) (incl. more redelivery options)
  - [DefaultChannelProps](http://eligosource.github.com/eventsourced/api/0.5/#org.eligosource.eventsourced.core.ReliableChannelProps)
- Automatically deregister stopped processors and channels from [EventsourcingExtension](http://eligosource.github.com/eventsourced/api/0.5/#org.eligosource.eventsourced.core.EventsourcingExtension)

### Message

- `senderMessageId` field removed from `Message` ([#44](https://github.com/eligosource/eventsourced/issues/44), see also [idempotency](https://github.com/eligosource/eventsourced/tree/0.5-M1#idempotency))

### Misc 

- [Custom serialization](https://github.com/eligosource/eventsourced/tree/0.5-M1#serialization)
- [Non-blocking recovery](https://github.com/eligosource/eventsourced/tree/0.5-M1#non-blocking-recovery)

### Project

- OSGi metadata ([#34](https://github.com/eligosource/eventsourced/pull/34))
- Upgrades
  - Scala 2.10.0
  - Akka 2.1.0 
- Further examples
  - [Eventsourced state machines](https://github.com/eligosource/eventsourced/tree/0.5-M1#state-machines)
  - [Eventsourced actor clustering](https://github.com/eligosource/eventsourced/tree/0.5-M1#clustering)
- Documentation
  - [User guide](https://github.com/eligosource/eventsourced/tree/0.5-M1#readme) enhancements
  - [FAQ page](https://github.com/eligosource/eventsourced/wiki/FAQ) started

## Contributors

- [Raman Gupta](https://github.com/rocketraman) (configurable dispatchers for journals, OSGi metadata)

Many thanks to all contributors!
