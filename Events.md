# save

You can hook to the save event (e.g. in an extension), to handle saving the svg file differently:

## Example
```javascript
svgEditor.setCustomHandlers({
 save: function(win, data) {
  // Save svg
 }
});
```

# svgEditorReady

The svgEditorReady event is triggered when the editor is loaded.

Note that this event isn't triggered when svg-edit is loaded in an iframe (cf. [bug #93](https://github.com/SVG-Edit/svgedit/issues/93)).

## Example
```javascript
$(document).bind('svgEditorReady', function(){
  var svg='<!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd"><svg xmlns="http://www.w3.org/2000/svg" width="100" height="50"><ellipse cx="50" cy="25" rx="50" ry="25" style="fill:blue;"/></svg>';
  $('iframe.svgedit')[0].contentWindow.svgCanvas.setSvgString(svg);
});
```