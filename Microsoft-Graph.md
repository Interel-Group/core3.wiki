``core3`` has basic support for making requests to the [Microsoft Graph API](https://graph.microsoft.io) via [MicrosoftGraphConnection](https://github.com/Interel-Group/core3/blob/master/src/main/scala/core3/http/requests/MicrosoftGraphConnection.scala) and its corresponding [ServiceConnectionComponent](https://github.com/Interel-Group/core3/blob/master/src/main/scala/core3/http/requests/msgraph/ServiceConnectionComponent.scala).

### Links
* [Microsoft Graph API](https://graph.microsoft.io)
* [Microsoft Graph API Documentation](https://developer.microsoft.com/en-us/graph/docs/concepts/overview)
* [Microsoft App Registration Portal](https://apps.dev.microsoft.com/)
* [Azure AD](https://manage.windowsazure.com)
* [Microsoft Azure Portal](https://portal.azure.com)
* [Microsoft JSON Web Keys](https://login.windows.net/common/discovery/keys)

### Initialization
```scala
import akka.actor.ActorSystem
import akka.util.Timeout
import com.google.inject.{AbstractModule, Provides, Singleton}
import core3.config.StaticConfig
import core3.http.requests.{MicrosoftGraphConnection, msgraph}
import net.codingwell.scalaguice.ScalaModule
import play.api.libs.ws.WSClient

import scala.concurrent.ExecutionContext
import scala.concurrent.duration._


class Module extends AbstractModule with ScalaModule {

    //...

    @Provides
    @Singleton
    def provideGraphConnection(
      ws: WSClient,
      system: ActorSystem
    )(implicit ec: ExecutionContext): MicrosoftGraphConnection = {
      implicit val timeout = Timeout(15.seconds)
    
      new MicrosoftGraphConnection(
        system.actorOf(
          msgraph.ServiceConnectionComponent.props(
            ws,
            StaticConfig.get.getConfig(
              "security.authentication.services.<SOME_MICROSOFT_GRAPH_SERVICE_NAME>"
            )
          )
        )
      )
    }
    
    //...

}

```

### Use
```scala
    val connection: MicrosoftGraphConnection = ...
    
    //https://developer.microsoft.com/en-us/graph/docs/api-reference/v1.0/api/user_list
    val (resultCode, users): Future[(Int, JsValue)] =
      connection.get("/users")
    
    val someUserID = ...
    val someEventData = Json.obj(
      ...
    )
    
    //https://developer.microsoft.com/en-us/graph/docs/api-reference/v1.0/api/user_post_events
    val (resultCode, createResult): Future[(Int, JsValue)] =
      connection.post(s"/users/$someUserID/events", Some(someEventData))
```

## Application Setup
1. Register application - [Microsoft App Registration Portal](https://apps.dev.microsoft.com/)
2. Add application secret (Generate New Password)
3. Add application permissions (user delegation is not supported)
4. Update any other settings as needed
5. Give admin consent via [Azure AD](https://manage.windowsazure.com) (may also be possible via [Microsoft Azure Portal](https://portal.azure.com))
6. Done

## Configuration
> Only `tenantID`, `clientId` and `clientSecret` should be needed. All other options can be kept as they are.

```javascript
server.static {
  security {
    authentication {
      services {
        SOME_MICROSOFT_GRAPH_SERVICE_NAME {
          uri = "https://graph.microsoft.com"
          authProvider = "https://login.microsoftonline.com"
          tenantId = "<some tenant GUID or friendly name>"
          clientId = "<some application ID>"
          clientSecret = "<some client secret>"
          scope = ".default"
          jwksUri = "https://login.windows.net/common/discovery/keys"
        }
      }
    }
  }
}
```

Parameter | Found In
--- | ---
``tenantId`` | [Microsoft Azure Portal](https://portal.azure.com) -> ``Azure Active Directory`` -> ``Properties`` -> ``Directory ID``
``clientId`` | [Microsoft App Registration Portal](https://apps.dev.microsoft.com/) -> ``App ID / Client ID``
``clientSecret`` | [Microsoft App Registration Portal](https://apps.dev.microsoft.com/) -> _select application_ -> ``Generate New Password``