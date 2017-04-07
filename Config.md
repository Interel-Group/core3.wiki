System configuration is based on [Lightbend's Config](https://github.com/typesafehub/config) and it is split into three objects:

## Static - ```core3.config.StaticConfig```
Configuration is loaded once at startup; any changes made after that require a restart of the application.

The reference config can be found [here](https://github.com/Interel-Group/core3/blob/master/src/main/resources/static_ref.conf).

## Dynamic - ```core3.config.DynamicConfig```
Configuration is loaded at startup but it can be reloaded at any time while the application is running.

The reference config can be found [here](https://github.com/Interel-Group/core3/blob/master/src/main/resources/dynamic_ref.conf).

## Runtime - ```core3.config.RuntimeConfig```
Non-persistent configuration that is reset on application restart; controlled by ```core3.core.ComponentManager```

The reference config can be found [here](https://github.com/Interel-Group/core3/blob/master/src/main/scala/core3/config/RuntimeConfig.scala).