System configuration is split into three objects:

## Static - ```core3.config.StaticConfig```
Configuration is loaded once at startup; any changes made after that require a restart of the application.

## Dynamic - ```core3.config.DynamicConfig```
Configuration is loaded at startup but it can be reloaded at any time while the application is running.

## Runtime - ```core3.config.RuntimeConfig```
Non-persistent configuration that is reset on application restart; controlled by ```core3.core.ComponentManager```