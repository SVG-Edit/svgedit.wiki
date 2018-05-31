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

No arguments

# Canvas events

Canvas events are listened to with the following:

```js
canvas.bind(eventName, callback);
```

`callback` will be passed the window object and a single argument specific to the event. See the specific events below. The method will return any previous callback attached to the given event name.

(The method used internally within `svgcanvas.js` to trigger these bound events is `call()`.)

All events below are currently called from within `svgcanvas.js` except where noted. All events are also defined internally except where noted.

**TODO: Finish arguments**

|Event|Where bound/defined (besides editor)|Where called (besides canvas)|Argument passed (besides `window`)
|-----|------------------------------------|-----------------------------|----------------------------------|
|`changed` | | (Also called from `draw.js`, `ext-arrows.js`, `ext-foreignObject.js`, `ext-markers.js`, `ext-polygon.js`, `ext-star.js`, and `path.js`) |
|`cleared` | Not defined internally. | |
|`contextset` | | Only called from `draw.js` |
|`exported` | | |
|`exportedPDF` | |  |
|`extension_added` | |  |
|`pointsAdded` | Not defined internally. |  |
|`saved` | |  |
|`selected` | | Also called from `path.js` |
|`setnonce` | Only defined in `ext-arrows.js` | |
|`transition` | |  |
|`updateCanvas` | |  |
|`unsetnonce` | Only defined in `ext-arrows.js` |  |
|`zoomed` | |  |
|`zoomDone` | |  |
