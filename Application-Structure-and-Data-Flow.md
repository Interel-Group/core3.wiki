The ``core3`` framework does not attempt to force any particular structure for applications based on it and following are just two possible approaches.

> It is perfectly acceptable to work with the data layer directly and not use a [workflow engine](https://github.com/Interel-Group/core3/wiki/Workflow-Engine) at all. The only restriction is to have all data access happen via [containers](https://github.com/Interel-Group/core3/wiki/Containers).

> It is also possible to use nothing other than the [http controllers](https://github.com/Interel-Group/core3/wiki/Controllers-(Basics)) to create a simple service, although, that limits the authentication and authorization options (for example, local auth requires a DB).

### Combined Engine and UI
The easiest way to create a complete application with ``core3`` is to have all components in one system/project. This avoids the complexities of managing multiple dependencies, auth configs and inter-app communication; all requests to the [workflow engine](https://github.com/Interel-Group/core3/wiki/Workflow-Engine) are done as regular function calls. What this means is that all [containers](https://github.com/Interel-Group/core3/wiki/Containers), [workflows](https://github.com/Interel-Group/core3/wiki/Workflows) and application logic reside in the same repo.

![Combined Engine and UI](https://ibin.co/3In5YMDwgsb5.png)

### Standalone Engine and UI
With more complex systems, it is probably better to separate a system's distinct components into their own applications and repos. For example:

* ``<system-name>-containers`` - definition of all containers to be used by the system
* ``<system-name>-workflows`` - definition of all workflows; depends on ``<system-name>-containers``
* ``<system-name>-engine`` - backend application codebase; depends on ``<system-name>-containers`` and ``<system-name>-workflows``
* ``<system-name>-ui`` - frontend application codebase; depends on ``<system-name>-containers`` and ``<system-name>-workflows``

This has the obvious disadvantage of having to update and release all dependant projects every time a change is made to a container. The advantage is having a (subjectively) cleaner and easier to manage codebase.

![Standalone Engine and UI](https://ibin.co/3In5cPs6cTad.png)
