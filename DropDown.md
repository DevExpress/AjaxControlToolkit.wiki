


# DropDownExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/DropDown/DropDown.aspx))

 DropDown is an ASP.NET AJAX extender that can be attached almost to any ASP.NET control to provide a SharePoint-style drop-down menu. 



## Properties

| Name | Description |
| --- | --- |
| DropArrowBackColor |  An arrow's background color. <br> |
| DropArrowImageUrl |  An arrow's image URL. <br> |
| DropArrowWidth |  Arrow width. <br> |
| DropDownControlID |  A ID of a control that will be displayed as a dropdown. <br> |
| HighlightBackColor |  Highlight background color. <br> |
| HighlightBorderColor |  Highlight border color. <br> |
| OnClientPopulated |  The populated event <br> |
| OnClientPopulating |  The populating event <br> |
| OnClientPopup |  The popup event <br> |
| OnHide |  OnHide animation will be played each time the dropdown is hidden. <br> |
| OnShow |  OnShow animation will be played each time the dropdown is displayed. The dropdown will be positioned correctly but hidden. Animation can be used to display the dropdown with other visual effects. <br> |


## Client properties

| Name | Description |
| --- | --- |
| [dropArrowBackgroundColor](#droparrowbackgroundcolor) |  The arrow's background color of the DropDown control. <br> |
| [dropArrowImageUrl](#droparrowimageurl) |  The arrow image URL of the DropDown control. <br> |
| [dropArrowWidth](#droparrowwidth) |  The arrow width of the DropDown control. <br> |
| [dropDownControl](#dropdowncontrol) |  A drop-down control. <br> |
| [highlightBackgroundColor](#highlightbackgroundcolor) |  The highlighted background color of the DropDown control. <br> |
| [highlightBorderColor](#highlightbordercolor) |  TThe highlighted border color of the DropDown control. <br> |
| [isOpen](#isopen) |  A Boolean value that specifies whether the DropDown control is open. <br> |
| [isOver](#isover) |  A Boolean value that specifies whether or not the cursor is over the DropDown control. <br> |
| [onHide](#onhide) |  A JSON definition of a generic OnHide animation. <br> |
| [onHideBehavior](#onhidebehavior) |  The Sys.Extended.UI.Animation.GenericAnimationBehavior object containing the generic OnHide animation behavior. <br> |
| [onShow](#onshow) |  A JSON definition of a generic OnShow animation. <br> |
| [onShowBehavior](#onshowbehavior) |  The Sys.Extended.UI.Animation.GenericAnimationBehavior object containing the generic OnShow animation behavior. <br> |


## Client methods

| Name | Description |
| --- | --- |
| [hide()](#hide) |  Hides a drop-down list. <br> |
| [onHide()](#onhide) |  Play OnHide animation. <br> |
| [onShow()](#onshow) |  Plays OnShow animation. <br> |
| [show()](#show) |  Shows a drop-down list. <br> |


## Client events

| Name | Description |
| --- | --- |
| [hidden](#hidden) |  Fires after the control is hidden. <br> |
| [hiding](#hiding) |  Fires when the control is being hidden. <br> |
| [hoverOut](#hoverout) |  Fires on hovering out of the control. <br> |
| [hoverOver](#hoverover) |  Fires on hovering over the control. <br> |
| [popup](#popup) |  Fires when the popup is shown. <br> |
| [showing](#showing) |  Fires when the control is being shown. <br> |
| [shown](#shown) |  Fires after the control is shown. <br> |


## Client properties

### onShow

 A JSON definition of a generic OnShow animation. 

_Getter name:_ get_onShow()<br>_Setter name:_ set_onShow(value)

### onShowBehavior

 The Sys.Extended.UI.Animation.GenericAnimationBehavior object containing the generic OnShow animation behavior. 

_Getter name:_ get_onShowBehaior()

### onHide

 A JSON definition of a generic OnHide animation. 

_Getter name:_ get_onHide()<br>_Setter name:_ set_onHide(value)

### onHideBehavior

 The Sys.Extended.UI.Animation.GenericAnimationBehavior object containing the generic OnHide animation behavior. 

_Getter name:_ get_onHideBehavior()

### dropDownControl

 A drop-down control. 

_Getter name:_ get_dropDownControl()<br>_Setter name:_ set_dropDownControl(value)

### highlightBorderColor

 TThe highlighted border color of the DropDown control. 

_Getter name:_ get_highlightBorderColor()<br>_Setter name:_ set_highlightBorderColor(value)

### highlightBackgroundColor

 The highlighted background color of the DropDown control. 

_Getter name:_ get_highlightBackgroundColor()<br>_Setter name:_ set_highlightBackgroundColor(value)

### dropArrowBackgroundColor

 The arrow's background color of the DropDown control. 

_Getter name:_ get_dropArrowBackgroundColor()<br>_Setter name:_ set_dropArrowBackgroundColor(value)

### dropArrowImageUrl

 The arrow image URL of the DropDown control. 

_Getter name:_ get_dropArrowImageUrl()<br>_Setter name:_ set_dropArrowImageUrl(value)

### dropArrowWidth

 The arrow width of the DropDown control. 

_Getter name:_ get_dropArrowWidth()<br>_Setter name:_ set_dropArrowWidth(value)

### isOver

 A Boolean value that specifies whether or not the cursor is over the DropDown control. 

_Getter name:_ get_isOver()

### isOpen

 A Boolean value that specifies whether the DropDown control is open. 

_Getter name:_ get_isOpen()

## Client methods

### show()

 Shows a drop-down list. 

### hide()

 Hides a drop-down list. 

### onShow()

 Plays OnShow animation. 

### onHide()

 Play OnHide animation. 

## Client events

### showing

 Fires when the control is being shown. 

_Add event handler method:_ add_showing(handler)<br>_Remove event handler method:_ remove_showing(handler)<br>_Raise event method:_ raise_showing()



### shown

 Fires after the control is shown. 

_Add event handler method:_ add_shown(handler)<br>_Remove event handler method:_ remove_shown(handler)<br>_Raise event method:_ raise_shown()



### popup

 Fires when the popup is shown. 

_Add event handler method:_ add_popup(handler)<br>_Remove event handler method:_ remove_popup(handler)<br>_Raise event method:_ raise_popup()



### hiding

 Fires when the control is being hidden. 

_Add event handler method:_ add_hiding(handler)<br>_Remove event handler method:_ remove_hiding(handler)<br>_Raise event method:_ raise_hiding()



### hidden

 Fires after the control is hidden. 

_Add event handler method:_ add_hidden(handler)<br>_Remove event handler method:_ remove_hidden(handler)<br>_Raise event method:_ raise_hidden()



### hoverOver

 Fires on hovering over the control. 

_Add event handler method:_ add_hoverOver(handler)<br>_Remove event handler method:_ remove_hoverOver(handler)<br>_Raise event method:_ raise_hoverOver()



### hoverOut

 Fires on hovering out of the control. 

_Add event handler method:_ add_hoverOut(handler)<br>_Remove event handler method:_ remove_hoverOut(handler)<br>_Raise event method:_ raise_hoverOut()

