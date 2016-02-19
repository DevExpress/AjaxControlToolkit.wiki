


# PopupControlExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/PopupControl/PopupControl.aspx))

 PopupControl is an ASP.NET AJAX extender that can be attached to any control to open a popup window that displays additional content. This popup window will probably be interactive and located within an ASP.NET AJAX UpdatePanel. So, it will perform complex server-based processing (including postbacks) without affecting the rest of the page. The popup window can contain any content including ASP.NET server controls, HTML elements, etc. Once work of the popup window is done, a simple server-side call dismisses it and triggers any relevant script on the client to run and update the page dynamically. 



## Properties

| Name | Description |
| --- | --- |
| CommitProperty |  Optional setting specifying a property of the control being extended that should be set with the result of the popup <br>_**Remarks:**_ _If the property value is missing (an empty line), the default "value" property will be used_ |
| CommitScript |  Optional setting specifying an additional script to run after the result of the popup is set <br> |
| ExtenderControlID |  The ID of the extender control <br> |
| OffsetX |  The number of pixels to offset the Popup from its default position, as specified by Position <br> |
| OffsetY |  The number of pixels to offset the Popup from its default position, as specified by Position <br> |
| OnHide |  OnHide animation will be played each time the popup is hidden <br> |
| OnShow |  OnShow animation will be played each time the popup is displayed. The popup will be positioned correctly but hidden. Animation can be used to display the popup with other visual effects <br> |
| PopupControlID |  The ID of the control to display <br> |
| Position |  Optional setting specifying where the popup should be positioned relative to the target control (Left, Right, Top, Bottom, or Center) <br> |


## Methods

| Name | Description |
| --- | --- |
| [Cancel()](#cancel) |  Cancels the popup control and hides it abandoning results <br> |
| [Commit(result)](#commitresult) |  Commits the popup control and hides it applying the specified result <br> |
| [GetProxyForCurrentPopup(page)](#getproxyforcurrentpopuppage) |  Returns a proxy PopupControlExtender representing the currently active popup on the specified page <br> |


## Client properties

| Name | Description |
| --- | --- |
| [commitProperty](#commitproperty) |  The property of a control being extended that should be set with the result of the popup <br> |
| [commitScript](#commitscript) |  An additional script to run after the result of the popup is set <br> |
| [extenderControlID](#extendercontrolid) |  The ID of the extender control <br> |
| [offsetX](#offsetx) |  The number of pixels to horizontally offset the Popup from its default position <br> |
| [offsetY](#offsety) |  The number of pixels to vertically offset the Popup from its default position <br> |
| [onHide](#onhide) |  A JSON definition of generic OnHide Animation <br> |
| [onHideBehavior](#onhidebehavior) |  Generic OnHide Animation behavior <br> |
| [onShow](#onshow) |  A JSON definition of generic OnShow Animation <br> |
| [onShowBehavior](#onshowbehavior) |  Generic OnShow Animation behavior <br> |
| [popupControlID](#popupcontrolid) |  The ID of the control to display <br> |
| [popupVisible](#popupvisible) |  Determines whether or not the popup is visible <br> |
| [position](#position) |  Determines where the popup should be positioned relative to the target control (Left, Right, Top, Bottom, or Center) <br> |


## Client methods

| Name | Description |
| --- | --- |
| [hidePopup()](#hidepopup) |  Hides the popup <br> |
| [onHide()](#onhide) |  Plays OnHide animation <br> |
| [onShow()](#onshow) |  Plays OnShow animation <br> |
| [showPopup()](#showpopup) |  Shows the popup <br> |


## Client events

| Name | Description |
| --- | --- |
| [hidden](#hidden) |  Firs after the popup is hidden <br> |
| [hiding](#hiding) |  Fires when the popup is being hidden <br> |
| [showing](#showing) |  Fires when the popup is being shown <br> |
| [shown](#shown) |  Fires after the popup is shown <br> |


## Client properties

### onShow

 A JSON definition of generic OnShow Animation 

_Getter name:_ get_onShow()<br>_Setter name:_ set_onShow(value)

### onShowBehavior

 Generic OnShow Animation behavior 

_Getter name:_ get_onShowBehavior()

### onHide

 A JSON definition of generic OnHide Animation 

_Getter name:_ get_onHide()<br>_Setter name:_ set_onHide(value)

### onHideBehavior

 Generic OnHide Animation behavior 

_Getter name:_ get_onHideBehavior()

### popupControlID

 The ID of the control to display 

_Getter name:_ get_popupControlID()<br>_Setter name:_ set_popupControlID(value)

### commitProperty

 The property of a control being extended that should be set with the result of the popup 

_Getter name:_ get_commitProperty()<br>_Setter name:_ set_commitProperty(value)

### commitScript

 An additional script to run after the result of the popup is set 

_Getter name:_ get_commitScript()<br>_Setter name:_ set_commitScript(value)

### position

 Determines where the popup should be positioned relative to the target control (Left, Right, Top, Bottom, or Center) 

_Getter name:_ get_position()<br>_Setter name:_ set_position(value)

### extenderControlID

 The ID of the extender control 

_Getter name:_ get_extenderControlID()<br>_Setter name:_ set_extenderControlID(value)

### offsetX

 The number of pixels to horizontally offset the Popup from its default position 

_Getter name:_ get_offsetX()<br>_Setter name:_ set_offsetX(value)

### offsetY

 The number of pixels to vertically offset the Popup from its default position 

_Getter name:_ get_offsetY()<br>_Setter name:_ set_offsetY(value)

### popupVisible

 Determines whether or not the popup is visible 

_Getter name:_ get_popupVisible()

## Methods

### Cancel()

 Cancels the popup control and hides it abandoning results 

### Commit(result)

 Commits the popup control and hides it applying the specified result 

_Params:_

* **result**
    * _Type:_ String
    * _Description:_ Result


### GetProxyForCurrentPopup(page)

 Returns a proxy PopupControlExtender representing the currently active popup on the specified page 

_**Remarks:**_ _Only the Cancel and Commit methods should be called on the proxy_

_Params:_

* **page**
    * _Type:_ Page
    * _Description:_ Page


## Client methods

### showPopup()

 Shows the popup 

### hidePopup()

 Hides the popup 

### onShow()

 Plays OnShow animation 

### onHide()

 Plays OnHide animation 

## Client events

### showing

 Fires when the popup is being shown 

_Add event handler method:_ add_showing(handler)<br>_Remove event handler method:_ remove_showing(handler)<br>_Raise event method:_ raise_showing()



### shown

 Fires after the popup is shown 

_Add event handler method:_ add_shown(handler)<br>_Remove event handler method:_ remove_shown(handler)<br>_Raise event method:_ raise_shown()



### hiding

 Fires when the popup is being hidden 

_Add event handler method:_ add_hiding(handler)<br>_Remove event handler method:_ remove_hiding(handler)<br>_Raise event method:_ raise_hiding()



### hidden

 Firs after the popup is hidden 

_Add event handler method:_ add_hidden(handler)<br>_Remove event handler method:_ remove_hidden(handler)<br>_Raise event method:_ raise_hidden()

