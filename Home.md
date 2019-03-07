Welcome to the svycanvas wiki!

This wiki provides comprehensive documentation for using the **svycanvas** web-component, which allows you to create and display an interactive canvas within Servoy's NGClient.

# Getting Started
First import the component using one of the release [binaries](https://github.com/Servoy/svycanvas/releases) or via Servoy's Web Package Manager.

If you would like to see the component in an example install the included solution, [svyCanvasExample.servoy](https://github.com/Servoy/svycanvas/releases).

# Example Usage
First add the component to a form by dragging it into the form using the Palette Wizard.  It should be under Canvas (Canvas).

# API Documentation 

## Method Summary
### onClick
Returns the item ID and object selected.

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
String| id | ID of selected object if it has one. | Optional
Object| object | returns object selected.  | Required

### onModified
When canvas is modified execute this handler.

### ZoomOnPoint
Zoom on a particular point.

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Number| x | X coordinate | Required
Number| y | Y coordinate | Required
Number| zoomLevel | How far to zoom (0+)  | Required

## Component Properties

Type | Name | Summary | Required
--- |--- | --- | ---
Array<canvasObjects> | canvasObjects | An array of canvas objects to be display | Optional
Object | canvasOptions | Options for the canvas | Optional
Number | gridSize | The grid size to use | Required if you are showing the grid.
String | showGrid | Whether or not to show a grid on the canvas. | Optional
String | snapToGrid | Whether or not to try and snap objects to a grid.  | Optional

## canvasOptions 
Type | Name | Summary | Required
--- |--- | --- | ---
Boolean | selectable | Allow objects to be selected | optional
Boolean | skipTargetFind | disable selection of all objects | optional
Boolean | hasRotatingPoint | disable rotation for objects | optional
Boolean | renderOnAddRemove | Performance setting | optional
Boolean | skipOffscreen | Hide drawing elements off-screen | optional
Boolean | ZoomOnMouseScroll | Zoom on active coordinate with mouse wheel. | optional