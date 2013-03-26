The following steps require [sbt](http://www.scala-sbt.org/) 0.12.1 or higher.

## Build definition

<a name="release"/>
### Released versions

[Eventsourced 0.5-M2](Release-Notes-0.5-M2) for Akka 2.1.2 and Scala 2.10.1

    scalaVersion := "2.10.1"

    resolvers += "Eligosource Releases" at "http://repo.eligotech.com/nexus/content/repositories/eligosource-releases"

    libraryDependencies += "org.eligosource" %% "eventsourced-core" % "0.5-M2"
    
    // distributed journal implementations to choose from:
    
    libraryDependencies += "org.eligosource" %% "eventsourced-journal-dynamodb" % "0.5-M2"

    libraryDependencies += "org.eligosource" %% "eventsourced-journal-hbase" % "0.5-M2"

    libraryDependencies += "org.eligosource" %% "eventsourced-journal-mongodb-casbah" % "0.5-M2"

    // local journal implementations to choose from:
    
    libraryDependencies += "org.eligosource" %% "eventsourced-journal-journalio" % "0.5-M2"
    
    libraryDependencies += "org.eligosource" %% "eventsourced-journal-leveldb" % "0.5-M2"
    
    libraryDependencies += "org.eligosource" %% "eventsourced-journal-inmem" % "0.5-M2"
    
    // ...

[Eventsourced 0.4.1](Release-Notes-0.4.1) for Akka 2.0.3 and Scala 2.9.2

    scalaVersion := "2.9.2"

    resolvers += "Akka Releases" at "http://repo.akka.io/releases/"

    resolvers += "Eligosource Releases" at "http://repo.eligotech.com/nexus/content/repositories/eligosource-releases"

    libraryDependencies += "org.eligosource" %% "eventsourced" % "0.4.1"

<a name="snapshot"/>
### Development versions

Eventsourced 0.5-SNAPSHOT for Akka 2.1.2 and Scala 2.10.1

    scalaVersion := "2.10.1"
    
    resolvers += "Eligosource Snapshots" at "http://repo.eligotech.com/nexus/content/repositories/eligosource-snapshots"
    
    libraryDependencies += "org.eligosource" %% "eventsourced-core" % "0.5-SNAPSHOT"
    
    // distributed journal implementations to choose from:
    
    libraryDependencies += "org.eligosource" %% "eventsourced-journal-dynamodb" % "0.5-SNAPSHOT"

    libraryDependencies += "org.eligosource" %% "eventsourced-journal-hbase" % "0.5-SNAPSHOT"

    libraryDependencies += "org.eligosource" %% "eventsourced-journal-mongodb-casbah" % "0.5-SNAPSHOT"

    // local journal implementations to choose from:
    
    libraryDependencies += "org.eligosource" %% "eventsourced-journal-journalio" % "0.5-SNAPSHOT"
    
    libraryDependencies += "org.eligosource" %% "eventsourced-journal-leveldb" % "0.5-SNAPSHOT"
    
    libraryDependencies += "org.eligosource" %% "eventsourced-journal-inmem" % "0.5-SNAPSHOT"
    
    // ...

<a name="native"/>
### Running native code

This section is only relevant if you want to use the [`LeveldbJournal`](http://eligosource.github.com/eventsourced/api/snapshot/#org.eligosource.eventsourced.journal.leveldb.LeveldbJournalProps) in your sbt project. Running native libraries (such as [LevelDB](http://code.google.com/p/leveldb/)) from within an sbt project has some issues as described in [sbt issue #358](https://github.com/sbt/sbt/issues/358). 

To get it running in your sbt project, a few additional steps are required. The following example adds two new custom tasks, `run-nobootcp` and `test:run-nobootcp` to your project's Build.scala file. They are equivalent to sbt's default `run-main` and `test:run-main` tasks but do not add the Scala library to the boot classpath. 

    import sbt._
    import Keys._

    object MyBuild extends Build {
      ...

      lazy val myProject = Project(
        id = "myProject",
        base = file("."),
        settings = Defaults.defaultSettings ++ Seq(
          ...,
          mainRunNobootcpSetting,
          testRunNobootcpSetting
        )
      )

      val runNobootcp =
        InputKey[Unit]("run-nobootcp", "Runs main classes without Scala library on the boot classpath")

      val mainRunNobootcpSetting = runNobootcp <<= runNobootcpInputTask(Runtime)
      val testRunNobootcpSetting = runNobootcp <<= runNobootcpInputTask(Test)


      def runNobootcpInputTask(configuration: Configuration) = inputTask {
        (argTask: TaskKey[Seq[String]]) => (argTask, streams, fullClasspath in configuration) map { (at, st, cp) =>
          val runCp = cp.map(_.data).mkString(pathSeparator)
          val runOpts = Seq("-classpath", runCp) ++ at
          val result = Fork.java.fork(None, runOpts, None, Map(), false, LoggedOutput(st.log)).exitValue()
          if (result != 0) error("Run failed")
        }
      }
    }

Use these new tasks to run main classes that use the library's LevelDB-based journal. For example, to run the main class `org.example.MyClass` (compiled from sources under `src/main/scala`) execute

    sbt 'run-nobootcp org.example.MyClass'

To get LevelDB running within your tests, you'll need to start your testing framework without the Scala library on the boot classpath. This project's [Build.scala](https://github.com/eligosource/eventsourced/blob/master/project/Build.scala) file demonstrates how this can be done for [ScalaTest](http://www.scalatest.org/), [another example](https://github.com/reportgrid/leveldbjni-specs/blob/master/project/Build.scala) demonstrates how this can be done for [Specs2](http://etorreborre.github.com/specs2/).
