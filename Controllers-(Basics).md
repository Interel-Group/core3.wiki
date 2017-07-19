> Controllers: **Basics** | [**Use**](https://github.com/Interel-Group/core3/wiki/Controllers-(Use)) | [**Config**](https://github.com/Interel-Group/core3/wiki/Controllers-(config)) | [**Service Requests**](https://github.com/Interel-Group/core3/wiki/Service-Requests) | [**Users & Tokens**](https://github.com/Interel-Group/core3/wiki/Users,-Tokens-and-Passwords)

### Overview
[Play controllers](https://www.playframework.com/documentation/2.6.x/ScalaActions) are used for performing all HTTP actions. The security features available to the controllers depend on authentication providers that are used (currently only local authentication and [Auth0](https://auth0.com/) are supported).

> **Note:** The actual handler signatures have been removed for brevity; check the ``core3.http.controllers`` package for more details.

> **Warning**: The use of local auth should be avoided for anything but the most trivial of applications. It was created with the intention of providing a basic alternative to Auth0 (and any future providers) and the ability to quickly create a PoC system without much configuration.

### Client Controllers
```scala
trait ClientControllerBase[T <: UserTokenBase] extends InjectedController {
  def AuthorizedAction(requiredGroup: ActionGroup, ... handlers ...): Action[AnyContent]
  def PublicAction(okHandler: ...): Action[AnyContent]
  def LoginAction(... handlers ...): Action[AnyContent]
  def LogoutAction(returnToURI: Option[String] = None): Action[AnyContent]
}
```

#### Available actions:
* ``AuthorizedAction(...)`` - for routes that require authentication and authorization; anything that needs to be secured needs to be built on top of this action
* ``PublicAction(...)`` - for routes that do NOT require authentication and authorization; anything that **needs** to be public can be built on top of this actions but it can also be used to provide one response for authenticated users and a different one for unauthenticated users.
* ``LoginAction(...)`` - for user login handling
* ``LogoutAction(...)`` - for user logout handling

#### Auth0
Users authenticate via Auth0's service which responds with JWT. The token is then used to determine the level of access the user has (if any). The various authentication and authorization options depend almost entirely on the functionality provided by Auth0. 

#### Local
Authentication and authorization data is provided entirely by the local system via a credentials database (and the [LocalUser](https://github.com/Interel-Group/core3/blob/master/src/main/scala/core3/database/containers/core/LocalUser.scala) container). This controller is based on username-password pairs for authentication and a list of available permissions for authorization.

> **Warning**: The use of local auth should be avoided.

### Service Controllers
```scala
trait ServiceControllerBase[T <: UserTokenBase] extends InjectedController {
  def UserAwareAction(requiredScope: ActionScope, ... handlers ...): Action[AnyContent]
  def ClientAwareAction(requiredScope: ActionScope, ... handlers ...): Action[AnyContent]
  def PublicAction(okHandler: ...): Action[AnyContent]
}
```

#### Available actions:
* ``UserAwareAction(...)`` - for routes that require both (non-interactive) client and user security auth
* ``ClientAwareAction(...)`` - for routes that require client-only authentication and authorization
* ``PublicAction(...)`` - for routes that do NOT require authentication and authorization; anything that **needs** to be public can be built on top of this actions but it can also be used to provide one response for authenticated users and a different one for unauthenticated users.

#### Auth0
Uses Auth0 [delegation tokens](https://auth0.com/docs/tokens/delegation) to identify other applications and [user access tokens](https://auth0.com/docs/tokens/access-token) to identify the users of those applications.

#### Local
Works in the same way as the local auth ``ClientController``.

> **Warning**: The use of local auth should be avoided.

### Handler naming:
* ``okHandler`` - handler to be executed when all operations (login, authenticate and authorize, etc) complete successfully
* ``unauthorizedHandler`` - handler to be executed when the user is not authenticated or the authentication failed (depending on action)
* ``forbiddenHandler`` - handler to be executed when the user is authenticated but does not have permission to access the resource