


# ModalPopupExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/ModalPopup/ModalPopup.aspx))

 The ModalPopup extender allows you to display content in an element that mimics a modal dialog box, which prevents a user from interacting with the rest of pages. The modal content can contain any hierarchy of controls. It is displayed above background (in z-order) that can have a custom style applied to it. Clicking OK or Cancel in the modal popup dismisses the content and optionally runs a custom script. The custom script is typically used to apply changes that were made in the modal popup. If a postback is required, you can allow the OK or Cancel control to perform a postback. By default, the modal content is centered on the page. However, you can set absolute positiniong and set only X or Y to center the content vertically or horizontally. 



## Properties

| Name | Description |
| --- | --- |
| BackgroundCssClass |  A CSS class to apply to the background when the modal popup is displayed <br> |
| CancelControlID |  ID of an element that cancels the modal popup <br> |
| Drag |  A Boolean value that specifies whether or not the modal popup can be dragged <br>_**Remarks:**_ _This property is obsolete_ |
| DropShadow |  Set to True to automatically add a drop shadow to the modal popup <br> |
| OkControlID |  ID of an element that dismisses the modal popup <br> |
| OnCancelScript |  A script to run when the modal popup is dismissed using the element specified in CancelControlID <br> |
| OnHidden |  Animation to perform once the modal popup is hidden <br> |
| OnHiding |  Animation to perform just before the modal popup is hidden. The popup closes only after animation completes <br> |
| OnOkScript |  A script to run when the modal popup is dismissed using the element specified in OkControlID <br> |
| OnShowing |  Animation to perform just before the modal popup is shown <br> |
| OnShown |  Animation to perform once the modal popup is shown <br> |
| PopupControlID |  ID of an element to display as a modal popup <br> |
| PopupDragHandleControlID |  ID of the embedded element that contains a popup header and title that will be used as a drag handle <br> |
| RepositionMode |  A value that determines if the popup must be repositioned when the window is resized or scrolled <br> |
| X |  The X coordinate of the top/left corner of the modal popup <br>_**Remarks:**_ _If this value is not specified, the popup will be centered horizontally_ |
| Y |  The Y coordinate of the top/left corner of the modal popup <br>_**Remarks:**_ _If this value is not specified, the popup will be centered vertically_ |


## Client properties

