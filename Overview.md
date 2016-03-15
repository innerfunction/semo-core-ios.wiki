This page gives a brief overview of the general aims of the Pttn (pronounced _Pattern_) framework and of the concepts it uses.

# Aims
Essentially, Pttn is a system for building a running software system from a file-based configuration. In the case of mobile apps, Pttn allows some or all of the components that make up an app to be instantiated and configured from a configuration file. However, an app's configuration can also be resolved on-the-fly at runtime from app content, making Pttn a particularly effective tool for describing content based apps.

More generally, Pttn aims to be a system for capturing and reusing software patterns. It attempts to do this by allowing commonly used object configurations (and here, configuration is used to refer to both a system's initial runtime settings, and the runtime arrangement of instantiated objects which make up the running system) to be described and parameterized within a Pttn configuration. Configuration parameterization allows a basic configuration template to be reused in different contexts with different values to produce variations in core behaviour.

# Inversion of Control (IoC)
Pttn is an _inversion of control_ framework. This means that the components of a Pttn system, rather than being each responsible themselves for loading their runtime configuration, are instantiated and configured by the Pttn framework. Components are configured using _dependency injection_, which means that the framework uses the reflection features of the Objective-C runtime to set configuration values via component object properties, and allows the framework to link-up co-dependent components of the system in the same way.

# Configurations & Containers
A _container_ loads a _configuration_ and uses the configuration to build an object graph that is housed within the container.

## Named objects
The set of top level properties in a configuration file are referred to as the _named objects_ and are members of the global namespace for a container.

# Configuration format
Pttn uses JSON as its configuration file format. Each JSON object is mapped to an object in the resulting object graph, and the container attempts to map each named property on the JSON to a property of the same name on the resulting object.

## Reserved names
Pttn uses an asterisk to prefix reserved names in a configuration file. There are a small number of reserved names, such as `"*type"` and `"*extends"`; these are described in detail on the Configuration page.

# App container
The _app container_ refers to the top-level container for an app, containing part or all of the app's components, some of which may themselves be nested containers.