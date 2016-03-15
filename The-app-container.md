Pttn provides a special container type for app components. The app container is intended as a container for all components used by an app (including both UI and non-UI components), but can also be used in a hybrid setup where the main app is external of the container and just some of the app's components are setup and managed by Pttn.

# App container features
An app container has the following main features:

## The root view
This is a property of the app container and should provide the view (i.e. UIViewController instance) that should be bound to the app window as the main view when the app starts. 

## Globals
The app container provides a set of standard values describing different aspects of the container's runtime environment. These can be accessed from within a configuration value template.

Example globals are:
* `platform.name`: Identifies the name of the platform the container is running on, e.g. ios or android.
* `locale`: Provides information about the device's default locale.

## Named objects
The container maintains a set of _named objects_ which are defined as the top-level properties of the container's configuration. Some of these will correspond to container properties, if the container has a property with the same name.

## Services
Services are special components that receive notification of when the container is started or stopped. Services are implemented using the `IFService` protocol, and can be defined anywhere within a container's object graph.

## Messages
Messages are a mechanism for allowing components within a container to communicate with other components. The simplest messages are simply string names sent from one component to another. More complex messages can also specify message parameters and a message target. Messages are normally sent from the app UI, and are normally described using the `post:` URI scheme, described below.

# URI schemes
The app container provides a small number of URI schemes additional to the standard built-in schemes.

## named:
References a named object within the current container. For example, `named:rootView` will return the app container's root view.

The initial name can be followed by a key path suffix. This allows nested properties of a named object to referenced, e.g. `named:documentService.factories.viewFactory`.

The `named:` scheme is an important feature of Pttn, as it allows component configurations to discover and reference other components which have been built by the container.

## new: and make:
These two schemes provide a concise, shorthand method for defining short object configurations with a single string using the compound URI format. Both schemes operate in broadly the same way, although the `make:` scheme is better for configuration reuse.

The `new:` scheme uses the URI name as the name of an object type or class to instantiate, and then uses the URI parameters as configuration properties of the new object. So for example, the URI `new:WebView+title=Help+content@app:help.html` will instantiate a `WebView` object and configure its `title` and `content` properties.

The `make:` scheme is similar, but uses the configuration extension mechanism to build the object configuration before instantiating the object. The `make:` scheme relies on special container named object called `"makeConfigs"`; this is a map of pre-defined component configurations which are to be used by the `make:` scheme. When evaluating a URI, the `make:` scheme uses the URI name as the name of the configuration within `"makeConfigs"` which should be extended. The URI parameters are then used as the additional properties to be copied over the extended configuration. URI parameter names can be prefixed with `$` to specify configuration parameters. For example, `make:StandardWebView+$Title=Help+$Content@app:help.html`.

## post:
The `post:` scheme is used to define messages which should be posted by one component to another. The URI name specifies by the message name, and the URI fragment can be used to specify the message target (i.e. the name of the component to send the message to). Any URI parameters are resolved and attached to the message as message parameters.