# `save`, `open`, `exportImage` (`setCustomHandlers`)

You can hook to the save event (e.g. in an extension), to handle saving the svg file differently:

## Example
```javascript
svgEditor.setCustomHandlers({
 save (win, data) {
  // Save svg
 }
});
```

Other methods corresponding to UI events that may be supplied are `open` and `exportImage`.

# Parent/Opening window events

## `svgEditorReady`

The `svgEditorReady` event is triggered on a containing `document` (of `window.opener` or `window.parent`) when the editor is loaded.

## Example

```js
$(document).bind('svgEditorReady', function(){
  var svg='<!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd"><svg xmlns="http://www.w3.org/2000/svg" width="100" height="50"><ellipse cx="50" cy="25" rx="50" ry="25" style="fill:blue;"/></svg>';
  $('iframe.svgedit')[0].contentWindow.svgCanvas.setSvgString(svg);
});
```

If you are acting within the frame, you may use `svgEditor.ready` (see [Within-frame events](#Editor-within-frame-events-svgEditor) below).

# Editor (within-frame) events (`svgEditor`)

## `svgEditor.canvas`

- Canvas object. See [Canvas events](#Canvas-events)

## `svgEditor.canvas.bind(eventName, function () {})`

- Method for listening to canvas events. See [Canvas events](#Canvas-events)

## `svgEditor.ready(function () {})`

Method for listening to editor callbacks. Used internally as well.

No arguments passed to callback.

# Extension events

See [[Extension-Docs]]

# Canvas events

Canvas events are listened to with the following:

```js
canvas.bind(eventName, callback);
```

`callback` will be passed the window object and a single argument specific to the event. See the specific events below. The method will return any previous callback attached to the given event name.

(The method used internally within `svgcanvas.js` to trigger these bound events is `call()`.)

All events below are currently called from within `svgcanvas.js` except where noted. All events are also defined internally except where noted.

|Event|Where bound/defined (besides editor)|Where called (besides canvas)|Argument passed (besides `window`)
|-----|------------------------------------|-----------------------------|----------------------------------|
|`changed` | | (Also called from `draw.js`, `ext-arrows.js`, `ext-foreignObject.js`, `ext-markers.js`, `ext-polygon.js`, `ext-star.js`, and `path.js`) | Array of what was changed (elements, layers)
|`cleared` | Not defined internally. | | No argument
|`contextset` | | Only called from `draw.js` | `null` or set current group element
|`exported` | | | Object with `datauri` (string), `bloburl` (string), `svg` (as a string), `issues` (array), `issueCodes` (array), type (the imgType), mimeType, quality, exportWindowName
|`exportedPDF` | |  | Object with `svg` (string), issues (array of human-readable descriptions of corresponding `issueCodes`), `issueCodes` (array of any of "feGaussianBlur", "foreignObject", "[stroke-dasharray]", or "text"), `exportWindowName` (string) and `dataurlstring` (string) (or `outputType` value if passed in to `exportPDF`)
|`extension_added` | |  | Canonicalized extensions object (e.g., object returned by extension function passed to 2nd argument of `svgEditor.addExtension` or object passed into that argument); includes `callback`
|`pointsAdded` | Not defined internally. |  | Object with `closedSubpath` boolean and `grips` array of grips elements
|`saved` | |  | SVG canvas converted to string
|`selected` | | Also called from `path.js` | Array of selected elements
|`setnonce` | Only defined in `ext-arrows.js` | | String or number
|`transition` | |  | Array of selected elements
|`updateCanvas` | |  | Object with `center` boolean and `newCtr` object (with `x` and `y` numbers)
|`unsetnonce` | Only defined in `ext-arrows.js` |  | No argument
|`zoomed` | |  | Object with `x`, `y`, `width`, `height`, and `factor` (all numbers)
|`zoomDone` | |  | No argument


**TODO: Context menu handlers**
