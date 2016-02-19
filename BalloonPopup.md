


# BalloonPopupExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/BalloonPopup/BalloonPopup.aspx))

 The BalloonPopupExtender control displays a popup which can contain any content. 



## Properties

| Name | Description |
| --- | --- |
| BalloonPopupControlID |  The ID of the control to display <br> |
| BalloonSize |  Optional setting specifying the size of balloon popup. (Small, Medium and Large). Default value is Small <br> |
| BalloonStyle |  Optional setting specifying the theme of balloon popup. Default value is Rectangle <br> |
| CustomClassName |  This is required if user choose BalloonStyle to Custom. This specifies the name of the css class for the custom theme <br> |
| CustomCssUrl |  This is required if user choose BalloonStyle to Custom. This specifies the url of custom css which will display custom theme <br> |
| DisplayOnClick |  Optional setting specifying whether to display balloon popup on the client onClick event. Default value is true <br> |
| DisplayOnFocus |  Optional setting specifying whether to display balloon popup on the client onFocus event. Default value is false <br> |
| DisplayOnMouseOver |  Optional setting specifying whether to display balloon popup on the client onMouseOver event. Default value is false <br> |
| ExtenderControlID |  Extender control ID <br> |
| OffsetX |  Optional X (horizontal) offset for the popup window (relative to the target control). Default value is 0 <br> |
| OffsetY |  Optional Y (vertical) offset for the popup window (relative to the target control). Default value is 0 <br> |
| OnHide |  The OnHide animation will be played each time the popup is hidden <br> |
| OnShow |  The OnShow animation will be played each time the popup is displayed. The popup will be positioned correctly but hidden <br>_**Remarks:**_ _The animation can use to display the popup along with any other visual effects_ |
| Position |  Optional setting specifying where the popup should be positioned relative to the target control <br>_**Remarks:**_ _(TopRight, TopLeft, BottomRight, BottomLeft, Auto) Default value is Auto_ |
| ScrollBars |  Optional setting specifying whether to display scrollbar if contents are overflowing. Default value is Auto <br> |
| UseShadow |  Optional setting specifying whether to display shadow of balloon popup or not <br> |


## Client properties

