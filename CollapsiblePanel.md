


# CollapsiblePanelExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/CollapsiblePanel/CollapsiblePanel.aspx))

 An extender class which adds collapse/expand behavior to an ASP.NET Panel control. The panel that is extended can then be collapsed or expanded by the user of the page, which is handy for doing things like showing or hiding content or maximizing available space. 



## Properties

| Name | Description |
| --- | --- |
| AutoCollapse |  If true, and the panel is in its 'expanded' state, the panel will automatically collapse when the mouse pointer moves off of the panel. The default is false <br> |
| AutoExpand |  If true, and the panel is in its 'collapsed' state, the panel will automatically expand when the mouse pointer moves into the panel. The default is false <br> |
| CollapseControlID |  The server ID of the control to initiate the collapse of the target panel. The panel will collapse when this control fires its client side "onclick" event <br>_**Remarks:**_ _If this value is the same as the value for "ExpandControlID", the CollapsiblePanel will toggle when this control is clicked_ |
| Collapsed |  Signals the initial collapsed state of the control. Note this will not cause an expanded control to collapse at initialization, but rather tells the extender what the initial state of the Panel control is. The default is false <br> |
| CollapsedImage |  Image to be displayed when the Panel is collapsed and the ImageControlID is set <br> |
| CollapsedSize |  The size of the panel when it is in it's collapsed state. To avoid flicker when your page initializes, set the initial height (or width) of your Panel control to match this value, and set the Collapsed property to 'true' <br>_**Remarks:**_ _The default value is -1, which indicates that the CollapsiblePanel should initialize the CollapsedSize based on the initial size of the object_ |
| CollapsedText |  The text to display in the collapsed state. When the panel is collapsed, the internal contents (anything between the start and ending tags) of the control referenced by the TextLabelID property will be replaced with this text. This collapsed text is also used as the alternate text of the image if ImageControlID is set <br> |
| ExpandControlID |  The server ID of the control to initiate the expansion of the target panel. The panel will opening when this control fires its client side "onclick" event <br>_**Remarks:**_ _If this value is the same as the value for "CollapseControlID", the CollapsiblePanel will toggle when this control is clicked_ |
| ExpandDirection |  The dimension to use for collapsing and expanding - vertical or horizontal <br> |
| ExpandedImage |  Image to be displayed when the Panel is expanded and the ImageControlID is set <br> |
| ExpandedSize |  The size of the panel when it is in it's opened state. To avoid flicker when your page initializes, set the initial width of your Panel control to match this value, and set the Collapsed property to 'false' <br>_**Remarks:**_ _The default value is -1, which indicates that the CollapsiblePanel should initialize the ExpandedSize based on the parent div offsetheight if aligned vertically and parentdiv offsetwidth if aligned horizonatally_ |
| ExpandedText |  The text to display in the expanded state. When the panel is expanded, the internal contents (anything between the start and ending tags) of the control referenced by the TextLabelID property will be replaced with this text. This expanded text is also used as the alternate text of the image if ImageControlID is set <br> |
| ImageControlID |  The ID of an image control to display the current state of the Panel. When the collapsed state of the panel changes, the image source will be changed from the ExpandedImage to the CollapsedImage. We also use the ExpandedText and CollapsedText as the image's alternate text if they are provided <br> |
| ScrollContents |  Determines whether the contents of the panel should be scrolled or clipped if they do not fit into the expanded size. The default is false <br> |
| SuppressPostBack |  Determines whether the CollapsiblePanelBehavior should suppress the click operations of the controls referenced in CollapseControlID and/or ExpandControlID. <br>_**Remarks:**_ _By default, this value is false, except for anchor ("A") tags_ |
| TextLabelID |  The ID of a label control to display the current state of the Panel. When the collapsed state of the panel changes, the entire HTML contents (anything between the start and ending tags of the label) will be replaced with the status text <br> |


## Client properties

