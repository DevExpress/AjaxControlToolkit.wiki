[Demo Page](http://ajaxcontroltoolkit.devexpress.com/Accordion/Accordion.aspx)

 The Accordion control represents a series of panes that can be viewed one at a time. The control is used to create "strongly typed" access to the AccordionBehavior. Its major purpose is to structure the content in a way that the AccordionBehavior can understand it. 



## Properties

| Name | Description |
| --- | --- |
| AutoSize |  Determines how to controll resizing of the Accordion. If it is set to None, then the Accordion can grow as large or as small as necessary. If it is set to Limit, then the Accordion will always be less than or equal to its Height. If it is set to Fill then it will always be equal to its height. The default is None. <br> |
| ContentCssClass |  The default Content CSS class <br> |
| ContentTemplate |  A template for the content of databound panes <br> |
| Controls |  Prevent the Controls property from appearing in the editor (so that people will use the Panes collection instead) <br> |
| DataMember |  A member in the DataSource to bind to <br> |
| DataSource |  The data source that provides data for populating the list of AccordionPanes <br> |
| DataSourceID |  The ID of the DataControl that this control should use to retrieve its data source. When the control is bound to a DataControl, it can retrieve a data source instance on demand, and thereby attempt to work in auto-DataBind mode. <br> |
| FadeTransitions |  Whether or not to use a fade effect when transitioning between selected Accordion Panes. The default is false <br> |
| FramesPerSecond |  The number of frames per second used in animation effects' transition. This is used to tune performance when using FadeTransition, a large number of Accordion Panes, etc. The default is 30. <br> |
| HeaderCssClass |  The default Header CSS class <br> |
| HeaderSelectedCssClass |  The default selected Header CSS Class <br> |
| HeaderTemplate |  A template for the Header of databound panes <br> |
| Panes |  A collection of child panes in the Accordion <br> |
| RequireOpenedPane |  Whether or not clicking the header will close the currently opened pane (leaving all the Accordion's panes closed). The default is true <br> |
| SelectedIndex |  Index of the AccordionPane to be displayed (this property must be set before OnPreRender). The default is 0 <br> |
| SuppressHeaderPostbacks |  Whether or not we suppress the client-side click handlers of any elements (including server controls like Button or HTML elements like anchor) in the header sections of the Accordion. The default is false <br> |
| TransitionDuration |  Length of the transition animation in milliseconds. The default is 500 <br> |


## Methods

| Name | Description |
| --- | --- |
| [DataBind()](#databind) |  Bind the Accordion to its DataSource <br> |
| [FindControl(id)](#findcontrolid) |  Override FindControl to look first at this control, then check each of its child AccordionPanes for the control <br> |


## Events

| Name | Description |
| --- | --- |
| ItemCommand |  An event to raise when a command is fired <br> |
| ItemCreated |  An event to raise when an item (i.e. Pane's Header or Content) is created during data binding <br> |
| ItemDataBound |  An event to raise when an item (i.e. Pane's Header or Content) is data bound <br> |


## Client properties

| Name | Description |
| --- | --- |
| [autoSize](#autosize) |  Controls how the Accordion changes its size to occupy space on a web page. <br> |
| [fadeTransitions](#fadetransitions) |  True - to use the fading transition effect for Accordion panes, false - for standard transitions. <br> |
| [framesPerSecond](#framespersecond) |  The number of steps per second in transition animations. The default value is 30 frames per second. <br> |
| [headerCssClass](#headercssclass) |  The name of the CSS class applied to headers. <br> |
| [headerSelectedCssClass](#headerselectedcssclass) |  The name of the CSS class applied to the selected header. <br> |
| [requireOpenedPane](#requireopenedpane) |  True - to force the Accordion to always have one pane expanded, false - to enable end-users to close all panes. <br> |
| [selectedIndex](#selectedindex) |  The index of a pane selected to display its content. <br> |
| [suppressHeaderPostbacks](#suppressheaderpostbacks) |  A Boolean value specifying whether the Accordion control will not be interrupted by the default click event of the anchor tag specified in the header element's template. If set to true, this property prevents any client event handler that may interrupt the activity of the Accordion control. <br> |
| [transitionDuration](#transitionduration) |  The number of milliseconds a transition effect takes to complete. The default value is 250ms. <br> |


## Client methods

| Name | Description |
| --- | --- |
| [addPane(header, content)](#addpaneheader-content) |  Creates a new Accordion pane and adds it to the Panes collection. The method provides references to the created pane's header and content DIVs. <br> |
| [getCount()](#getcount) |  Returns the total number of panes. <br> |
| [getPane(index)](#getpaneindex) |  Returns an Accordion pane specified by its index. If no index is provided, the currently selected pane is returned. <br> |


## Client events

| Name | Description |
| --- | --- |
| [selectedIndexChanged](#selectedindexchanged) |  Fires after a pane header is clicked and the Accordion changes the selected pane. <br> |
| [selectedIndexChanging](#selectedindexchanging) |  Fires after a pane header is clicked but before the Accordion changes the selected pane. <br> |


## Client properties

### autoSize

 Controls how the Accordion changes its size to occupy space on a web page. 

_**Remarks:**_ _If set to None, the Accordion grows/shrinks vertically without restriction when its pane is expanded/collapsed; this can cause other elements on a web page to move up and down with it. If set to Limit, the Accordion never grows larger than the value specified by its Height property; this will cause the Accordion content to scroll if it is too large to be displayed. If set to Fill, the Accordion always keeps the same size as its Height property. This will cause the content to be expanded or shrunk if it isn't of the right size._

_Getter name:_ get_autoSize()

### fadeTransitions

 True - to use the fading transition effect for Accordion panes, false - for standard transitions. 

_Getter name:_ get_fadeTransitions()<br>_Setter name:_ set_fadeTransitions(value)

### framesPerSecond

 The number of steps per second in transition animations. The default value is 30 frames per second. 

_Getter name:_ get_framesPerSecond()<br>_Setter name:_ set_framesPerSecond(value)

### headerCssClass

 The name of the CSS class applied to headers. 

_Getter name:_ get_headerCssClass()<br>_Setter name:_ set_headerCssClass(value)

### headerSelectedCssClass

 The name of the CSS class applied to the selected header. 

_Getter name:_ get_headerSelectedCssClass()<br>_Setter name:_ get_headerSelectedCssClass(value)

### requireOpenedPane

 True - to force the Accordion to always have one pane expanded, false - to enable end-users to close all panes. 

_Getter name:_ get_requireOpenedPane()<br>_Setter name:_ set_requireOpenedPane(value)

### selectedIndex

 The index of a pane selected to display its content. 

_Getter name:_ get_selectedIndex()<br>_Setter name:_ set_selectedIndex(value)

### suppressHeaderPostbacks

 A Boolean value specifying whether the Accordion control will not be interrupted by the default click event of the anchor tag specified in the header element's template. If set to true, this property prevents any client event handler that may interrupt the activity of the Accordion control. 

_Getter name:_ get_suppressHeaderPostbacks()<br>_Setter name:_ set_suppressHeaderPostbacks(value)

### transitionDuration

 The number of milliseconds a transition effect takes to complete. The default value is 250ms. 

_Getter name:_ get_transitionDuration()<br>_Setter name:_ set_transitionDuration(value)

## Methods

### DataBind()

 Bind the Accordion to its DataSource 

### FindControl(id)

 Override FindControl to look first at this control, then check each of its child AccordionPanes for the control 

_Params:_

* **id**
    * _Type:_ String
    * _Description:_ ID of the control to find


## Client methods

### addPane(header, content)

 Creates a new Accordion pane and adds it to the Panes collection. The method provides references to the created pane's header and content DIVs. 

_Params:_

* **header**
    * _Type:_ Object
    * _Description:_ header element of the new Accordion pane


* **content**
    * _Type:_ Object
    * _Description:_ content element of the new Accordion pane


### getCount()

 Returns the total number of panes. 

### getPane(index)

 Returns an Accordion pane specified by its index. If no index is provided, the currently selected pane is returned. 

_Params:_

* **index**
    * _Type:_ Number
    * _Description:_ index of the desired Accordion pane. If the index is not provided, we use the currently selected index. In the event the provided index (or the currently selected index) is outside the bounds of the panes collection, we return null.


## Client events

### selectedIndexChanged

 Fires after a pane header is clicked and the Accordion changes the selected pane. 

_Add event handler method:_ add_selectedIndexChanged(handler)<br>_Remove event handler method:_ remove_selectedIndexChanged(handler)<br>_Raise event method:_ raise_selectedIndexChanged()



### selectedIndexChanging

 Fires after a pane header is clicked but before the Accordion changes the selected pane. 

_Add event handler method:_ add_selectedIndexChanging(handler)<br>_Remove event handler method:_ remove_selectedIndexChanging(handler)<br>_Raise event method:_ raise_selectedIndexChanging()


