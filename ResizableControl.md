


# ResizableControlExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/ResizableControl/ResizableControl.aspx))

 ResizableControl is an extender that is attached to any element on a web page and allows a user to resize that control with a handle attached to the lower-right corner of the control. 



## Properties

| Name | Description |
| --- | --- |
| HandleCssClass |  The name of the CSS class to apply to the resize handle <br> |
| HandleOffsetX |  X-Offset to apply to the location of the resize handle <br> |
| HandleOffsetY |  Y-Offset to apply to the location of the resize handle <br> |
| MaximumHeight |  Maximum height of the resizable element <br> |
| MaximumWidth |  Maximum width of the resizable element <br> |
| MinimumHeight |  Minimum height of the resizable element <br> |
| MinimumWidth |  Minimum width of the resizable element <br> |
| OnClientResize |  Fires when the element has been resized <br> |
| OnClientResizeBegin |  Fires when resizing the element starts <br> |
| OnClientResizing |  Fires on resizing the elemen <br> |
| ResizableCssClass |  The name of the CSS class to apply to the element when resizing <br> |
| Size |  Size of the target <br> |


## Client properties

| Name | Description |
| --- | --- |
| [handleCssClass](#handlecssclass) |  The name of the CSS class to apply to the resize handle <br> |
| [handleOffsetX](#handleoffsetx) |  X-Offset to apply to the location of the resize handle <br> |
| [handleOffsetY](#handleoffsety) |  Y-Offset to apply to the location of the resize handle <br> |
| [maximumHeight](#maximumheight) |  Maximum height of the resizable element <br> |
| [maximumWidth](#maximumwidth) |  Maximum width of the resizable element <br> |
| [minimumHeight](#minimumheight) |  Minimum height of the resizable element <br> |
| [minimumWidth](#minimumwidth) |  Minimum width of the resizable element <br> |
| [resize](#resize) |  The Resize event handler <br> |
| [resizeBegin](#resizebegin) |  The ResizeBegin event handler <br> |
| [resizing](#resizing) |  The Resizing event handler <br> |
| [size](#size) |  Size of the target (of the form {width, height}) <br> |


## Client events

| Name | Description |
| --- | --- |
| [resize](#resize) |  Fires when the element has been resized <br> |
| [resizeBegin](#resizebegin) |  Fires when the element starts being resized <br> |
| [resizing](#resizing) |  Fires as the element is being resized <br> |


## Client properties

### handleCssClass

 The name of the CSS class to apply to the resize handle 

_Getter name:_ get_handleCssClass()<br>_Setter name:_ set_handleCssClass(value)

### handleOffsetX

 X-Offset to apply to the location of the resize handle 

_Getter name:_ get_handleOffsetX()<br>_Setter name:_ set_handleOffsetX(value)

### handleOffsetY

 Y-Offset to apply to the location of the resize handle 

_Getter name:_ get_handleOffsetY()<br>_Setter name:_ set_handleOffsetY(value)

### minimumWidth

 Minimum width of the resizable element 

_Getter name:_ get_minimumWidth()<br>_Setter name:_ set_minimumWidth(value)

### minimumHeight

 Minimum height of the resizable element 

_Getter name:_ get_minimumHeight()<br>_Setter name:_ set_minimumHeight(value)

### maximumWidth

 Maximum width of the resizable element 

_Getter name:_ get_maximumWidth()<br>_Setter name:_ set_maximumWidth(value)

### maximumHeight

 Maximum height of the resizable element 

_Getter name:_ get_maximumHeight()<br>_Setter name:_ set_maximumHeight(value)

### resizing

 The Resizing event handler 

_Getter name:_ get_resizing()<br>_Setter name:_ set_resizing(value)

### resize

 The Resize event handler 

_Getter name:_ get_resize()<br>_Setter name:_ set_resize(value)

### resizeBegin

 The ResizeBegin event handler 

_Getter name:_ get_resizeBegin()<br>_Setter name:_ set_resizeBegin(value)

### size

 Size of the target (of the form {width, height}) 

_Getter name:_ get_size()<br>_Setter name:_ set_size(value)

## Client events

### resizing

 Fires as the element is being resized 

_Add event handler method:_ add_resizing(handler)<br>_Remove event handler method:_ remove_resizing(handler)<br>_Raise event method:_ raise_resizing()



### resize

 Fires when the element has been resized 

_Add event handler method:_ add_resize(handler)<br>_Remove event handler method:_ remove_resize(handler)<br>_Raise event method:_ raise_resize()



### resizeBegin

 Fires when the element starts being resized 

_Add event handler method:_ add_resizeBegin(handler)<br>_Remove event handler method:_ remove_resizeBegin(handler)<br>_Raise event method:_ raise_resizeBegin()

