> Data: [**Databases**](https://github.com/Interel-Group/core3/wiki/Databases) | [**Containers**](https://github.com/Interel-Group/core3/wiki/Containers) | **Views**

### Overview
The data management of a core3 application is based around two main concepts: [database abstraction layers](https://github.com/Interel-Group/core3/wiki/Databases) and [containers](https://github.com/Interel-Group/core3/wiki/Containers). In addition to that, there are **views** which can be used to further process and group data coming from the databases.

### Views
Views provide a way to filter and transform associated container data, before any response is sent to a user/service.

```scala
//Base container view trait
trait ContainerView {
  def coreObjectID: ObjectID
  def coreObjectType: ContainerType
  def viewType: ContainerViewType
  def isAssociatedWith(container: Container): Boolean
  val fieldQueries: Map[String, ContainerQueryData]
  protected val fieldData: mutable.HashMap[String, Vector[Container]]

  def loadFieldData(field: String, data: Vector[Container]): Unit = {
    if (fieldData.contains(field)) {
      fieldData.put(field, data.map(c => c))
    }
  }

  def loadFieldsData(data: Map[String, Vector[Container]]): Unit = {
    data.foreach {
      case (field, currentData) => loadFieldData(field, currentData)
    }
  }
}

//Container view companion trait
trait JSONContainerViewCompanion {
  def toJsonData(container: ContainerView): JsValue
  def fromJsonData(data: JsValue): ContainerView
}
```

#### Core views
* ```Group``` - A ``Group`` container only stores a list of object IDs and not the actual data. This view retrieves all of those objects.

#### Defining your own
1. Extend the class trait (``ContainerView``) and define all view fields and queries: 
```scala
import core3.database.containers.{Container, JSONConverter, JsonDataFormat}
import core3.database.views.{ContainerQueryData, ContainerView, JSONContainerViewCompanion}
import core3.database.{ContainerType, ContainerViewType, ObjectID, containers}
import play.api.libs.json._

import scala.collection.mutable

case class Group(private val core: containers.core.Group) extends ContainerView {

  //... constructors, additional members, etc ...

  override protected val fieldData: mutable.HashMap[String, Vector[Container]] = mutable.HashMap(
    "items" -> Vector.empty[Container]
  )

  override val fieldQueries = Map(
    "items" -> ContainerQueryData(
      containerType = core.itemsType,
      withFilter = {
        container =>
          core.items.contains(container.id)
      }
    )
  )

  //... constructors, additional members, etc ...

}
```

2. Extend the companion trait (``JSONContainerViewCompanion``) and define the JSON serialization methods:
```scala
import core3.database.containers.{Container, JSONConverter, JsonDataFormat}
import core3.database.views.{ContainerQueryData, ContainerView, JSONContainerViewCompanion}
import core3.database.{ContainerType, ContainerViewType, ObjectID, containers}
import play.api.libs.json._

import scala.collection.mutable

object Group extends JSONContainerViewCompanion {
  def apply(core: containers.core.Group, items: Vector[Container]) = new Group(core, items)

  private val writes = Writes[Group] {
    obj =>
      // ... impl ...
  }

  private val reads = Reads[Group] {
    json =>
      // ... impl ...
  }

  def toJsonData(container: ContainerView): JsValue = Json.toJson(container.asInstanceOf[Group])(writes)
  def fromJsonData(data: JsValue): ContainerView = data.as[Group](reads)
}
```
3. Done

> For complete container view implementations, see the [core views package](https://github.com/Interel-Group/core3/tree/master/src/main/scala/core3/database/views/core).

### Container Query Data
The ``ContainerQueryData`` class describes how to retrieve the data for a specific view field:
```scala
/**
  * Class for storing container query configuration data.
  *
  * @param queryType       the query type to be performed
  * @param containerType   the container type to query
  * @param customQueryName the name of a custom query to execute (required, if query type is 'Custom')
  * @param queryParams     the parameters to use for the query (required, if query type is 'Custom')
  * @param withFilter      a function to be used for filtering the query results
  */
case class ContainerQueryData(
  queryType: QueryType,
  containerType: ContainerType,
  customQueryName: Option[String],
  queryParams: Option[Map[String, String]],
  withFilter: Option[(Container) => Boolean]) {
}
```

> **Note:** Performing generic queries and filtering on them should be avoided as that retrieves all containers for the specified type.