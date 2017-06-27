> Data: **Databases** | [**Containers**](https://github.com/Interel-Group/core3/wiki/Containers) | [**Views**](https://github.com/Interel-Group/core3/wiki/Views)

### Overview
The data management of a core3 application is based around two main concepts: **database abstraction layers** and [containers](https://github.com/Interel-Group/core3/wiki/Containers). In addition to that, there are [views](https://github.com/Interel-Group/core3/wiki/Views) which can be used to further process and group data coming from the databases.

### Database Abstraction Layers (DALs)
#### Core
This DAL does not interact directly with any databases; it only aggregates other DALs.

* All DALs need to be initialized/configured before they are passed to the Core
* Each read operation always retrieves data from the first DAL in the list
* Each write operation sends the data to all DALs defined for that ```ContainerType```

Example ```Core``` setup with Redis:
```scala
import akka.actor.ActorSystem
import akka.util.Timeout
import com.google.inject.{AbstractModule, Provides, Singleton}
import core3.config.StaticConfig
import core3.database._
import core3.database.containers.{BasicContainerDefinition, JsonContainerDefinition, core}
import core3.database.dals.json.Redis
import core3.database.dals.{Core, DatabaseAbstractionLayer}
import core3.workflows._
import net.codingwell.scalaguice.ScalaModule

import scala.concurrent.ExecutionContext
import scala.concurrent.duration._

class Module extends AbstractModule with ScalaModule {

  ...
    type DefsMap = Map[ContainerType, BasicContainerDefinition with JsonContainerDefinition]

    @Provides
    @Singleton
    def provideContainerDefinitions(): DefsMap = {
      val groupDefinitions = 
        new core.Group.BasicDefinition 
          with core.Group.JsonDefinition
      
      val transactionLogDefinitions = 
        new core.TransactionLog.BasicDefinition 
          with core.TransactionLog.JsonDefinition
      
      val localUserDefinitions = 
        new core.LocalUser.BasicDefinition 
          with core.LocalUser.JsonDefinition
    
      Map(
        "Group" -> groupDefinitions,
        "TransactionLog" -> transactionLogDefinitions,
        "LocalUser" -> localUserDefinitions
      )
    }
  
    @Provides
    @Singleton
    def provideDB(definitions: DefsMap)
      (implicit system: ActorSystem, ec: ExecutionContext): DatabaseAbstractionLayer = {
  
      val storeConfig = StaticConfig.get.getConfig("database.redis")
      implicit val timeout = Timeout(StaticConfig.get.getInt("database.requestTimeout").seconds)
  
      val storeActor = system.actorOf(
        Redis.props(
          storeConfig.getString("hostname"),
          storeConfig.getInt("port"),
          storeConfig.getString("secret"),
          storeConfig.getInt("connectionTimeout"),
          definitions,
          storeConfig.getInt("databaseID"),
          storeConfig.getInt("scanCount")
        )
      )
  
      new DatabaseAbstractionLayer(
        system.actorOf(
          Core.props(
            Map(
              "Group" -> Vector(storeActor),
              "TransactionLog" -> Vector(storeActor),
              "LocalUser" -> Vector(storeActor)
            )
          )
        )
      )
    }

  ...

}
```

#### JSON-based
##### [CouchDB](https://github.com/Interel-Group/core3/blob/master/src/main/scala/core3/database/dals/json/CouchDB.scala)

With static configuration:
```javascript
server.static {
  
  ...

  database {
    requestTimeout = 5 //in seconds

    //core3.database.dals.json.CouchDB
    couchdb {
      hostname = "localhost"
      port = 5984
      schema = "https"
      username = "<some user>"
      password = "<some password>"
      cacheOnly = false
    }
  }

  ...

}
```

##### [Elasticsearch](https://github.com/Interel-Group/core3/blob/master/src/main/scala/core3/database/dals/json/ElasticSearch.scala)

> Elasticsearch can be used as a normal data store or for search (or both)

With static configuration:
```javascript
server.static {
  
  ...

  database {
    requestTimeout = 5 //in seconds

    //core3.database.dals.json.ElasticSearch
    // Notes:
    // - Even if ES is deployed as a multi-node cluster, connections should be created for the local node.
    // - If 'searchOnly' is set to false, full container data will be stored; great care must be taken when
    //   storing sensitive data.
    // - If 'coexist' is set to true and:
    //     - if 'searchOnly' is set to true, the 'clear' and 'build' operations will do nothing
    //     - if 'searchOnly' is set to false, the 'clear' and 'build' operations will work as normal
    // - If 'coexist' is set to false, the 'clear' and 'build' operations will work as normal, which will cause
    //   conflicts when a search and a store instance are used for the same container.
    // - Refresh policies:
    //     - NONE -> controlled by ES (default)
    //     - IMMEDIATE -> perform refresh immediately and wait for completion before getting response
    //     - WAIT_UNTIL -> wait until next refresh before getting response
    elastic {
      hostname = "localhost"
      port = 9300
      clusterName = "<some cluster name>"
      searchOnly = false
      coexist = false
      refreshPolicy = "NONE" // [NONE, IMMEDIATE, WAIT_UNTIL]
      scrollSize = 10000
      scrollExpiration = 60 //in seconds
    }
  }

  ...

}
```

##### [Redis](https://github.com/Interel-Group/core3/blob/master/src/main/scala/core3/database/dals/json/Redis.scala)

With static configuration:
```javascript
server.static {
  
  ...

  database {
    requestTimeout = 5 //in seconds

    //core3.database.dals.json.Redis
    redis {
      hostname = "localhost"
      port = 6379
      secret = "<some secret>"
      connectionTimeout = 5 //in seconds
      databaseID = 0
      scanCount = 100
    }
  }

  ...

}
```

##### [Solr](https://github.com/Interel-Group/core3/blob/master/src/main/scala/core3/database/dals/json/Solr.scala)

> Solr can only be used for search

With static configuration:
```javascript
server.static {
  
  ...

  database {
    requestTimeout = 5 //in seconds

    //core3.database.dals.json.Solr
    solr {
      hostname = "localhost"
      port = 8983
      schema = "https"
      username = "<some user>"
      password = "<some password>"
      shardsCount = 1
      replicasCount = 1
      maxCommitTime = 3 //in seconds
    }
  }

  ...

}
```

#### Slick / JDBC
##### [SlickDB](https://github.com/Interel-Group/core3/blob/master/src/main/scala/core3/database/dals/jdbc/SlickDB.scala)

With static configuration:
```javascript
server.static {
  
  ...

  database {
    requestTimeout = 5 //in seconds

    //core3.database.dals.jdbc.SlickDB for MariaDB
    slick {
      databaseName = "<some database name>"
      username = "<some user>"
      password = "<some password>"
    }
  }

  ...

}
```

#### In-memory
##### [MemoryOnly](https://github.com/Interel-Group/core3/blob/master/src/main/scala/core3/database/dals/memory/MemoryOnlyDB.scala)

> **Warning:** This DAL offers no persistence at all and is (probably) only useful for testing!

> No configuration is needed

##### [DistributedCache](https://github.com/Interel-Group/core3/blob/master/src/main/scala/core3/database/dals/memory/DistributedCache.scala)

> A ```DistributedCache``` requires another DAL for persistence

With static configuration:
```javascript
server.static {
  
  ...

  database {
    requestTimeout = 5 //in seconds

    //core3.database.dals.memory.DistributedCache
    // Notes:
    // - A single node cluster can be created by assigning the same local and cluster ports.
    // - The first node to start up in a multi-node cluster must be configured to bind to itself (in the same way as
    //   a single-node cluster configuration).
    // - The initial message synchronization between cluster nodes is configured based on the specified [[syncInterval]]
    //   plus a random number (0-5) of seconds, to try to avoid multiple synchronizations happening at the same time.
    // - If [[preload]] is set to true, the actual preload will be started after a delay, based on [[actionTimeout]].
    // - The Akka config option 'akka.remote.netty.tcp.port' is always overridden by the parameter [[localPort]].
    // - The Akka config option 'akka.actor.provider' is always overridden by the parameter [[actorProvider]].
    // - TLS support for cluster communication is enabled via Netty config. Actual settings can be found in Akka's
    //   Remoting docs (http://doc.akka.io/docs/akka/current/scala/remoting.html).
    // - Message synchronization is performed by broadcasting a local node's last message ID. Should a remote node
    //   find that it is behind that (message IDs are sequential), a full cache reload is triggered
    distributed-cache {
      clusterHost = "<some host>"
      clusterPort = 0
      localPort = 0
      preload = true
      actionTimeout = 5 //in seconds
      containerTypeMaxCacheSize = 1000
      syncInterval = 5 //in seconds
      maxLoadAttempts = 5
      actorProvider = "akka.cluster.ClusterActorRefProvider"
    }
  }

  ...

}
```