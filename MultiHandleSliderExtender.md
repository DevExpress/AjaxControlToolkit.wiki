

# MultiHandleSliderExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/MultiHandleSlider/MultiHandleSlider.aspx))

 The MultiHandleSlider extender provides a feature-rich extension to a regular asp:Textbox control. It allows you to choose a single value or multiple values in a range through a graphical slider interface. It supports one handle, dual handles, or any number of handles bound to values of the asp:TextBox or asp:Label controls. It also provides options for read-only access, custom graphic styling, hover and drag handle styles, as well as the mouse and keyboard support for accessibility. 



## Properties

| Name | Description |
| --- | --- |
| BoundControlID |  ID of a control to use for a single handle <br>_**Remarks:**_ _Only used as a backward-compatibility feature for users that wish to upgrade their existing controls. The server control should be a TextBox or Label control_ |
| ClientMultiHandleSliderTargets |  The list of controls used to bind slider handle values. These should be Label or TextBox controls <br> |
| CssClass |  A master style to apply to slider graphical elements <br> |
| Decimals |  The number of decimal digits in a single slider's value <br>_**Remarks:**_ _0 means an integer value. Only used as a backward-compatibility feature for users wishing to upgrade their existing controls_ |
| EnableHandleAnimation |  Determines if the slider handles display of an animation effect when the position is changed <br> |
| EnableInnerRangeDrag |  Determines if the inner rail range can be dragged as a whole, moving both handles defining it <br> |
| EnableKeyboard |  Determines if the slider will respond to arrow keys when it has focus <br> |
| EnableMouseWheel |  Determines if the slider will respond to the mouse wheel when it has focus <br> |
| EnableRailClick |  Determines if clicking the rail will detect and move the closest handle <br> |
| HandleAnimationDuration |  Determines the total duration of an animation effect in seconds <br> |
| HandleCssClass |  A CSS class of a single handle <br>_**Remarks:**_ _Only used as a backward-compatibility feature for users wishing to upgrade their existing controls_ |
| HandleImageUrl |  URL for an image to display in the slider's handle <br>_**Remarks:**_ _Only used as a backward-compatibility feature for users wishing to upgrade their existing controls_ |
| Increment |  Determines the number of slider points to increment or decrement using the keyboard or mouse wheel. It is ignored if the steps property is used <br> |
| InnerRailStyle |  Determines how the inner rail style is handled <br> |
| IsReadOnly |  Determines if the slider and its values can be manipulated <br> |
| IsServerControl |  Determines if a control is server-side <br> |
| Length |  The slider rail length in pixels <br> |
| Maximum |  The highest value on the slider <br> |
| Minimum |  The lowest value on the slider <br> |
| MultiHandleSliderTargets |  The list of controls used to bind slider handle values. These should be Label or TextBox controls <br> |
| OnClientDrag |  An event raised when a user drags the slider <br> |
| OnClientDragEnd |  An event raised when a user drops the slider <br> |
| OnClientDragStart |  An event raised when a user initiates the drag operation on the slider <br> |
| OnClientLoad |  An event raised when the slider is completely loaded on the page <br> |
| OnClientValueChanged |  An event raised when the slider changes its state <br> |
| Orientation |  Determines if the slider's orientation is horizontal or vertical <br> |
| RailCssClass |  A CSS class for the slider's rail element <br>_**Remarks:**_ _Only used as a backward-compatibility feature for users wishing to upgrade their existing controls_ |
| RaiseChangeOnlyOnMouseUp |  Determines if changes events to the slider's values are raised during dragging. Otherwise, they are raised when dragging is completed <br> |
| ShowHandleDragStyle |  Determines if the slider handles will show a style effect when they are being dragged <br> |
| ShowHandleHoverStyle |  Determines if the slider handles will show a style effect when they are hovered over <br> |
| ShowInnerRail |  Determines if the slider will show an inner selected range rail. Otherwise, it will be displayed as a uniform rail <br> |
| Steps |  Determines the number of discrete locations on the slider. Otherwise, the slider is continous <br> |
| TooltipText |  Determines text to display as a tooltip; {0} denotes the current handle's value in the format string <br> |


## Client properties