| Name | Description |
| --- | --- |
| [balloonPopopControlID](#balloonpopopcontrolid) |  The ID of the control to display <br> |
| [balloonPopupPosition](#balloonpopupposition) |  Optional setting specifying where the popup should be positioned relative to the target control. Default value is Auto <br> |
| [balloonPopupStyle](#balloonpopupstyle) |  Optional setting specifying the theme of balloon popup. Default value is Rectangle <br> |
| [balloonSize](#balloonsize) |  Optional setting specifying the size of balloon popup. Default value is Small <br> |
| [customClassName](#customclassname) |  This is required if user choose BalloonStyle to Custom. This specifies the name of the css class for the custom theme <br> |
| [displayOnClick](#displayonclick) |  Optional setting specifying whether to display balloon popup on the client onClick event. Default value is true <br> |
| [displayOnFocus](#displayonfocus) |  Optional setting specifying whether to display balloon popup on the client onFocus event. Default value is false <br> |
| [displayOnMouseOver](#displayonmouseover) |  Optional setting specifying whether to display balloon popup on the client onMouseOver event. Default value is false <br> |
| [extenderControlID](#extendercontrolid) |  Extender control ID <br> |
| [offsetX](#offsetx) |  Optional X (horizontal) offset for the popup window (relative to the target control) <br> |
| [offsetY](#offsety) |  Optional Y (horizontal) offset for the popup window (relative to the target control) <br> |
| [onHide](#onhide) |  Generic OnHide Animation's JSON definition <br> |
| [onShow](#onshow) |  Generic OnShow Animation's JSON definition <br> |
| [onShowBehavior](#onshowbehavior) |  Generic OnShow Animation's behavior <br> |
| [popupVisible](#popupvisible) |  Whether popup is visible. Default value is false <br> |
| [scrollBars](#scrollbars) |  Optional setting specifying whether to display scrollbar if contents are overflowing. Default value is Auto <br> |
| [useShadow](#useshadow) |  Optional setting specifying whether to display shadow of balloon popup or not. Default value is true <br> |


## Client methods

| Name | Description |
| --- | --- |
| [hidePopup()](#hidepopup) |  Hides the popup <br> |
| [onHide()](#onhide) |  Play the OnHide animation <br> |
| [onHideBehavior()](#onhidebehavior) |  Generic OnHide Animation's behavior <br> |
| [onShow()](#onshow) |  Play the OnShow animation <br> |
| [pageHeight()](#pageheight) |  Calculates container height <br> |
| [pageWidth()](#pagewidth) |  Calculates container width <br> |
| [posLeft()](#posleft) |  Calculates popup left offset <br> |
| [posTop()](#postop) |  Calculates popup top offset <br> |
| [showPopup()](#showpopup) |  Shows the popup <br> |


## Client events

| Name | Description |
| --- | --- |
| [hidden](#hidden) |  Fires when popup is hidden <br> |
| [hiding](#hiding) |  Fires when popup is hiding <br> |
| [showing](#showing) |  Fires when popup is showing <br> |
| [shown](#shown) |  Fires when popup is shown <br> |


## Client properties

### balloonPopopControlID

 The ID of the control to display 

_Getter name:_ get_balloonPopupControlID()<br>_Setter name:_ set_balloonPopupControlID(value)

### balloonPopupPosition

 Optional setting specifying where the popup should be positioned relative to the target control. Default value is Auto 

_Getter name:_ get_balloonPopupPosition()<br>_Setter name:_ set_balloonPopupPosition(value)

### balloonPopupStyle

 Optional setting specifying the theme of balloon popup. Default value is Rectangle 

_Getter name:_ get_balloonPopupStyle()<br>_Setter name:_ set_balloonPopupStyle(value)

### offsetX

 Optional X (horizontal) offset for the popup window (relative to the target control) 

_Getter name:_ get_offsetX()<br>_Setter name:_ set_offsetX(value)

### offsetY

 Optional Y (horizontal) offset for the popup window (relative to the target control) 

_Getter name:_ get_offsetY()<br>_Setter name:_ set_offsetY(value)

### extenderControlID

 Extender control ID 

_Getter name:_ get_extenderControlID()<br>_Setter name:_ set_extenderControlID(value)

### displayOnMouseOver

 Optional setting specifying whether to display balloon popup on the client onMouseOver event. Default value is false 

_Getter name:_ get_displayOnMouseOver()<br>_Setter name:_ set_displayOnMouseOver(value)

### displayOnFocus

 Optional setting specifying whether to display balloon popup on the client onFocus event. Default value is false 

_Getter name:_ get_displayOnFocus()<br>_Setter name:_ set_displayOnFocus(value)

### displayOnClick

 Optional setting specifying whether to display balloon popup on the client onClick event. Default value is true 

_Getter name:_ get_displayOnClick()<br>_Setter name:_ set_displayOnClick(value)

### balloonSize

 Optional setting specifying the size of balloon popup. Default value is Small 

_Getter name:_ get_balloonSize()<br>_Setter name:_ set_balloonSize(value)

### useShadow

 Optional setting specifying whether to display shadow of balloon popup or not. Default value is true 

_Getter name:_ get_useShadow()<br>_Setter name:_ set_useShadow(value)

### scrollBars

 Optional setting specifying whether to display scrollbar if contents are overflowing. Default value is Auto 

_Getter name:_ get_scrollBars()<br>_Setter name:_ set_scrollBars(value)

### popupVisible

 Whether popup is visible. Default value is false 

_Getter name:_ get_popupVisible()

### onShow

 Generic OnShow Animation's JSON definition 

_Getter name:_ get_onShow()<br>_Setter name:_ set_onShow(value)

### onShowBehavior

 Generic OnShow Animation's behavior 

_Getter name:_ get_onShowBehavior()

### onHide

 Generic OnHide Animation's JSON definition 

_Getter name:_ get_onHide()<br>_Setter name:_ set_onHide(value)

### customClassName

 This is required if user choose BalloonStyle to Custom. This specifies the name of the css class for the custom theme 

_Getter name:_ get_customClassName()<br>_Setter name:_ set_customClassName(value)

## Client methods

### showPopup()

 Shows the popup 

### hidePopup()

 Hides the popup 

### onShow()

 Play the OnShow animation 

### onHideBehavior()

 Generic OnHide Animation's behavior 

### onHide()

 Play the OnHide animation 

### posTop()

 Calculates popup top offset 

### posLeft()

 Calculates popup left offset 

### pageHeight()

 Calculates container height 

### pageWidth()

 Calculates container width 

## Client events

### showing

 Fires when popup is showing 

_Add event handler method:_ add_showing(handler)<br>_Remove event handler method:_ remove_showing(handler)<br>_Raise event method:_ raise_showing()



### shown

 Fires when popup is shown 

_Add event handler method:_ add_shown(handler)<br>_Remove event handler method:_ remove_shown(handler)<br>_Raise event method:_ raise_shown()



### hiding

 Fires when popup is hiding 

_Add event handler method:_ add_hiding(handler)<br>_Remove event handler method:_ remove_hiding(handler)<br>_Raise event method:_ raise_hiding()



### hidden

 Fires when popup is hidden 

_Add event handler method:_ add_hidden(handler)<br>_Remove event handler method:_ remove_hidden(handler)<br>_Raise event method:_ raise_hidden()

