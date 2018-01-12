[Demo Page](http://ajaxcontroltoolkit.devexpress.com/Tabs/Tabs.aspx)

 TabPanel is a part of the TabContainer element. It can be used to organize page content. Each TabPanel defines its HeaderText or HeaderTemplate as well as the ContentTemplate that defines its content.The most recent tab should remain selected after a postback, and the Enabled state of tabs should be preserved after a postback. 



## Properties

| Name | Description |
| --- | --- |
| ContentTemplate |  TemplateInstance.Single ITemplate to use for rendering the body <br> |
| DynamicContextKey |  An arbitrary string value to be passed to the dynamically populated Web method <br> |
| DynamicServiceMethod |  The name of a method to call on the page or web service <br> |
| DynamicServicePath |  The URL of the web service to call <br> |
| Enabled |  Determines whether or not to display a tab for the TabPanel by default <br>_**Remarks:**_ _This can be changed on the client side_ |
| HeaderTemplate |  TemplateInstance.Single ITemplate to use to render the header <br> |
| HeaderText |  Text to display in the tab <br>_**Remarks:**_ _This property renders HTML to a page. Encode this property value as a plain text if the source of the value is not trusted to avoid XSS attacks_ |
| OnClientClick |  The name of a JavaScript function to attach to the tab's client-side Click event <br> |
| OnClientPopulated |  A handler to attach to the client-side populated event <br> |
| OnClientPopulating |  A handler to attach to the client-side populating event <br> |
| OnDemandMode |  Determines whether or not to load a tab (Always, Once, None) when the container's onDemand property is true <br> |
| ScrollBars |  Detemines whether or not to display scrollbars (None, Horizontal, Vertical, Both, Auto) in the body of the TabPanel <br> |
| UpdatePanelID |  Introduces UpdatePanelID to the client side by prototyping it <br> |
| WasLoadedOnce |  Determines the loading status of the tab in Once demand mode <br> |


## Client properties

| Name | Description |
| --- | --- |
| [dynamicContextKey](#dynamiccontextkey) |  An arbitrary string value to be passed to the dynamically populated web method <br> |
| [dynamicServiceMethod](#dynamicservicemethod) |  The name of the method to call on the page or web service <br> |
| [dynamicServicePath](#dynamicservicepath) |  The URL of the web service to call <br> |
| [enabled](#enabled) |  Determines whether or not to display the tab for the TabPanel by default <br> |
| [headerTab](#headertab) |  A header tab <br> |
| [headerText](#headertext) |  Text to display in the tab <br> |
| [onDemandMode](#ondemandmode) |  Determines whether or not to load the tab (Always, Once, None) when the container's onDemand property is true <br> |
| [owner](#owner) |  The owner TabContainer <br> |
| [ownerID](#ownerid) |  The ID of the owner TabContainer element <br> |
| [scrollBars](#scrollbars) |  Determines whether or not to display scrollbars (None, Horizontal, Vertical, Both, Auto) in the body of the TabPanel <br> |
| [tabIndex](#tabindex) |  The current tab index <br> |
| [updatePanelID](#updatepanelid) |  ID of the panel to update <br> |
| [wasLoadedOnce](#wasloadedonce) |  Determines the loading status of the tab in Once demand mode <br> |


## Client events

| Name | Description |
| --- | --- |
| [click](#click) |  Fires on a click <br> |
| [populated](#populated) |  Fires when tab populating is performed <br> |
| [populating](#populating) |  Fires when tab populating begins <br> |


## Client properties

### dynamicContextKey

 An arbitrary string value to be passed to the dynamically populated web method 

_Getter name:_ get_dynamicContextKey()<br>_Setter name:_ set_dynamicContextKey(value)

### dynamicServiceMethod

 The name of the method to call on the page or web service 

_Getter name:_ get_dynamicServiceMethod()<br>_Setter name:_ set_dynamicServiceMethod(value)

### dynamicServicePath

 The URL of the web service to call 

_Getter name:_ get_dynamicServicePath()<br>_Setter name:_ set_dynamicServicePath(value)

### enabled

 Determines whether or not to display the tab for the TabPanel by default 

_Getter name:_ get_enabled()<br>_Setter name:_ set_enabled(value)

### headerTab

 A header tab 

_Getter name:_ get_headerTab()<br>_Setter name:_ set_headerTab(value)

### headerText

 Text to display in the tab 

_Getter name:_ get_headerText()<br>_Setter name:_ set_headerText(value)

### onDemandMode

 Determines whether or not to load the tab (Always, Once, None) when the container's onDemand property is true 

_Getter name:_ get_onDemandMode()<br>_Setter name:_ set_onDemandMode(value)

### owner

 The owner TabContainer 

_Getter name:_ get_owner()<br>_Setter name:_ set_owner(value)

### ownerID

 The ID of the owner TabContainer element 

_Getter name:_ get_ownerID()<br>_Setter name:_ set_ownerID(value)

### scrollBars

 Determines whether or not to display scrollbars (None, Horizontal, Vertical, Both, Auto) in the body of the TabPanel 

_Getter name:_ get_scrollBars()<br>_Setter name:_ set_scrollBars(value)

### tabIndex

 The current tab index 

_Getter name:_ get_tabIndex()

### updatePanelID

 ID of the panel to update 

_Getter name:_ get_updatePanelID()<br>_Setter name:_ set_updatePanelID(value)

### wasLoadedOnce

 Determines the loading status of the tab in Once demand mode 

_Getter name:_ get_wasLoadedOnce()<br>_Setter name:_ set_wasLoadedOnce(value)

## Client events

### click

 Fires on a click 

_Add event handler method:_ add_click(handler)<br>_Remove event handler method:_ remove_click(handler)<br>_Raise event method:_ raise_click()



### populated

 Fires when tab populating is performed 

_Add event handler method:_ add_populated(handler)<br>_Remove event handler method:_ remove_populated(handler)<br>_Raise event method:_ raise_populated()



### populating

 Fires when tab populating begins 

_Add event handler method:_ add_populating(handler)<br>_Remove event handler method:_ remove_populating(handler)<br>_Raise event method:_ raise_populating()


