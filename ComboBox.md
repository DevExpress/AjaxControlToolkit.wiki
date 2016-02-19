


# ComboBox ([demo](http://ajaxcontroltoolkit.devexpress.com/ComboBox/ComboBox.aspx))

 Like AutoCompleteExtender, a combo box is an ASP.NET AJAX control that combines the flexibility of the TextBox with a list of options from which users are able to choose. 



## Properties

| Name | Description |
| --- | --- |
| AutoCompleteMode |  Determines how the ComboBox automatically completes typed text. <br>_**Remarks:**_ _When Suggest is specified, the ComboBox will show a list, highlight the first matched item, and if necessary, scroll the list to show the highlighted item. If Append is specified, the ComboBox will append the remainder of the first matched item to the user-typed text and highlight the appended text. When SuggestAppend is specified, both of the above behaviors are applied. If None (the default value) is specified, the ComboBox' auto-complete behaviors are disabled._ |
| AutoPostBack |  Determines whether or not AutoPostBack should be used. <br> |
| BackColor |  A background color. <br> |
| BorderColor |  The ComboBox border color. <br> |
| BorderStyle |  The ComboBox border style. <br> |
| BorderWidth |  The ComboBox border width. <br> |
| CaseSensitive |  Specifies whether or not user-typed text matches items in the list in a case-sensitive manner. The default is false. <br> |
| DropDownStyle |  Determines whether or not a user is allowed to enter text that does not match an item in the list and if the list is always displayed. <br>_**Remarks:**_ _If "DropDownList" is specified, users are not allowed to enter text that does not match an item in the list. When "DropDown" (the default value) is specified, any text is allowed. If "Simple" is specified, any text is allowed and the list is always displayed regardless of the AutoCompleteMode property value._ |
| Enabled |  Determines whether or not the ComboBox is enabled. <br> |
| Font |  The ComboBox control font. <br> |
| ForeColor |  A foreground color. <br> |
| Height |  ComboBox height. <br> |
| ItemInsertLocation |  Determines if to "Append" or "Prepend" new items when they are inserted into the list or insert them in an "Ordinal" manner (alphabetically) based on the item Text or Value. The default is "Append" <br> |
| ListItemHoverCssClass |  When specified, replaces default styles applied to highlighted items in the list with a custom css class. <br> |
| MaxLength |  Specifies maximum length of the associated TextBox control. <br> |
| RenderMode |  Specifies whether or not the ComboBox is rendered as an Inline or Block level HTML element. The default is Inline. <br> |
| SelectedIndex |  The ComboBox selected item index. <br> |
| TabIndex |  The ComboBox tab index. <br> |
| Width |  ComboBox width. <br> |


## Methods

