Dependency injection (DI) is the main mechanism by which PTRN loads and configures an object graph. It relies heavily on the language reflection features of the Objective-C runtime. The following sections describe some of the detail of how DI works in PTRN.

# Basic operation
When a container loads a configuration, represented as a dictionary or map of name/value pairs, the container iterates over each configuration name and attempts to map the value to a property of the same value on the object being configured. Initially, the object being configured is the container itself (which has some special behaviour regarding its properties, described below); but for non-primitive property types, the container will attempt to build a property value by instantiating a new object of an appropriate type, and repeating the basic configuration operation on that object using the properties on the configuration value.

# Property mapping
In Objective-C, the configurable properties of an object are declared on the object's class using the standard `@property` keyword. The property can then be referenced by a configuration by using the same name as declared in the class.

# Primitive values
Properties mapped to primitive values (e.g. BOOLeans, floats, integers; but also NSStrings, NSNumbers) can be configured using the appropriate JSON equivalent value, e.g. `true/false` for BOOL, JSON numbers for numeric values and JSON strings for NSString values.

# Type mapping
More complex types must be configured using a JSON object, and in the most general case the JSON object needs to specify a _type hint_ (or more generally, an _instantiation hint_) which tells the container the class of the object that needs to be instantiated as the property value.

PTRN supports a few different instantiation hints; all hints are properties with a reserved name, whose value the container can use to instantiate an object of the correct class.

The first instantiation (type) hint is `"*ios-class"`. (The * prefix indicates a reserved word; the ios- part indicates that the property is specifically for use in an iOS runtime). The property value is the name of the class which should be instantiated as the configuration value.

The second hint is `"*type"`. The hint value is a name which is mapped to a classname within the container configuration. Using *type allows configurations to be defined in a cross-platform manner (i.e. suitable for reuse on iOS or Android) provided that the type name is mapped to a suitable classname on each platform.

The third hint is `"*factory"`. The hint value should resolve to a factory object within the container, which is able to instantiate an object of the required class using the available configuration.

# Property type inference
Often, explicit type hints are not needed in a configuration, as the container can unambiguously infer the correct type of a property value from the property definition. If an object configuration does not contain any type or instantiation hint then the container will always attempt to instantiate the value by inferring the correct type.

# Object factories
Any object which implements the `IFIOCObjectFactory` protocol can be used as an object factory by a container, and can be referenced by a configuration using the *factory reserved property name. An object factory when called by a container is passed the full configuration of the object to instantiate, and takes over full responsibility for building an object using the configuration from the container. Once the factory returns its result, the container resumes responsibility for configuring the client object property with the returned value.

# Configuration lifecycle methods
PTRN provides the `IFIOCConfigurable` protocol for objects which wish to be notified immediately before and after their properties are configured. This can be useful in some cases, e.g. to ensure that initial object state is correctly setup from configured values.

# Collections
The PTRN container is capable of configuring property values which are dictionaries (maps) or arrays (lists) of values. However, the container cannot infer the correct type of collection members, so in these cases the configuration for each member must include an instantiation hint. In cases where each collection member is of the same type, it is possible for the object which owns the collection to implement the `IFIOCTypeInspectable` protocol. This protocol defines a method which allows the container to interrogate the object for the member class of a named collection property of the object.

# Implicit dependency order
It is possible for the container configuration to describe dependencies between objects in the same configuration (i.e. a property value may be another configured object within the container). In these cases, it is possible for an object to be referenced as a value before it has been configured by the container. The PTRN container is able to detect these conditions and to implicitly arrange the order objects are configured in order to ensure that any object is configured before it is used as a property value. The container does this simply by detecting when a not-yet configured object is about to be used as property value, and then temporarily suspending the configuration of the current object in order to build the new object value; once the new object is built, it then returns to configuring the original object. This process can be nested as many times as is necessary. The net effect is that dependent objects are built before they are used by depending objects.

## Circular dependencies
It is possible for a PTRN configuration to contain circular dependencies between objects (e.g. A uses B as a property value, which in turn uses A as a property value). The container will detect when circular dependencies occur, and in those cases will defer the final configuration of the dependent object until after the dependent object is fully configured. This means that when circular dependencies are present, some objects will be configured with property values which themselves aren't yet fully configured; however, the object graph described in the configuration will be fully realised. (Another subtle difference caused by circular dependencies is that the configuration lifecycle methods defined by IFIOCConfigurable won't nest cleanly within any corresponding calls on the depending object, but instead the after-configuration calls will occur after the after-configuration call on the depending object; however, this is unlikely to be a problem is most use cases).

# Container properties and named objects
The properties of the JSON configuration are normally mapped to the properties of the same name on the configured object. But when the configured object is the container itself, the configuration properties are primarily mapped to the set of named components within the container. Only after that, the configured value is also mapped to a container property if the container has a property of the same name and of a compatible type.

# Configuration proxies
It is possible to register a class with the container which should be instantiated in place of another class of a specified name, when instantiating a property value. The instance of the alternative class is then configured by the container, and once its configuration is complete, the instance is interrogated for the value to use as property value to inject into the client object. These alternative objects are called _configuration proxies_, as they are configured on behalf of another value type but ultimately resolve to that type. They are particularly useful for providing a standard cross-platform configuration interface (i.e. set of property names) for system types, e.g. UI classes. They can also provide ways to map string labels to enumerated values.