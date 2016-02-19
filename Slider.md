


# SliderExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/Slider/Slider.aspx))

 The Slider extender allows upgrading an asp:TextBox to a graphical slider that allows a user to choose a numeric value from a finite range. 

 By declaring the extended TextBox as a trigger for an UpdatePanel, the Slider can fire the update whenever the handle is released. By setting RaiseChangeOnlyOnMouseUp to false, the update will be fired as soon as the Slider's value changes. The TooltipText property allows displaying some text when the mouse pointer hovers the slider's handle. A {0} placeholder in the text is replaced by the current value of the slider. 

## Properties

| Name | Description |
| --- | --- |
| BoundControlID |  ID of the TextBox or Label that dynamically displays the slider's value <br> |
| Decimals |  A number of decimal digits for the value <br> |
| EnableHandleAnimation |  Enable/disable the handle animation <br> |
| EnableKeyboard |  Determines if the slider responds to arrow keys when it has focus <br> |
| HandleCssClass |  A CSS class for the slider's handle <br> |
| HandleImageUrl |  The URL of an image to display as the slider's handle <br> |
| Length |  Width/height of a horizontal/vertical slider when the default layout is used <br> |
| Maximum |  Maximum value allowed <br> |
| Minimum |  Minimum value allowed <br> |
| Orientation |  Slider orientation <br> |
| RailCssClass |  A CSS class for the slider's rail <br> |
| RaiseChangeOnlyOnMouseUp |  If true, fires the change event on the extended TextBox only when the left mouse button is released <br> |
| Steps |  A number of discrete values inside the slider's range <br> |
| TooltipText |  Text to display in a tooltip when the handle is hovered <br>_**Remarks:**_ _The {0} placeholder in the text is replaced with the current value of the slider_ |


## Client properties

