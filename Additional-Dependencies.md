Depending on your data layer setup, you may have to include one or more of the following dependencies:

###### MariaDB
```
libraryDependencies += "org.mariadb.jdbc" % "mariadb-java-client" % "2.0.3"
```

###### Redis
```
libraryDependencies += "com.github.etaty" %% "rediscala" % "1.8.0"
```

###### Elasticsearch
```
libraryDependencies += "com.sksamuel.elastic4s" %% "elastic4s-core" % "5.4.7"
libraryDependencies += "com.sksamuel.elastic4s" %% "elastic4s-tcp" % "5.4.7"
```

###### DistributedCache
```
libraryDependencies ++= Seq(
  "com.typesafe.akka" %% "akka-cluster" % "2.5.3",
  "com.typesafe.akka" %% "akka-cluster-tools" % "2.5.3",
  "com.github.blemale" %% "scaffeine" % "2.1.0"
)
```

###### E-mail support
```
resolvers += "lightshed-maven" at "http://dl.bintray.com/content/lightshed/maven"
libraryDependencies += "ch.lightshed" %% "courier" % "0.1.4"
```

###### CLI support
```
libraryDependencies ++= Seq(
  "org.jline" % "jline" % "3.2.0",
  "com.github.scopt" %% "scopt" % "3.5.0"
)
```

> CouchDB and Solr require no additional libraries