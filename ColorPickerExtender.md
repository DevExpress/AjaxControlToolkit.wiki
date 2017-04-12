[Demo Page](http://ajaxcontroltoolkit.devexpress.com/ColorPicker/ColorPicker.aspx)

 The ColorPicker extender allows you to display a popup color picker when focus is moved to an input element. You can attach the ColorPicker extender to any ASP.NET TextBox control. 



## Properties

| Name | Description |
| --- | --- |
| EnabledOnClient |  Specifies whether or not ColorPicker behavior is available for the current element. <br> |
| OnClientColorSelectionChanged |  A JavaScript function that will be called when the colorSelectionChanged event is raised. <br> |
| OnClientHidden |  A JavaScript function that will be called when the hidden event is raised. <br> |
| OnClientHiding |  A JavaScript function that will be called when the hiding event is raised. <br> |
| OnClientShowing |  A JavaScript function that will be called when the showing event is raised. <br> |
| OnClientShown |  A JavaScript function that will be called when the shown event is raised. <br> |
| PaletteStyle |  Indicates which color palette the color picker uses. The default is Default. <br> |
| PopupButtonID |  The ID of a control to use to display the color-picker popup. <br>_**Remarks:**_ _If this value is not set, the color picker will pop up when the TextBox control represented by TargetControlID receives focus._ |
| PopupPosition |  Indicates where the color picker popup should appear relative to the TextBox control that is being extended. <br>_**Remarks:**_ _Values can be BottomLeft, BottomRight, TopLeft, TopRight, Left, or Right. The default is BottomLeft._ |
| SampleControlID |  The ID of a control to use to display the selected color. <br>_**Remarks:**_ _If this value is set and the color picker popup is open, the background color of the specified control displays a color over which that the mouse pointer is hovering. If this value is not set, the selected color is not displayed._ |
| SelectedColor |  A color value that the ColorPicker extender is initialized with. <br> |


## Client properties

| Name | Description |
| --- | --- |
| [button](#button) |  The Sys.UI.DomElement object that represents a button to use to show the color picker. <br> |
| [enabled](#enabled) |  A Boolean value that specifies whether or not ColorPicker behavior is available for the current element. <br> |
| [paletteStyle](#palettestyle) |  The Sys.Extended.UI.PaletteStyle object that represents which color palette is used. The default is Default. <br> |
| [popupPosition](#popupposition) |  The Sys.Extended.UI.PositionMode object that represents where the popup should be positioned relative to the target control. The default is BottomLeft. <br> |
| [sample](#sample) |  The Sys.UI.DomElement object that represents an element to use to preview the color that is currently selected or over which a user is holding the mouse pointer. <br> |
| [selectedColor](#selectedcolor) |  A string that contains a color value that is represented by the text box. <br> |


## Client methods

| Name | Description |
| --- | --- |
| [hide()](#hide) |  Hides the color picker. <br> |
| [show()](#show) |  Shows the color picker. <br> |


## Client events

| Name | Description |
| --- | --- |
| [colorSelectionChanged](#colorselectionchanged) |  Fires when color selection is changed. <br> |
| [hidden](#hidden) |  Fires after the control is hidden. <br> |
| [hiding](#hiding) |  Fires when the control is being hidden. <br> |
| [showing](#showing) |  Fires when the control is being shown. <br> |
| [shown](#shown) |  Fires after the control is shown. <br> |


## Client properties

### button

 The Sys.UI.DomElement object that represents a button to use to show the color picker. 

_**Remarks:**_ _This property is optional._

_Getter name:_ get_button()<br>_Setter name:_ set_button(value)

### enabled

 A Boolean value that specifies whether or not ColorPicker behavior is available for the current element. 

_Getter name:_ get_enabled()<br>_Setter name:_ set_enabled(value)

### paletteStyle

 The Sys.Extended.UI.PaletteStyle object that represents which color palette is used. The default is Default. 

_Getter name:_ get_paletteStyle()<br>_Setter name:_ set_paletteStyle(value)

### popupPosition

 The Sys.Extended.UI.PositionMode object that represents where the popup should be positioned relative to the target control. The default is BottomLeft. 

_Getter name:_ get_popupPosition()<br>_Setter name:_ set_popupPosition(value)

### sample

 The Sys.UI.DomElement object that represents an element to use to preview the color that is currently selected or over which a user is holding the mouse pointer. 

_**Remarks:**_ _This property is optional._

_Getter name:_ get_sample()<br>_Setter name:_ set_sample(value)

### selectedColor

 A string that contains a color value that is represented by the text box. 

_Getter name:_ get_selectedColor()<br>_Setter name:_ set_selectedColor(value)

## Client methods

### hide()

 Hides the color picker. 

### show()

 Shows the color picker. 

## Client events

### colorSelectionChanged

 Fires when color selection is changed. 

_Add event handler method:_ add_colorSelectionChanged(handler)<br>_Remove event handler method:_ remove_colorSelectionChanged(handler)<br>_Raise event method:_ raise_colorSelectionChanged()



### hidden

 Fires after the control is hidden. 

_Add event handler method:_ add_hidden(handler)<br>_Remove event handler method:_ remove_hidden(handler)<br>_Raise event method:_ raise_hidden()



### hiding

 Fires when the control is being hidden. 

_Add event handler method:_ add_hiding(handler)<br>_Remove event handler method:_ remove_hiding(handler)<br>_Raise event method:_ raise_hiding()



### showing

 Fires when the control is being shown. 

_Add event handler method:_ add_showing(handler)<br>_Remove event handler method:_ remove_showing(handler)<br>_Raise event method:_ raise_showing()



### shown

 Fires after the control is shown. 

_Add event handler method:_ add_shown(handler)<br>_Remove event handler method:_ remove_shown(handler)<br>_Raise event method:_ raise_shown()


