This page describes a slightly more complex version of the [Hello World tutorial](Hello-World-tutorial). This version showcases some Pttn features not shown in the first tutorial.

# 1. Setup the project
If you followed the original tutorial, then this step can be skipped; otherwise, follow the steps 1-3 in [the original tutorial](Hello-World-tutorial) to create and configure the Xcode project and modify the app delegate to instantiate an app container.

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
Then create a file named `home.html`, add it to the Xcode project and put the following HTML into it:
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

# 3. Build and run the app
The app should build and run. When the app starts, it will display a white screen with a title bar which says _Home_ and a link at the top of the screen which says _Tap here to say hello!_. Tapping the link should cause the app to navigate to a new screen which this time says _Hello World!_. A back button should appear in the title bar; tapping this will cause the app to return to the home screen.

# Discussion
This version of the _Hello World_ app introduces a few new features supported by Pttn. Specifically, these are:
* The use of _parameterized configurations_;
* The use of _compound internal URIs_ to both reference values and resources;
* The use of the _make_ and _new_ internal URI schemes to build components;
* And the ability to use internal URIs as links within HTML content.

Each of these is described in a bit more detail below.

_TODO_