| Name | Description |
| --- | --- |
| [backgroundCssClass](#backgroundcssclass) |  A CSS class to apply to the background when the modal popup is displayed <br> |
| [cancelControlID](#cancelcontrolid) |  ID of an element that cancels the modal popup <br> |
| [drag](#drag) |  A Boolean value that specifies whether or not the modal popup can be dragged <br> |
| [dropShadow](#dropshadow) |  A Boolean value that specifies whether or not a drop shadow should be added to the modal popup <br> |
| [okControlID](#okcontrolid) |  ID of an element that dismisses the modal popup <br> |
| [onCancelScript](#oncancelscript) |  A script to run when the modal popup is dismissed by the element specified using the cancelControlID property <br> |
| [onHidden](#onhidden) |  A JSON definition of generic OnShowing Animation. Played before the Popup is hidden <br> |
| [onHiding](#onhiding) |  A JSON definition of generic OnShowing Animation. Played before the Popup is being hidden <br> |
| [onOkScript](#onokscript) |  A script to run when the modal popup is dismissed by the element specified using the okControlID property <br> |
| [onShowing](#onshowing) |  A JSON definition of generic OnShowing Animation. Played before the Popup is being shown <br> |
| [onShown](#onshown) |  A JSON definition of generic OnShowing Animation. Played before the Popup is shown <br> |
| [popupControlID](#popupcontrolid) |  ID of an element to display as a modal popup <br> |
| [popupDragHandleControlID](#popupdraghandlecontrolid) |  ID of an element to display as a drag handle for the modal popup <br> |
| [repositionMode](#repositionmode) |  The Sys.Extended.UI.ModalPopupRepositionMode object that determines whether the modal popup should be repositioned on window resize or scroll <br> |
| [x](#x) |  The distance from the left side of the modal popup to the left border of the browser window in pixels <br> |
| [y](#y) |  The distance from the top side of the modal popup to the top border of the browser window in pixels <br> |


## Client methods

| Name | Description |
| --- | --- |
| [disableTab()](#disabletab) |  Changes tab indices so that tabbing moves focus only through the modal dialog box <br> |
| [hide()](#hide) |  Hides an element that is referenced by the PopupControlID property <br> |
| [restoreTab()](#restoretab) |  Restores tab indices from the page <br> |
| [show()](#show) |  Displays an element that is referenced by the PopupControlID property as a modal dialog box <br> |


## Client events

| Name | Description |
| --- | --- |
| [hidden](#hidden) |  Fires when the popup is hidden <br> |
| [hiding](#hiding) |  Fires when the popup is being hidden <br> |
| [showing](#showing) |  Fires when the popup is being shown <br> |
| [shown](#shown) |  Fires when the popup is shown <br> |


## Client properties

### popupControlID

 ID of an element to display as a modal popup 

_Getter name:_ get_popupControlID()<br>_Setter name:_ set_popupControlID(value)

### x

 The distance from the left side of the modal popup to the left border of the browser window in pixels 

_Getter name:_ get_x()<br>_Setter name:_ set_x(value)

### y

 The distance from the top side of the modal popup to the top border of the browser window in pixels 

_Getter name:_ get_y()<br>_Setter name:_ set_y(value)

### popupDragHandleControlID

 ID of an element to display as a drag handle for the modal popup 

_Getter name:_ get_popupDragHandleControlID()<br>_Setter name:_ set_popupDragHandleControlID(value)

### backgroundCssClass

 A CSS class to apply to the background when the modal popup is displayed 

_Getter name:_ get_backgroundCssClass()<br>_Setter name:_ set_backgroundCssClass(value)

### dropShadow

 A Boolean value that specifies whether or not a drop shadow should be added to the modal popup 

_Getter name:_ get_dropShadow()<br>_Setter name:_ set_dropShadow(value)

### drag

 A Boolean value that specifies whether or not the modal popup can be dragged 

_**Remarks:**_ _This property is obsolete._

_Getter name:_ get_drag()<br>_Setter name:_ set_drag(value)

### okControlID

 ID of an element that dismisses the modal popup 

_Getter name:_ get_okControlID()<br>_Setter name:_ set_okControlID(value)

### cancelControlID

 ID of an element that cancels the modal popup 

_Getter name:_ get_cancelControlID()<br>_Setter name:_ set_cancelControlID(value)

### onOkScript

 A script to run when the modal popup is dismissed by the element specified using the okControlID property 

_Getter name:_ get_onOkScript()<br>_Setter name:_ set_onOkScript(value)

### onCancelScript

 A script to run when the modal popup is dismissed by the element specified using the cancelControlID property 

_Getter name:_ get_onCancelScript()<br>_Setter name:_ set_onCancelScript(value)

### repositionMode

 The Sys.Extended.UI.ModalPopupRepositionMode object that determines whether the modal popup should be repositioned on window resize or scroll 

_Getter name:_ get_repositionMode()<br>_Setter name:_ set_repositionMode(value)

### onShowing

 A JSON definition of generic OnShowing Animation. Played before the Popup is being shown 

_Getter name:_ get_onShowing()<br>_Setter name:_ set_onShowing(value)

### onShown

 A JSON definition of generic OnShowing Animation. Played before the Popup is shown 

_Getter name:_ get_onShown()<br>_Setter name:_ set_onShown(value)

### onHiding

 A JSON definition of generic OnShowing Animation. Played before the Popup is being hidden 

_Getter name:_ get_onHiding()<br>_Setter name:_ set_onHiding(value)

### onHidden

 A JSON definition of generic OnShowing Animation. Played before the Popup is hidden 

_Getter name:_ get_onHidden()<br>_Setter name:_ set_onHidden(value)

## Client methods

### show()

 Displays an element that is referenced by the PopupControlID property as a modal dialog box 

### disableTab()

 Changes tab indices so that tabbing moves focus only through the modal dialog box 

### restoreTab()

 Restores tab indices from the page 

### hide()

 Hides an element that is referenced by the PopupControlID property 

## Client events

### showing

 Fires when the popup is being shown 

_Add event handler method:_ add_showing(handler)<br>_Remove event handler method:_ remove_showing(handler)<br>_Raise event method:_ raise_showing()



### shown

 Fires when the popup is shown 

_Add event handler method:_ add_shown(handler)<br>_Remove event handler method:_ remove_shown(handler)<br>_Raise event method:_ raise_shown()



### hiding

 Fires when the popup is being hidden 

_Add event handler method:_ add_hiding(handler)<br>_Remove event handler method:_ remove_hiding(handler)<br>_Raise event method:_ raise_hiding()



### hidden

 Fires when the popup is hidden 

_Add event handler method:_ add_hidden(handler)<br>_Remove event handler method:_ remove_hidden(handler)<br>_Raise event method:_ raise_hidden()

