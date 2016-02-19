


# TabContainer ([demo](http://ajaxcontroltoolkit.devexpress.com/Tabs/Tabs.aspx))

 TabContainer is an ASP.NET AJAX Control, which creates a set of tabs that can be used to organize page content. TabContainer is a host for a number of TabPanel controls. 



## Properties

| Name | Description |
| --- | --- |
| ActiveTab |  The current active tab <br> |
| ActiveTabIndex |  The first tab to show <br> |
| ActiveTabIndexForClient |  The first tab to show <br>_**Remarks:**_ _For the client side_ |
| AutoPostBack |  Make an auto postback from JavaScript when a tab index changes <br> |
| CssClass |  The CSS class override used to define custom look and feel for tabs <br>_**Remarks:**_ _See the Tabs Theming section for more details_ |
| Height |  Height of a tab body (does not include TabPanel headers) <br> |
| OnClientActiveTabChanged |  Fires on the client side when a tab is changed <br> |
| OnDemand |  Determines whether or not to render/load precise tabs on demand or all tabs on page load <br> |
| ScrollBars |  Determines whether or not to display scrollbars (None, Horizontal, Vertical, Both, Auto) in the TabContainer body <br> |
| Tabs |  A collection of tabs <br> |
| TabStripPlacement |  Determines whether or not to render tabs on top of the container or below (Top, Bottom) <br> |
| UniqueID |  AutoPostback ID <br> |
| UseVerticalStripPlacement |  Determines whether or not to render tabs on the left or right side of the container <br> |
| VerticalStripWidth |  Width of tab panels when tabs are displayed vertically <br> |
| Width |  Width of the tab body <br> |


## Events

| Name | Description |
| --- | --- |
| ActiveTabChanged |  Fires on the server side when a tab is changed after a postback <br> |


## Client properties

| Name | Description |
| --- | --- |
| [activeTab](#activetab) |  The currently active tab <br> |
| [activeTabIndex](#activetabindex) |  The first tab to show <br> |
| [autoPostBackId](#autopostbackid) |  AutoPostback ID <br> |
| [onDemand](#ondemand) |  Determines whether or not to render/load tabs on demand or all tabs on page load <br> |
| [scrollBars](#scrollbars) |  Determines whether or not to display scrollbars (None, Horizontal, Vertical, Both, Auto) in the TabContainer body <br> |
| [tabs](#tabs) |  A collection of tabs <br> |
| [tabStripPlacement](#tabstripplacement) |  Determines whether or not to render tabs on top of the container or below (Top, Bottom) <br> |
| [useVerticalStripPlacement](#useverticalstripplacement) |  Determines whether or not to render tabs on the left or right side of the container <br> |


## Client methods

| Name | Description |
| --- | --- |
| [getFirstTab(includeDisabled)](#getfirsttabincludedisabled) |  Returns TabContainer's first tab <br> |
| [getLastTab(includeDisabled)](#getlasttabincludedisabled) |  Returns TabContainer's last tab <br> |
| [getNearestTab(includeDisabled)](#getnearesttabincludedisabled) |  Returns TabContainer's nearest tab <br> |
| [getNextTab(includeDisabled)](#getnexttabincludedisabled) |  Returns TabContainer's next tab <br> |
| [getPreviousTab(includeDisabled)](#getprevioustabincludedisabled) |  Returns TabContainer's previous tab <br> |
| [saveClientState()](#saveclientstate) |  Saves JSON state serialized on the client side <br> |


## Client events

| Name | Description |
| --- | --- |
| [activeTabChanged](#activetabchanged) |  Fires when a tab is changed <br> |


## Client properties

### activeTabIndex

 The first tab to show 

_Getter name:_ get_activeTabIndex()<br>_Setter name:_ set_activeTabIndex(value)

### tabs

 A collection of tabs 

_Getter name:_ get_tabs()

### activeTab

 The currently active tab 

_Getter name:_ get_activeTab()<br>_Setter name:_ set_activeTab(value)

### autoPostBackId

 AutoPostback ID 

_Getter name:_ get_autoPostBackId()<br>_Setter name:_ set_autoPostBackId(value)

### scrollBars

 Determines whether or not to display scrollbars (None, Horizontal, Vertical, Both, Auto) in the TabContainer body 

_Getter name:_ get_scrollBars()<br>_Setter name:_ set_scrollBars(value)

### tabStripPlacement

 Determines whether or not to render tabs on top of the container or below (Top, Bottom) 

_Getter name:_ get_tabStripPlacement()<br>_Setter name:_ set_tabStripPlacement(value)

### useVerticalStripPlacement

 Determines whether or not to render tabs on the left or right side of the container 

_Getter name:_ get_useVerticalStripPlacement()<br>_Setter name:_ set_useVerticalStripPlacement(value)

### onDemand

 Determines whether or not to render/load tabs on demand or all tabs on page load 

_Getter name:_ get_onDemand()<br>_Setter name:_ set_onDemand(value)

## Client methods

### getFirstTab(includeDisabled)

 Returns TabContainer's first tab 

_Params:_

* **includeDisabled**
    * _Type:_ Boolean
    * _Description:_ Include disabled tabs


### getLastTab(includeDisabled)

 Returns TabContainer's last tab 

_Params:_

* **includeDisabled**
    * _Type:_ Boolean
    * _Description:_ Include disabled tabs


### getNextTab(includeDisabled)

 Returns TabContainer's next tab 

_Params:_

* **includeDisabled**
    * _Type:_ Boolean
    * _Description:_ Include disabled tabs


### getPreviousTab(includeDisabled)

 Returns TabContainer's previous tab 

_Params:_

* **includeDisabled**
    * _Type:_ Boolean
    * _Description:_ Include disabled Tabs


### getNearestTab(includeDisabled)

 Returns TabContainer's nearest tab 

_Params:_

* **includeDisabled**
    * _Type:_ Boolean
    * _Description:_ Include disabled tabs


### saveClientState()

 Saves JSON state serialized on the client side 

## Client events

### activeTabChanged

 Fires when a tab is changed 

_Add event handler method:_ add_activeTabChanged(handler)<br>_Remove event handler method:_ remove_activeTabChanged(handler)<br>_Raise event method:_ raise_activeTabChanged()

