


# AlwaysVisibleControlExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/AlwaysVisibleControl/AlwaysVisibleControl.aspx))

 An extender used to add constant visibility to an ASP.NET control. The control that is extended then always moves to a fixed position in the page regardless of how the body is resized or scrolled. 



## Properties

| Name | Description |
| --- | --- |
| HorizontalOffset |  A distance to the horizontal edge of the browser in pixels from the same side of the target control. The default is 0. <br> |
| HorizontalSide |  A horizontal side of the browser to anchor the control against. The default is the Left. <br> |
| ScrollEffectDuration |  Length of the scrolling effectn seconds when the target control is repositioned. The default is \1\. <br> |
| UseAnimation |  Whether or not to animate the element's transposition. The default is false. <br> |
| VerticalOffset |  A distance to the vertical edge of the browser in pixels from the same side of the target control. The default is 0. <br> |
| VerticalSide |  A vertical side of the browser to anchor the control against. The default is the Top. <br> |


## Methods

| Name | Description |
| --- | --- |
| [EnsureValid()](#ensurevalid) |  Validates offsets. <br> |


## Client properties

| Name | Description |
| --- | --- |
| [horizontalOffset](#horizontaloffset) |  A distance to the horizontal edge of the browser in pixels from the same side of the target control. The default is 0 pixels. <br> |
| [horizontalSide](#horizontalside) |  A horizontal side of the browser to anchor the control against. The default is the Left side. <br> |
| [scrollEffectDuration](#scrolleffectduration) |  Length of the scrolling effectn seconds when the target control is repositioned. The default is 1 <br> |
| [useAnimation](#useanimation) |  Whether or not to animate the element's transposition. (note: this value should always be true in IE6). <br> |
| [verticalOffset](#verticaloffset) |  A distance to the vertical edge of the browser in pixels from the same side of the target control. The default is 0 pixels. <br> |
| [verticalSide](#verticalside) |  A vertical side of the browser to anchor the control against. The default is the Top side. <br> |


## Client events

| Name | Description |
| --- | --- |
| [repositioned](#repositioned) |  Fires after control reposition <br> |
| [repositioning](#repositioning) |  Fires before control reposition <br> |


## Client properties

### horizontalOffset

 A distance to the horizontal edge of the browser in pixels from the same side of the target control. The default is 0 pixels. 

_Getter name:_ get_horizontalOffset()<br>_Setter name:_ set_horizontalOffset(value)

### horizontalSide

 A horizontal side of the browser to anchor the control against. The default is the Left side. 

_Getter name:_ get_horizontalSide()<br>_Setter name:_ set_horizontalSide(value)

### verticalOffset

 A distance to the vertical edge of the browser in pixels from the same side of the target control. The default is 0 pixels. 

_Getter name:_ get_verticalOffset()<br>_Setter name:_ set_verticalOffset(value)

### verticalSide

 A vertical side of the browser to anchor the control against. The default is the Top side. 

_Getter name:_ get_verticalSide()<br>_Setter name:_ set_verticalSide(value)

### scrollEffectDuration

 Length of the scrolling effectn seconds when the target control is repositioned. The default is 1 

_Getter name:_ get_scrollEffectDuration()<br>_Setter name:_ set_scrollEffectDuration(value)

### useAnimation

 Whether or not to animate the element's transposition. (note: this value should always be true in IE6). 

_Getter name:_ get_useAnimation()<br>_Setter name:_ set_useAnimation(value)

## Methods

### EnsureValid()

 Validates offsets. 

## Client events

### repositioning

 Fires before control reposition 

_Add event handler method:_ add_repositioning(handler)<br>_Remove event handler method:_ remove_repositioning(handler)<br>_Raise event method:_ raise_repositioning()



### repositioned

 Fires after control reposition 

_Add event handler method:_ add_repositioned(handler)<br>_Remove event handler method:_ remove_repositioned(handler)<br>_Raise event method:_ raise_repositioned()