| Name | Description |
| --- | --- |
| [boundControlID](#boundcontrolid) |  ID of the TextBox or Label that dynamically displays the slider's value <br> |
| [clientState](#clientstate) |  A client state <br> |
| [decimals](#decimals) |  A number of decimal digits for the value <br> |
| [dragDataType](#dragdatatype) |  A slider drag data type <br> |
| [dragMode](#dragmode) |  Slider drag mode <br> |
| [dropTargetElement](#droptargetelement) |  A slider drop target element <br> |
| [enableHandleAnimation](#enablehandleanimation) |  Enable/disable the handle animation <br> |
| [enableKeyboard](#enablekeyboard) |  Determines if the slider will respond to arrow keys when it has focus <br> |
| [handleAnimationDuration](#handleanimationduration) |  Duration of the handle animation <br> |
| [handleCssClass](#handlecssclass) |  A CSS class for the slider's handle <br> |
| [handleImageUrl](#handleimageurl) |  The URL of an image to display as the slider's handle <br> |
| [length](#length) |  Width/height of a horizontal/vertical slider when the default layout is used <br> |
| [maximum](#maximum) |  Maximum value allowed <br> |
| [minimum](#minimum) |  Minimum value allowed <br> |
| [orientation](#orientation) |  Slider orientation <br> |
| [railCssClass](#railcssclass) |  A CSS class for the slider's rail <br> |
| [raiseChangeOnlyOnMouseUp](#raisechangeonlyonmouseup) |  If true, fires the change event on the extended TextBox only when the left mouse button is released mouse button is released <br> |
| [steps](#steps) |  A number of discrete values inside the slider's range <br> |
| [tooltipText](#tooltiptext) |  Text to display in a tooltip when the handle is hovered <br> |
| [value](#value) |  A slider current value <br> |


## Client methods

| Name | Description |
| --- | --- |
| [getDragData()](#getdragdata) |  Returns slider data <br> |
| [isSliderInitialized()](#issliderinitialized) |  Determines whether the slider is initialized <br> |


## Client events

| Name | Description |
| --- | --- |
| [slideEnd](#slideend) |  Fires when sliding ends <br> |
| [sliderInitialized](#sliderinitialized) |  Fires when the slider is initialized <br> |
| [slideStart](#slidestart) |  Fires when sliding starts <br> |
| [valueChanged](#valuechanged) |  Fires when the slider value changes <br> |


## Client properties

### dragDataType

 A slider drag data type 

_Getter name:_ get_dragDataType()

### dragMode

 Slider drag mode 

_Getter name:_ dragMode()

### dropTargetElement

 A slider drop target element 

_Getter name:_ get_dropTargetElement()

### value

 A slider current value 

_Getter name:_ get_value()<br>_Setter name:_ set_value(value)

### railCssClass

 A CSS class for the slider's rail 

_Getter name:_ get_railCssClass()<br>_Setter name:_ set_railCssClass(value)

### handleImageUrl

 The URL of an image to display as the slider's handle 

_Getter name:_ get_handleImageUrl()<br>_Setter name:_ set_handleImageUrl(value)

### handleCssClass

 A CSS class for the slider's handle 

_Getter name:_ get_handleCssClass()<br>_Setter name:_ set_handleCssClass(value)

### minimum

 Minimum value allowed 

_Getter name:_ get_minimum()<br>_Setter name:_ set_minimum(value)

### maximum

 Maximum value allowed 

_Getter name:_ get_maximum()<br>_Setter name:_ set_maximum(value)

### orientation

 Slider orientation 

_Getter name:_ get_orientation()<br>_Setter name:_ set_orientation(value)

### steps

 A number of discrete values inside the slider's range 

_Getter name:_ get_steps()<br>_Setter name:_ set_steps(value)

### decimals

 A number of decimal digits for the value 

_Getter name:_ get_decimals()<br>_Setter name:_ set_decimals(value)

### enableHandleAnimation

 Enable/disable the handle animation 

_Getter name:_ get_enableHandleAnimation()<br>_Setter name:_ set_enableHandleAnimation(value)

### handleAnimationDuration

 Duration of the handle animation 

_Getter name:_ get_handleAnimationDuration()<br>_Setter name:_ set_handleAnimationDuration(value)

### boundControlID

 ID of the TextBox or Label that dynamically displays the slider's value 

_Getter name:_ get_boundControlID()<br>_Setter name:_ set_boundControlID(value)

### length

 Width/height of a horizontal/vertical slider when the default layout is used 

_Getter name:_ get_length()<br>_Setter name:_ set_length(value)

### raiseChangeOnlyOnMouseUp

 If true, fires the change event on the extended TextBox only when the left mouse button is released mouse button is released 

_Getter name:_ get_raiseChangeOnlyOnMouseUp()<br>_Setter name:_ set_raiseChangeOnlyOnMouseUp(value)

### tooltipText

 Text to display in a tooltip when the handle is hovered 

_**Remarks:**_ _The {0} placeholder in the text is replaced with the current value of the slider_

_Getter name:_ get_tooltipText()<br>_Setter name:_ set_tooltipText(value)

### enableKeyboard

 Determines if the slider will respond to arrow keys when it has focus 

_Getter name:_ get_enableKeyboard()<br>_Setter name:_ set_enableKeyboard(value)

### clientState

 A client state 

_Getter name:_ get_clientState()<br>_Setter name:_ set_clientState(value)

## Client methods

### getDragData()

 Returns slider data 

### isSliderInitialized()

 Determines whether the slider is initialized 

## Client events

### sliderInitialized

 Fires when the slider is initialized 

_Add event handler method:_ add_sliderInitialized(handler)<br>_Remove event handler method:_ remove_sliderInitialized(handler)



### valueChanged

 Fires when the slider value changes 

_Add event handler method:_ add_valueChanged(handler)<br>_Remove event handler method:_ remove_valueChanged(handler)



### slideStart

 Fires when sliding starts 

_Add event handler method:_ add_slideStart(handler)<br>_Remove event handler method:_ remove_slideStart(handler)



### slideEnd

 Fires when sliding ends 

_Add event handler method:_ add_slideEnd(handler)<br>_Remove event handler method:_ remove_slideEnd(handler)