| Name | Description |
| --- | --- |
| [RaisePostDataChangedEvent()](#raisepostdatachangedevent) |  Raises PostDataChangeEvent. <br> |
| [RenderControl(writer)](#rendercontrolwriter) |  Renders a control. <br> |
| [ResolveControl(controlId)](#resolvecontrolcontrolid) |  Resolves a control <br> |


## Events

| Name | Description |
| --- | --- |
| ItemInserted |  Fires when an item is inserted. <br> |
| ItemInserting |  Fires on inserting an item. <br> |


## Client properties

| Name | Description |
| --- | --- |
| [autoCompleteMode](#autocompletemode) |  Determines how the ComboBox automatically completes typed text. <br> |
| [autoPostBack](#autopostback) |  Determined whether or not to use AutoPostBack. <br> |
| [buttonControl](#buttoncontrol) |  A Button control. <br> |
| [caseSensitive](#casesensitive) |  Specifies whether user-typed text matches items in the list in a case-sensitive manner. The default is false. <br> |
| [comboTableControl](#combotablecontrol) |  A ComboBox table control. <br> |
| [dropDownStyle](#dropdownstyle) |  Determines whether or not a user is allowed to enter text that does not match an item in the list and if the list is always displayed. <br> |
| [hiddenFieldControl](#hiddenfieldcontrol) |  A hidden field control. <br> |
| [listItemHoverCssClass](#listitemhovercssclass) |  When specified, replaces the default styles applied to highlighted items in the list with a custom css class. <br> |
| [optionListControl](#optionlistcontrol) |  An OptionList control. <br> |
| [selectedIndex](#selectedindex) |  The ComboBox selected item index. <br> |
| [textBoxControl](#textboxcontrol) |  A TextBox control. <br> |


## Client events

| Name | Description |
| --- | --- |
| [selectedIndexChanged](#selectedindexchanged) |  An event handler rised when selected index changed <br> |


## Client properties

### comboTableControl

 A ComboBox table control. 

_Getter name:_ get_comboTableControl()<br>_Setter name:_ set_comboTableControl(value)

### textBoxControl

 A TextBox control. 

_Getter name:_ get_textBoxControl()<br>_Setter name:_ set_textBoxControl(value)

### buttonControl

 A Button control. 

_Getter name:_ get_buttonControl()<br>_Setter name:_ set_buttonControl(value)

### optionListControl

 An OptionList control. 

_Getter name:_ get_optionListControl()<br>_Setter name:_ set_optionListControl(value)

### hiddenFieldControl

 A hidden field control. 

_Getter name:_ get_hiddenFieldControl()<br>_Setter name:_ set_hiddenFieldControl(value)

### selectedIndex

 The ComboBox selected item index. 

_Getter name:_ get_selectedIndex()<br>_Setter name:_ set_selectedIndex(value)

### autoPostBack

 Determined whether or not to use AutoPostBack. 

_Getter name:_ get_autoPostBack()<br>_Setter name:_ set_autoPostBack(value)

### autoCompleteMode

 Determines how the ComboBox automatically completes typed text. 

_**Remarks:**_ _When "Suggest" is specified, the ComboBox will show the list, highlight the first matched item, and if necessary, scroll the list to show the highlighted item. If "Append" is specified, the ComboBox will append the remainder of the first matched item to the user-typed text and highlight the appended text. When "SuggestAppend" is specified, both of the above behaviors are applied. If "None" (the default value) is specified, the ComboBox's auto-complete behaviors are disabled._

_Getter name:_ get_autoCompleteMode()<br>_Setter name:_ set_autoCompleteMode(value)

### dropDownStyle

 Determines whether or not a user is allowed to enter text that does not match an item in the list and if the list is always displayed. 

_**Remarks:**_ _If "DropDownList" is specified, users are not allowed to enter text that does not match an item in the list. When "DropDown" (the default value) is specified, any text is allowed. If "Simple" is specified, any text is allowed and the list is always displayed regardless of the AutoCompleteMode property value._

_Getter name:_ get_dropDownStyle()<br>_Setter name:_ set_dropDownStyle(value)

### caseSensitive

 Specifies whether user-typed text matches items in the list in a case-sensitive manner. The default is false. 

_Getter name:_ get_caseSensitive()<br>_Setter name:_ set_caseSensitive(value)

### listItemHoverCssClass

 When specified, replaces the default styles applied to highlighted items in the list with a custom css class. 

_Getter name:_ get_listItemHoverCssClass()<br>_Setter name:_ set_listItemHoverCssClass(value)

## Methods

### RaisePostDataChangedEvent()

 Raises PostDataChangeEvent. 

### RenderControl(writer)

 Renders a control. 

_Params:_

* **writer**
    * _Type:_ 
    * _Description:_ HTML text writer


### ResolveControl(controlId)

 Resolves a control 

_Params:_

* **controlId**
    * _Type:_ 
    * _Description:_ ID of the control


## Client events

### selectedIndexChanged

 An event handler rised when selected index changed 

_Add event handler method:_ add_selectedIndexChanged(handler)<br>_Remove event handler method:_ remove_selectedIndexChanged(handler)<br>_Raise event method:_ raise_selectedIndexChanged()

