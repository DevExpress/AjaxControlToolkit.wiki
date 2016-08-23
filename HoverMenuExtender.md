

# HoverMenuExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/HoverMenu/HoverMenu.aspx))

 HoverMenu is an ASP.NET AJAX Control Toolkit extender that can be attached to any ASP.NET WebControl and associates that control with a popup panel to display additional content. 



## Properties

| Name | Description |
| --- | --- |
| HoverCssClass |  A CSS class to apply to the target when the hover menu popup is visible <br> |
| HoverDelay |  Time in milliseconds before the popup is displayed after hovering over the target control. <br>_**Remarks:**_ _Default is 0._ |
| OffsetX |  The number of pixels to offset the popup from its default position as specified by PopupPosition. Default is 0 <br> |
| OffsetY |  The number of pixels to offset the popup from its default position as specified by PopupPosition. Default is 0 <br> |
| OnHide |  OnHide animation will be played each time the hover menu is hidden. <br> |
| OnShow |  OnShow animation will be played each time the hover menu is displayed. <br>_**Remarks:**_ _The hover menu will be positioned correctly but hidden. Animation can be used to display the hover menu with other visual effects._ |
| PopDelay |  Time in milliseconds for the popup to remain visible after the mouse moves away from the target control. <br>_**Remarks:**_ _Default is 0._ |
| PopupControlID |  A control's ID to display when the mouse is over the target control. <br> |
| PopupPosition |  The popup element position when it is shown. <br>_**Remarks:**_ _This can be any value from the HoverMenuPopupPosition enumeration, and the position can be modified by setting the OffsetX and/or OffsetY properties. Can be Left, Right, Top, Bottom, Center. Center is default._ |


## Client properties

| Name | Description |
| --- | --- |
| [hoverCssClass](#hovercssclass) |  A CSS class used on hovering. <br> |
| [hoverDelay](#hoverdelay) |  A number representing a time delay after the mouse enters the target and before the popup is shown (in milliseconds). <br> |
| [offsetX](#offsetx) |  The number of pixels to offset the popup from its default horizontal position. <br> |
| [offsetY](#offsety) |  The number of pixels to offset the popup from its default vertical position. <br> |
| [onHide](#onhide) |  A JSON definition of a genericOnHide animation. <br> |
| [onHideBehavior](#onhidebehavior) |  The Sys.Extended.UI.Animation.GenericAnimationBehavior object containing the generic OnHide animation behavior. <br> |
| [onShow](#onshow) |  A JSON definition of a generic OnShow animation. <br> |
| [onShowBehavior](#onshowbehavior) |  The Sys.Extended.UI.Animation.GenericAnimationBehavior object containing the generic OnShow animation behavior. <br> |
| [popDelay](#popdelay) |  A number representing a time delay from the moment the mouse enters the target to the time when the popup is shown (displayed in milliseconds). <br> |
| [popupElement](#popupelement) |  Sys.UI.DomElement that acts as a popup and is displayed on hovering. <br> |
| [popupPosition](#popupposition) |  The Sys.Extended.UI.HoverMenuPopupPosition object that contains the location where the popup should be positioned relative to the target control. <br> |


## Client methods

| Name | Description |
| --- | --- |
| [onHide()](#onhide) |  Plays OnHide animation. <br> |
| [onShow()](#onshow) |  Plays OnHide animation. <br> |


## Client events

| Name | Description |
| --- | --- |
| [hidden](#hidden) |  Fires after the hover menu is hidden. <br> |
| [hiding](#hiding) |  Fires when the hover menu is being hidden. <br> |
| [showing](#showing) |  Fires when the hover menu is being shown. <br> |
| [shown](#shown) |  Fires after the hover menu is shown. <br> |


## Client properties

### onShow

 A JSON definition of a generic OnShow animation. 

_Getter name:_ get_onShow()<br>_Setter name:_ set_onShow(value)

### onShowBehavior

 The Sys.Extended.UI.Animation.GenericAnimationBehavior object containing the generic OnShow animation behavior. 

_Getter name:_ get_onShowBehavior()

### onHide

 A JSON definition of a genericOnHide animation. 

_Getter name:_ get_onHide()<br>_Setter name:_ set_onHide(value)

### onHideBehavior

 The Sys.Extended.UI.Animation.GenericAnimationBehavior object containing the generic OnHide animation behavior. 

_Getter name:_ get_onHideBehavior()

### popupElement

 Sys.UI.DomElement that acts as a popup and is displayed on hovering. 

_Getter name:_ get_popupElement()<br>_Setter name:_ set_popupElement(value)

### hoverCssClass

 A CSS class used on hovering. 

_Getter name:_ get_hoverCssClass()<br>_Setter name:_ set_hoverCssClass(value)

### offsetX

 The number of pixels to offset the popup from its default horizontal position. 

_Getter name:_ get_offsetX()<br>_Setter name:_ set_offsetX(value)

### offsetY

 The number of pixels to offset the popup from its default vertical position. 

_Getter name:_ get_offsetY()<br>_Setter name:_ set_offsetY(value)

### popupPosition

 The Sys.Extended.UI.HoverMenuPopupPosition object that contains the location where the popup should be positioned relative to the target control. 

_**Remarks:**_ _Can be Left, Right, Top, Bottom, Center. Center is default_

_Getter name:_ get_popupPosition()<br>_Setter name:_ set_popupPosition(value)

### popDelay

 A number representing a time delay from the moment the mouse enters the target to the time when the popup is shown (displayed in milliseconds). 

_**Remarks:**_ _Default is 100._

_Getter name:_ get_popDelay()<br>_Setter name:_ set_popDelay(value)

### hoverDelay

 A number representing a time delay after the mouse enters the target and before the popup is shown (in milliseconds). 

_**Remarks:**_ _Default is 0._

_Getter name:_ get_hoverDelay()<br>_Setter name:_ set_hoverDelay(value)

## Client methods

### onShow()

 Plays OnHide animation. 

### onHide()

 Plays OnHide animation. 

## Client events

### showing

 Fires when the hover menu is being shown. 

_Add event handler method:_ add_showing(handler)<br>_Remove event handler method:_ remove_showing(handler)<br>_Raise event method:_ raise_showing()



### shown

 Fires after the hover menu is shown. 

_Add event handler method:_ add_shown(handler)<br>_Remove event handler method:_ remove_shown(handler)<br>_Raise event method:_ raise_shown()



### hiding

 Fires when the hover menu is being hidden. 

_Add event handler method:_ add_hiding(handler)<br>_Remove event handler method:_ remove_hiding(handler)<br>_Raise event method:_ raise_hiding()



### hidden

 Fires after the hover menu is hidden. 

_Add event handler method:_ add_hidden(handler)<br>_Remove event handler method:_ remove_hidden(handler)<br>_Raise event method:_ raise_hidden()