| Name | Description |
| --- | --- |
| [boundControlID](#boundcontrolid) |  ID of a control to use for a single handle <br> |
| [cssClass](#cssclass) |  A master style to apply to slider graphical elements <br> |
| [decimals](#decimals) |  The number of decimal digits in a single slider's value <br> |
| [enableHandleAnimation](#enablehandleanimation) |  Determines if the slider handles display an animation effect when the position is changed <br> |
| [enableInnerRangeDrag](#enableinnerrangedrag) |  Determines if the inner rail range can be dragged as a whole moving both handles defining it <br> |
| [enableKeyboard](#enablekeyboard) |  Determines if the slider will respond to arrow keys when it has focus <br> |
| [enableMouseWheel](#enablemousewheel) |  Determines if the slider will respond to the mouse wheel when it has focus <br> |
| [enableRailClick](#enablerailclick) |  Determines if clicking the rail will detect and move the closest handle <br> |
| [handleAnimationDuration](#handleanimationduration) |  Determines the total duration of the animation effect in seconds <br> |
| [handleCssClass](#handlecssclass) |  A CSS class of a single handle <br> |
| [handleImageUrl](#handleimageurl) |  URL for an image to display in the slider's handle <br> |
| [increment](#increment) |  Determines the number of slider points to increment or decrement using the keyboard or mouse wheel. It is ignored if the steps property is used <br> |
| [innerRailStyle](#innerrailstyle) |  Determines how the inner rail style is handled <br> |
| [isReadOnly](#isreadonly) |  Determines if the slider and its values can be manipulated <br> |
| [length](#length) |  The slider rail length in pixels <br> |
| [maximum](#maximum) |  The highest value on the slider <br> |
| [minimum](#minimum) |  The lowest value on the slider <br> |
| [multiHandleSliderTargets](#multihandleslidertargets) |  The list of controls used to bind slider handle values. These should be Label or TextBox controls <br> |
| [orientation](#orientation) |  Determines if the slider's orientation is horizontal or vertical <br> |
| [railCssClass](#railcssclass) |  A CSS class for the slider's rail element <br> |
| [raiseChangeOnlyOnMouseUp](#raisechangeonlyonmouseup) |  Determines if changes events to the slider's values are raised during dragging. Otherwise, they are raised when dragging is completed <br> |
| [showHandleDragStyle](#showhandledragstyle) |  Determines if the slider handles will show a style effect when they are being dragged <br> |
| [showHandleHoverStyle](#showhandlehoverstyle) |  Determines if the slider handles will show a style effect when they are hovered over <br> |
| [showInnerRail](#showinnerrail) |  Determines if the slider will show an inner selected range rail. Otherwise, it will be displayed as a uniform rail <br> |
| [sliderInitialized](#sliderinitialized) |  Determines whether or not this slider is initialized <br> |
| [steps](#steps) |  Determines the number of discrete locations on the slider. Otherwise, the slider is continous <br> |
| [tooltipText](#tooltiptext) |  Determines the text to display as a tooltip; {0} denotes the current handle's value in the format string <br> |
| [value](#value) |  A value of a single bound control for backward compatibility of the existing slider and tests. Can be used only in this context <br> |
| [values](#values) |  A list of all handle values as a comma-delimited string <br> |


## Client methods

| Name | Description |
| --- | --- |
| [getValue(index)](#getvalueindex) |  Returns a value of a specific slider handle programmatically by index <br> |
| [onDrag()](#ondrag) |  Raises the OnDrag event <br> |
| [onDragEnd()](#ondragend) |  Raises the OnDragEnd event <br> |
| [onDragStart()](#ondragstart) |  Raises the OnDragStart event <br> |
| [setValue(index, value)](#setvalueindex-value) |  Sets a value of a specific slider handle programmatically by index <br> |


## Client events

| Name | Description |
| --- | --- |
| [drag](#drag) |  The event is raised when the user drags the slider <br> |
| [dragEnd](#dragend) |  The event is raised when the user drops the slider <br> |
| [dragStart](#dragstart) |  The event is raised when a user initiates the drag operation on the slider <br> |
| [load](#load) |  The event is raised when the slider is completely loaded on the page <br> |
| [valueChanged](#valuechanged) |  The event is raised when the slider changes its state <br> |


## Client properties

### sliderInitialized

 Determines whether or not this slider is initialized 

_**Remarks:**_ _For backward compatibility with the original slider_

_Getter name:_ get_sliderInitialized()

### values

 A list of all handle values as a comma-delimited string 

_**Remarks:**_ _This is required for automated toolkit test behavior. Returns a comma-delimited string of handle values_

_Getter name:_ get_values()

### value

 A value of a single bound control for backward compatibility of the existing slider and tests. Can be used only in this context 

_Getter name:_ get_value()<br>_Setter name:_ set_value(value)

### minimum

 The lowest value on the slider 

_Getter name:_ get_minimum()<br>_Setter name:_ set_minimum(value)

### maximum

 The highest value on the slider 

_Getter name:_ get_maximum()<br>_Setter name:_ set_maximum(value)

### length

 The slider rail length in pixels 

_Getter name:_ get_length()<br>_Setter name:_ set_length(value)

### steps

 Determines the number of discrete locations on the slider. Otherwise, the slider is continous 

_Getter name:_ get_steps()<br>_Setter name:_ set_steps(value)

### orientation

 Determines if the slider's orientation is horizontal or vertical 

_Getter name:_ get_orientation()<br>_Setter name:_ set_orientation(value)

### enableHandleAnimation

 Determines if the slider handles display an animation effect when the position is changed 

_Getter name:_ get_enableHandleAnimation()<br>_Setter name:_ set_enableHandleAnimation(value)

### handleAnimationDuration

 Determines the total duration of the animation effect in seconds 

_Getter name:_ get_handleAnimationDuration()<br>_Setter name:_ set_handleAnimationDuration(value)

### raiseChangeOnlyOnMouseUp

 Determines if changes events to the slider's values are raised during dragging. Otherwise, they are raised when dragging is completed 

_Getter name:_ get_raiseChangeOnlyOnMouseUp()<br>_Setter name:_ set_raiseChangeOnlyOnMouseUp(value)

### showInnerRail

 Determines if the slider will show an inner selected range rail. Otherwise, it will be displayed as a uniform rail 

_Getter name:_ get_showInnerRail()<br>_Setter name:_ set_showInnerRail(value)

### showHandleHoverStyle

 Determines if the slider handles will show a style effect when they are hovered over 

_Getter name:_ get_showHandleHoverStyle()<br>_Setter name:_ set_showHandleHoverStyle(value)

### showHandleDragStyle

 Determines if the slider handles will show a style effect when they are being dragged 

_Getter name:_ get_showHandleDragStyle()<br>_Setter name:_ set_showHandleDragStyle(value)

### innerRailStyle

 Determines how the inner rail style is handled 

_Getter name:_ get_innerRailStyle()<br>_Setter name:_ set_innerRailStyle(value)

### enableInnerRangeDrag

 Determines if the inner rail range can be dragged as a whole moving both handles defining it 

_Getter name:_ get_enableInnerRangeDrag()<br>_Setter name:_ set_enableInnerRangeDrag(value)

### enableRailClick

 Determines if clicking the rail will detect and move the closest handle 

_Getter name:_ get_enableRailClick()<br>_Setter name:_ set_enableRailClick(value)

### isReadOnly

 Determines if the slider and its values can be manipulated 

_Getter name:_ get_isReadOnly()<br>_Setter name:_ set_isReadOnly(value)

### enableKeyboard

 Determines if the slider will respond to arrow keys when it has focus 

_Getter name:_ get_enableKeyboard()<br>_Setter name:_ set_enableKeyboard(value)

### enableMouseWheel

 Determines if the slider will respond to the mouse wheel when it has focus 

_Getter name:_ get_enableMouseWheel()<br>_Setter name:_ set_enableMouseWheel(value)

### increment

 Determines the number of slider points to increment or decrement using the keyboard or mouse wheel. It is ignored if the steps property is used 

_Getter name:_ get_increment()<br>_Setter name:_ set_increment(value)

### tooltipText

 Determines the text to display as a tooltip; {0} denotes the current handle's value in the format string 

_Getter name:_ get_tooltipText()<br>_Setter name:_ set_tooltipText(value)

### multiHandleSliderTargets

 The list of controls used to bind slider handle values. These should be Label or TextBox controls 

_Getter name:_ get_multiHandleSliderTargets()<br>_Setter name:_ set_multiHandleSliderTargets(value)

### cssClass

 A master style to apply to slider graphical elements 

_Getter name:_ get_cssClass()<br>_Setter name:_ set_cssClass(value)

### boundControlID

 ID of a control to use for a single handle 

_Getter name:_ get_boundControlID()<br>_Setter name:_ set_boundControlID(value)

### handleCssClass

 A CSS class of a single handle 

_Getter name:_ get_handleCssClass()<br>_Setter name:_ set_handleCssClass(value)

### handleImageUrl

 URL for an image to display in the slider's handle 

_Getter name:_ get_handleImageUrl()<br>_Setter name:_ set_handleImageUrl(value)

### railCssClass

 A CSS class for the slider's rail element 

_Getter name:_ get_railCssClass()<br>_Setter name:_ set_railCssClass(value)

### decimals

 The number of decimal digits in a single slider's value 

_Getter name:_ get_decimals()<br>_Setter name:_ set_decimals(value)

## Client methods

### getValue(index)

 Returns a value of a specific slider handle programmatically by index 

_Params:_

* **index**
    * _Type:_ Number
    * _Description:_ Handle index


### setValue(index, value)

 Sets a value of a specific slider handle programmatically by index 

_Params:_

* **index**
    * _Type:_ Number
    * _Description:_ Handle index


* **value**
    * _Type:_ Number
    * _Description:_ Value


### onDragStart()

 Raises the OnDragStart event 

### onDrag()

 Raises the OnDrag event 

### onDragEnd()

 Raises the OnDragEnd event 

## Client events

### load

 The event is raised when the slider is completely loaded on the page 

_Add event handler method:_ add_load(handler)<br>_Remove event handler method:_ remove_load(handler)



### dragStart

 The event is raised when a user initiates the drag operation on the slider 

_Add event handler method:_ add_dragStart(handler)<br>_Remove event handler method:_ remove_dragStart(handler)



### drag

 The event is raised when the user drags the slider 

_Add event handler method:_ add_drag(handler)<br>_Remove event handler method:_ remove_drag(handler)



### dragEnd

 The event is raised when the user drops the slider 

_Add event handler method:_ add_dragEnd(handler)<br>_Remove event handler method:_ remove_dragEnd(handler)



### valueChanged

 The event is raised when the slider changes its state 

_Add event handler method:_ add_valueChanged(handler)<br>_Remove event handler method:_ remove_valueChanged(handler)

