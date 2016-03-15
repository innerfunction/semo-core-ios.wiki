# Standard UI view
Pttn provides a minimal standard UI view component which provides general view functionality. The implementation is a subclass of `UIViewController`.

## Layouts
The basic view component can be configured to load and display a nib file by setting its `layoutName` property to the name of the nib file.

_TODO: Configuring views within the layout; emphasize using layouts as view containers for components_

## View behaviours
A view's basic operation can be extended or modified by attaching additional view behaviours through the view component's configuration.

A view behaviour is an object which conforms to the `IFViewBehaviour` protocol. Currently, this protocol allows a behaviour to do something when a view is opened, or to respond to a message sent to a view (before the view's default message handler kicks in).

A behaviour is attached to a view using the view's `behaviour` property; alternatively, multiple behaviours can be attached by specifying the list of behaviours using the view's `behaviours` property.

## Messages
Different view component types can respond to messages sent to them. (Messages sent to UI components are often called _actions_, as they often cause something to happen in the UI; e.g. an _open_ message will cause the app to navigate to a new view).

The standard view component responds to the following messages:
* _toast_: Display an Android style popup message. The message should have a `message` parameter specifying the text of the message to be displayed.
* _show-image_: Display an image in a modal popup within the current view. The message should have an `image` parameter with the image to be displayed.

# WebView
The `WebView` component is used to display HTML files and other web content. The following are the main configuration properties it provides:
* `content`: The content to be displayed; typically specified as an HTML string, or a reference to an HTML file.
* `useHTMLTitle`: If _true_ then the view's title is taken from the HTML document being displayed by the view.
* `loadingImage`: When a web view is first displayed, there can be a short delay whilst the web view initializes, and this can result in a blank screen being displayed for that duration. This property allows an image to be specified which is displayed whilst this initialization is taking place. The image is hidden as soon as the web view's content has loaded.

## Messages
Web views respond to a `load` message by loading new content into the view. The message should have a `content` parameter with the new content to be loaded.

## URL loading behaviour
A web view's URL loading behaviour is configurable, but by default links to external web content (e.g. HTTP based links to websites) are dispatched to the platform to be opened in the device's browser. This default behaviour can be modified so that all URLs are loaded within the web view; or so that only a set of defined URLs are opened in the view, with the rest dispatched to the platform.

Links within the web view content can also be specified using internal URIs. These links are then posted as Pttn messages, and can be used to implement links to other internal content. The app will load the content into a new view component and then navigate to that new view.

# TableView
The `TableView` component can display tabulated data.

## Table data
A table view requires that the table data is presented to it in a specific JSON format. For non-grouped tables, the data should be presented as an array of row data. The following properties are recognized on row data:
* `title`: The main row label text.
* `description`: Optional additional text to display on the row.
* `image`: An optional row image.
* `accessory`: An optional name identifying the symbol to display on the right of the row.
* `action`: An optional action to be fired when the row is selected.

Grouped tables can be thought of as multiple sub-lists of data displayed in a single table view. Grouped table data should be presented as an array of group descriptions, where each group includes a list of the row it contains in the format described above. Each group description can have the following properties:
* `sectionTitle`: The group name.
* `sectionData`: The group's row data.

# SlideView
A slide view allows a main view to be displayed with an additional secondary view which is accessed from the side of the screen using a swipe gesture. It is typically used to implement a side menu which can be opened by swiping from the left or right of the screen.

A slide view is configured with two main properties, each of which is also a view component:
* `mainView`: This it the view which is normally visible.
* `slideView`: The view which is revealed by the swipe gesture.

## Messages
Slide views respond to the following action messages:
* `open`: Display a new view in the slide view's main view area. The message must have a `view` parameter specifying the view to open.
* `open-in-slide`: Same as the `open` message, except that it displays the new view in the slide view area.
* `show-slide`: Make the slide view area visible.
* `hide-slide`: Hide the slide view area.
* `toggle-slide`: Toggle the visibility of the slide view area, i.e. if it is hidden then make it visible, and vice versa.

In addition, the slide view can route messages to its different view areas when the message has `#main` or `#slide` fragment identifiers.

# NavigationView
A navigation view supports the sequential display of views as the user navigates through the UI, with back functionality for returning to previously visited views. On iOS it is implemented as an extension of the _UINavigationController_ class.

A navigation view is configured with an initial `rootView` property.

## Messages
Navigation views respond to the following action messages:
* `open`: Navigate to a new view. The message must have a `view` parameter specifying the view to be opened.
* `back`: Navigate back to the previously visible view.
* `home`: Navigate back to the root view.

# UI configuration proxies
Pttn provides a number of configuration proxies for UI components, in order to provide a standard configuration interface for those components. These proxies are:

## Text styles
Allows text presentation to be controlled using the following properties:
* `fontName`
* `fontSize`
* `textColor`
* `backgroundColor`
* `textAlign`: Values are _left_, _center_, _right_.
* `bold`: A boolean; if _true_ then the text is displayed in bold.
* `italic`: A boolean.

Note that colours are specified as HTML-style hex values, e.g. `#RRGGBB`.

## Label proxy
Allows a text label to be configured using the following properties:
* `text`: The text the label should display.
* `style`: Text style options (see previous section).

## Text field proxy
Allows a text input field to be configured using the following properties:
* `text`: The text the field should initially display.
* `style`: Text style options (see above).
* `keyboard`: The type of keyboard to display when editing the field. Values are:
  * `default`
  * `web`
  * `number`
  * `phone`
  * `email`
* `autocapitalization`: How the input applies auto-capitalization. Values are:
  * `none`
  * `words`
  * `sentences`
  * `all`

## Bar button item proxy
Used to configure a button that appears in the view's title bar, using the following properties:
* `title`: The text to display in the button.
* `image`: An image to display in the button.
* `action`: The action the button should post when tapped.
