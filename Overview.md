This page gives a brief overview of the concepts used in PTRN.

# Inversion of Control (IoC)
PTRN is an _inversion of control_ framework. This means that the components of a system based on PTRN, rather than being each responsible themselves for loading their runtime configuration, are instantiated and configured by the framework. Components are configured using _dependency injection_, which means that the framework uses the reflection features of the runtime to set configuration values via component object properties, and allows the framework to link-up co-dependent components of the system.

# Configurations & Containers
A _container_ loads a _configuration_ and uses the configuration to build an object graph that is housed within the container.

## Named objects
The set of top level properties in a configuration file are referred to as the _named objects_ and are members of the global namespace for a container.

# Configuration format
PTRN uses JSON as its configuration file format. Each JSON object is mapped to an object in the resulting object graph, and the container attempts to map each named property on the JSON to a property of the same name on the resulting object.

## Reserved names
PTRN uses an asterisk to prefix reserved names in a configuration file. There are a small number of reserved names, such as `"*type"` and `"*extends"`; these are described in detail on the Configuration page.

# App container
The _app container_ refers to the top-level container for an app, containing part or all of the app's components, some of which may themselves be nested containers.