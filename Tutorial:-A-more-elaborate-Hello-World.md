This page describes a slightly more complex version of the [Hello World tutorial](Tutorial%3A-Hello-World). This version showcases some Pttn features not shown in the first tutorial.

# 1. Setup the project
If you followed the original tutorial, then this step can be skipped; otherwise, follow the steps 1-3 in [the original tutorial](Tutorial%3A-Hello-World) to create and configure the Xcode project and modify the app delegate to instantiate an app container.

# 2. Configure the app
If you are reusing the project from the original tutorial then modify the project's `config.json` and replace its contents with the following; otherwise, just create a new file named `config.json`, make sure that it is added to the project, and enter the following JSON:
```JSON
{
  "makeConfigs": {
    "HomeView": {
      "*type": "NavView",
      "rootView": "$rootView"
    }
  },
  "rootView": "@make:HomeView+$rootView@[new:WebView+content@app:home.html]"
}
```

# 3. Create the HTML files
Create a file named `home.html`, add it to the Xcode project and put the following HTML into it:
```HTML
<html>
  <head>
    <title>Home</title>
  </head>
  <body>
  <p>
    <a href="new:WebView+content@helloworld.html">Tap here to say hello!</a>
  </p>
  </body>
</html>
```
Finally, create another HTML file named `helloworld.html` and add the following to it:
```HTML
<html>
  <head>
    <title>Hello!</title>
  </head>
  <body>
    <h1>Hello World!</h1>
  <body>
</html>
```

# 4. Build and run the app
The app should build and run. When the app starts, it will display a white screen with a title bar which says _Home_ and a link at the top of the screen which says _Tap here to say hello!_. Tapping the link should cause the app to navigate to a new screen which this time says _Hello World!_. A back button should appear in the title bar; tapping this will cause the app to return to the home screen.

# Discussion
This version of the _Hello World_ app demonstrates some more features provided by Pttn; these are:
* The use of _parameterized configurations_;
* The use of _compound internal URIs_ to both reference values and resources;
* The use of the _make_ and _new_ internal URI schemes to build components;
* And the ability to use internal URIs as links within HTML content.

Each of these is described in a bit more detail below.

## Parameterized configurations
These are partial configurations containing parameter values which must be provided for the full configuration to be resolved. The _"HomeView"_ configuration shown above is an example of such a configuration:
```JSON
    "HomeView": {
      "*type": "NavView",
      "rootView": "$rootView"
    }
```
Its _"rootView"_ property is mapped to a parameter named `$rootView`. The following sections describe how the parameter value is provided to the configuration.

## Internal URIs
Pttn provides a system of internal URIs which can be used to describe references to values, resources and app components. These URIs are called _internal URIs_ because they are dereferrenced within the Pttn system.

Pttn uses a compound URI format which allows URIs to be nested within other URIs in order to specify the URI parameter values. An example of this nesting is shown in the configuration for the app container's _rootView_:

`make:HomeView+$rootView@[new:WebView+content@app:home.html]`

This shows a parameter named `$rootView` which is mapped to a URI which references the value, `new:WebView+content@app:home.html`. This URI in turn contains a parameter, _content_ which is mapped to the URI `app:home.html`.

The _rootView_ URI also shows how parameter values are provided to a parameterized configuration. The URI parameter, `$rootView`, here also acts as a configuration parameter of the same name, which is used to provide the missing configuration parameter in _HomeView_.

## The make: and new: URI schemes
These are two internal URI schemes provided by the Pttn app container, and which allow components to be instantiated from configurations.

The _make:_ scheme requires that a set of component configuration templates be defined in the app container. These templates are described in the configuration under a property named _"makeConfigs"_. The _make:_ scheme can then be used to resolve these configurations, providing configuration parameters as needed, and to then instantiate an object from the resulting configuration.

The _new:_ scheme is a more direct version of the _make:_ scheme. Instead of working with a configuration template, the _new:_ scheme just specifies an object type which should be instantiated, and can then specify additional configuration properties for the object as URI parameters.

## Using internal URIs as links
The `home.html` file shows how internal URIs can be used as links within HTML:
```HTML
<a href="new:WebView+content@helloworld.html">Tap here to say hello!</a>
```
The `href` attribute of this anchor tag is an internal URI which will instantiate a web view and display the _helloworld.html_ file. Pttn will automatically handle this URI and display the new view by navigating to it.