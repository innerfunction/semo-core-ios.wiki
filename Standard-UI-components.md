# Standard UI view
Pttn provides a minimal standard UI view component which provides general view functionality. The implementation is a subclass of `UIViewController`.

## Layouts
The basic view component can be configured to load and display a nib file by setting its `layoutName` property to the name of the nib file.

_TODO: Configuring views within the layout; emphasise using layouts as view containers for components_

## View behaviours

## Messages

# WebView
The `WebView` component is used to display HTML files and other web content.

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

# NavigationView

# UI configuration proxies
## Text styles
## Label proxy
## Text field proxy
## Bar button item proxy