| Name | Description |
| --- | --- |
| [autoCollapse](#autocollapse) |  Whether to automatically collapse the target when the mouse is moved off of it <br> |
| [autoExpand](#autoexpand) |  Whether to automatically expand the target when the mouse is moved over it <br> |
| [collapseControlID](#collapsecontrolid) |  ID of the control used to collapse the target when clicked <br> |
| [collapsed](#collapsed) |  Whether or not the panel is collapsed <br> |
| [collapsedImage](#collapsedimage) |  Path to an image to show in the element specified by ImageControlID when the target is collapsed <br> |
| [collapsedSize](#collapsedsize) |  The size of the target, in pixels, when it is in the collapsed state <br> |
| [collapsedText](#collapsedtext) |  Text to show in the element specified by TextLabelID when the target is collapsed. This text is also used as the alternate text of the image if ImageControlID has been provided <br> |
| [expandControlID](#expandcontrolid) |  ID of the control used to expand the target when clicked <br> |
| [expandDirection](#expanddirection) |  Direction the panel will expand and collapse (can be either "Vertical" or "Horizontal") <br> |
| [expandedImage](#expandedimage) |  Path to an image to show in the element specified by ImageControlID when the target is expanded <br> |
| [expandedSize](#expandedsize) |  The size of the target, in pixels, when it is in the expanded state <br> |
| [expandedText](#expandedtext) |  Text to show in the element specified by TextLabelID when the target is expanded. This text is also used as the alternate text of the image if ImageControlID has been provided <br> |
| [imageControlID](#imagecontrolid) |  ID of the <img> element where an icon indicating the collapsed status of the target will be placed <br> |
| [scrollContents](#scrollcontents) |  Whether to add a scrollbar when the contents are larger than the target (the contents will be clipped if false) <br> |
| [suppressPostBack](#suppresspostback) |  Whether or not to suppress postbacks generated when the CollapseControlID or ExpandControlID elements are clicked <br> |
| [targetHeight](#targetheight) |  Wrap the height of the panel <br> |
| [targetWidth](#targetwidth) |  Wrap the width of the panel <br> |
| [textLabelID](#textlabelid) |  ID of the element where the "status text" for the target will be placed <br> |


## Client methods

| Name | Description |
| --- | --- |
| [collapsePanel(eventObj)](#collapsepaneleventobj) |  Collapse the panel. Public function that users should call if they wish to operate the collapsible panel programmatically <br> |
| [expandPanel(eventObj)](#expandpaneleventobj) |  Open the panel. Public function that users should call if they wish to operate the collapsible panel programmatically <br> |
| [togglePanel(eventObj)](#togglepaneleventobj) |  Event handler to expand or collapse the panel (based on its current state) This is the public function that should be called instead of \_toggle if you wish to programmatically open and close the collapsible panel <br> |


## Client events

| Name | Description |
| --- | --- |
| [collapseComplete](#collapsecomplete) |  Fires when collapse completes <br> |
| [collapsed](#collapsed) |  Fires when control is collapsed <br> |
| [collapsing](#collapsing) |  Fires when control is collapsing <br> |
| [expandComplete](#expandcomplete) |  Fires when expand completes <br> |
| [expanded](#expanded) |  Fires when control is expanded <br> |
| [expanding](#expanding) |  Fires when control is expanding <br> |


## Client properties

### targetHeight

 Wrap the height of the panel 

_Getter name:_ get_targetHeight()<br>_Setter name:_ set_targetHeight(value)

### targetWidth

 Wrap the width of the panel 

_Getter name:_ get_targetWidth()<br>_Setter name:_ set_targetWidth(value)

### collapsed

 Whether or not the panel is collapsed 

_Getter name:_ get_collapsed()<br>_Setter name:_ set_collapsed(value)

### collapsedSize

 The size of the target, in pixels, when it is in the collapsed state 

_Getter name:_ get_collapsedSize()<br>_Setter name:_ set_collapsedSize(value)

### expandedSize

 The size of the target, in pixels, when it is in the expanded state 

_Getter name:_ get_expandedSize()<br>_Setter name:_ set_expandedSize(value)

### collapseControlID

 ID of the control used to collapse the target when clicked 

_Getter name:_ get_collapseControlID()<br>_Setter name:_ set_collapseControlID(value)

### expandControlID

 ID of the control used to expand the target when clicked 

_Getter name:_ get_expandControlID()<br>_Setter name:_ set_expandControlID(value)

### scrollContents

 Whether to add a scrollbar when the contents are larger than the target (the contents will be clipped if false) 

_Getter name:_ get_scrollContents()<br>_Setter name:_ set_scrollContents(value)

### suppressPostBack

 Whether or not to suppress postbacks generated when the CollapseControlID or ExpandControlID elements are clicked 

_Getter name:_ get_suppressPostBack()<br>_Setter name:_ set_suppressPostBack(value)

### textLabelID

 ID of the element where the "status text" for the target will be placed 

_Getter name:_ get_textLabelID()<br>_Setter name:_ set_textLabelID(value)

### expandedText

 Text to show in the element specified by TextLabelID when the target is expanded. This text is also used as the alternate text of the image if ImageControlID has been provided 

_Getter name:_ get_expandedText()<br>_Setter name:_ set_expandedText(value)

### collapsedText

 Text to show in the element specified by TextLabelID when the target is collapsed. This text is also used as the alternate text of the image if ImageControlID has been provided 

_Getter name:_ get_collapsedText()<br>_Setter name:_ set_collapsedText(value)

### imageControlID

 ID of the <img> element where an icon indicating the collapsed status of the target will be placed 

_Getter name:_ get_imageControlID()<br>_Setter name:_ set_imageControlID(value)

### expandedImage

 Path to an image to show in the element specified by ImageControlID when the target is expanded 

_Getter name:_ get_expandedImage()<br>_Setter name:_ set_expandedImage(value)

### collapsedImage

 Path to an image to show in the element specified by ImageControlID when the target is collapsed 

_Getter name:_ get_collapsedImage()<br>_Setter name:_ set_collapsedImage(value)

### autoExpand

 Whether to automatically expand the target when the mouse is moved over it 

_Getter name:_ get_autoExpand()<br>_Setter name:_ set_autoExpand(value)

### autoCollapse

 Whether to automatically collapse the target when the mouse is moved off of it 

_Getter name:_ get_autoCollapse()<br>_Setter name:_ set_autoCollapse(value)

### expandDirection

 Direction the panel will expand and collapse (can be either "Vertical" or "Horizontal") 

_Getter name:_ get_expandDirection()<br>_Setter name:_ set_expandDirection(value)

## Client methods

### togglePanel(eventObj)

 Event handler to expand or collapse the panel (based on its current state) This is the public function that should be called instead of \_toggle if you wish to programmatically open and close the collapsible panel 

_Params:_

* **eventObj**
    * _Type:_ Object
    * _Description:_ Event info


### expandPanel(eventObj)

 Open the panel. Public function that users should call if they wish to operate the collapsible panel programmatically 

_Params:_

* **eventObj**
    * _Type:_ Object
    * _Description:_ Event info


### collapsePanel(eventObj)

 Collapse the panel. Public function that users should call if they wish to operate the collapsible panel programmatically 

_Params:_

* **eventObj**
    * _Type:_ Object
    * _Description:_ Event info


## Client events

### collapsing

 Fires when control is collapsing 

_Add event handler method:_ add_collapsing(handler)<br>_Remove event handler method:_ remove_collapsing(handler)<br>_Raise event method:_ raise_collapsing()



### collapsed

 Fires when control is collapsed 

_Add event handler method:_ add_collapsed(handler)<br>_Remove event handler method:_ remove_collapsed(handler)<br>_Raise event method:_ raise_collapsed()



### collapseComplete

 Fires when collapse completes 

_Add event handler method:_ add_collapseComplete(handler)<br>_Remove event handler method:_ remove_collapseComplete(handler)<br>_Raise event method:_ raise_collapseComplete()



### expanding

 Fires when control is expanding 

_Add event handler method:_ add_expanding(handler)<br>_Remove event handler method:_ remove_expanding(handler)<br>_Raise event method:_ raise_expanding()



### expanded

 Fires when control is expanded 

_Add event handler method:_ add_expanded(handler)<br>_Remove event handler method:_ remove_expanded(handler)<br>_Raise event method:_ raise_expanded()



### expandComplete

 Fires when expand completes 

_Add event handler method:_ add_expandComplete(handler)<br>_Remove event handler method:_ remove_expandComplete(handler)<br>_Raise event method:_ raise_expandComplete()

