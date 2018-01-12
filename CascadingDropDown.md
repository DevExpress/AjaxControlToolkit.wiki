[Demo Page](http://ajaxcontroltoolkit.devexpress.com/CascadingDropDown/CascadingDropDown.aspx)

 CascadingDropDown is an ASP.NET AJAX extender that can be attached to an ASP.NET DropDownList control to get automatic population of a set of DropDownList controls. Each time selection of one DropDownList control changes, CascadingDropDown makes a call to a specified web service to retrieve the list of values for the next DropDownList in the set. 



## Properties

| Name | Description |
| --- | --- |
| Category |  A category of this DropDownList (used when communicating with the helper web service). <br> |
| ClearSelectedItemOnParentChange |  Always clear selected item when parent value changes. <br> |
| ContextKey |  User/page specific context provided to an optional overload of the web method described by ServiceMethod/ServicePath. If the context key is used, it should have the same signature with an additional parameter named contextKey of the sting type. <br> |
| EmptyText |  Optional text for an option displayed when the list is empty. <br> |
| EmptyValue |  An optional value for an option displayed when the list is empty. <br> |
| EnableAtLoading |  Determines wether or not to disable the DropDownList control when it is waiting for data from the service, so on loading a user can use the keyboard to navigate to the drop-down control. <br> |
| LoadingText |  Optional text displayed by DropDownList when it is loading its data. <br> |
| ParentControlID |  An optional ID of the parent DropDownList (on which the content of this control is based). <br> |
| PromptText |  Optional text displayed by DropDownList a user has not yet touched. If omitted, the first dropdown item is selected. <br> |
| PromptValue |  An optional value for an option displayed by DropDownList showing PromptText. <br> |
| SelectedValue |  A selected value of the dropdown. <br> |
| ServiceMethod |  The name of a web service method. <br> |
| ServicePath |  A path to the helper web service. <br> |
| UseContextKey |  Determines whether or not the ContextKey property should be used. It will be automatically enabled if the ContextKey property is ever set (either on the client or server side). If the context key is used, it should have the same signature with an additional parameter named contextKey of the string type. <br> |
| UseHttpGet |  Determines whether or not to use the HTTP GET method for requesting data. <br> |


## Methods

| Name | Description |
| --- | --- |
| [ParseKnownCategoryValuesString(knownCategoryValues)](#parseknowncategoryvaluesstringknowncategoryvalues) |  A helper method to parse the private storage format used to communicate with known category/value pairs. <br> |
| [QuerySimpleCascadingDropDownDocument(document, documentHierarchy, knownCategoryValuesDictionary, category)](#querysimplecascadingdropdowndocumentdocument-documenthierarchy-knowncategoryvaluesdictionary-category) |  A helper method to provide simple implementation of a method to query a data set and return relevant dropdown content. <br> |
| [QuerySimpleCascadingDropDownDocument(document, documentHierarchy, knownCategoryValuesDictionary, category, inputValidationRegex)](#querysimplecascadingdropdowndocumentdocument-documenthierarchy-knowncategoryvaluesdictionary-category-inputvalidationregex) |  A helper method to provide simple implementation of a method to query a data set and return relevant dropdown content. <br> |


## Client properties

| Name | Description |
| --- | --- |
| [category](#category) |  A string containing a category of this dropdown. <br> |
| [clearSelectedItemOnParentChange](#clearselecteditemonparentchange) |  Always clear selected item when parent value changes. <br> |
| [contextKey](#contextkey) |  A string containing user or page-specific context provided to an optional overload of the Web method described by ServiceMethod or ServicePath. <br> |
| [emptyText](#emptytext) |  A string containing text for an option displayed when the list is empty. <br> |
| [emptyValue](#emptyvalue) |  A string containing a value for an option displayed when the list is empty. <br> |
| [enableAtLoading](#enableatloading) |  Determines whether or not to disable the DropDownList control when it is waiting for data from the service, so on loading a user can use the keyboard to navigate to the drop-down control. <br> |
| [loadingText](#loadingtext) |  A string containing loading text to to be displayed when getting the dropdown's values from the Web service. <br> |
| [parentControlID](#parentcontrolid) |  A string containing an ID of a parent dropdown in a hierarchy of dropdowns. <br> |
| [promptText](#prompttext) |  A string containing prompt text that is displayed as the first entry in the dropdown. <br> |
| [promptValue](#promptvalue) |  A string containing a value for an option displayed by DropDownList showing PromptText. <br> |
| [selectedValue](#selectedvalue) |  A string containing the selected value of the dropdown. <br> |
| [serviceMethod](#servicemethod) |  A string containing the name of the method to invoke on the Web service. <br> |
| [servicePath](#servicepath) |  A string containing a path of the Web service. The default is page path <br> |
| [useContextKey](#usecontextkey) |  A boolean value that determines whether or not the ContextKey property should be used. <br> |
| [useHttpGet](#usehttpget) |  Determines whether or not to use the HTTP GET method for requesting data. <br> |


## Client events

| Name | Description |
| --- | --- |
| [populated](#populated) |  Fires after the control is populated. <br> |
| [populating](#populating) |  Fires when the control is being populated. <br> |
| [selectionChanged](#selectionchanged) |  Fires when selection is changed. <br> |


## Client properties

### category

 A string containing a category of this dropdown. 

_Getter name:_ get_category()<br>_Setter name:_ set_category(value)

### clearSelectedItemOnParentChange

 Always clear selected item when parent value changes. 

_Getter name:_ get_clearSelectedItemOnParentChange()<br>_Setter name:_ set_clearSelectedItemOnParentChange(value)

### contextKey

 A string containing user or page-specific context provided to an optional overload of the Web method described by ServiceMethod or ServicePath. 

_**Remarks:**_ _If the context key is used, it should have the same signature with an additional parameter named contextKey of the string type._

_Getter name:_ get_contextKey()<br>_Setter name:_ set_contextKey(value)

### emptyText

 A string containing text for an option displayed when the list is empty. 

_Getter name:_ get_emptyText()<br>_Setter name:_ set_emptyText(value)

### emptyValue

 A string containing a value for an option displayed when the list is empty. 

_Getter name:_ get_emptyValue()<br>_Setter name:_ set_emptyValue(value)

### enableAtLoading

 Determines whether or not to disable the DropDownList control when it is waiting for data from the service, so on loading a user can use the keyboard to navigate to the drop-down control. 

_Getter name:_ get_enableAtLoading()<br>_Setter name:_ set_enableAtLoading(value)

### loadingText

 A string containing loading text to to be displayed when getting the dropdown's values from the Web service. 

_Getter name:_ get_loadingText()<br>_Setter name:_ set_loadingText(value)

### parentControlID

 A string containing an ID of a parent dropdown in a hierarchy of dropdowns. 

_Getter name:_ get_parentControlID()<br>_Setter name:_ set_parentControlID(value)

### promptText

 A string containing prompt text that is displayed as the first entry in the dropdown. 

_Getter name:_ get_promptText()<br>_Setter name:_ set_promptText(value)

### promptValue

 A string containing a value for an option displayed by DropDownList showing PromptText. 

_Getter name:_ get_promptValue()<br>_Setter name:_ set_promptValue(value)

### selectedValue

 A string containing the selected value of the dropdown. 

_Getter name:_ get_selectedValue()<br>_Setter name:_ set_selectedValue(value)

### serviceMethod

 A string containing the name of the method to invoke on the Web service. 

_Getter name:_ get_serviceMethod()<br>_Setter name:_ set_serviceMethod(value)

### servicePath

 A string containing a path of the Web service. The default is page path 

_Getter name:_ get_servicePath()<br>_Setter name:_ set_servicePath(value)

### useContextKey

 A boolean value that determines whether or not the ContextKey property should be used. 

_**Remarks:**_ _The useContextKey property will be automatically enabled if the ContextKey property is ever set either on the client or server side. If the context key is used, it should have the same signature with an additional parameter named contextKey of the string type._

_Getter name:_ get_useContextKey()<br>_Setter name:_ set_useContextKey(value)

### useHttpGet

 Determines whether or not to use the HTTP GET method for requesting data. 

_Getter name:_ get_useHttpGet()<br>_Setter name:_ set_useHttpGet(value)

## Methods

### ParseKnownCategoryValuesString(knownCategoryValues)

 A helper method to parse the private storage format used to communicate with known category/value pairs. 

_Params:_

* **knownCategoryValues**
    * _Type:_ 
    * _Description:_ Private storage format string


### QuerySimpleCascadingDropDownDocument(document, documentHierarchy, knownCategoryValuesDictionary, category)

 A helper method to provide simple implementation of a method to query a data set and return relevant dropdown content. 

_Params:_

* **document**
    * _Type:_ 
    * _Description:_ XML document containing the data set


* **documentHierarchy**
    * _Type:_ 
    * _Description:_ List of strings representing the hierarchy of the data set


* **knownCategoryValuesDictionary**
    * _Type:_ 
    * _Description:_ Known category/value pairs


* **category**
    * _Type:_ 
    * _Description:_ Category for which the drop down contents are desired


### QuerySimpleCascadingDropDownDocument(document, documentHierarchy, knownCategoryValuesDictionary, category, inputValidationRegex)

 A helper method to provide simple implementation of a method to query a data set and return relevant dropdown content. 

_Params:_

* **document**
    * _Type:_ 
    * _Description:_ XML document containing the data set


* **documentHierarchy**
    * _Type:_ 
    * _Description:_ List of strings representing the hierarchy of the data set


* **knownCategoryValuesDictionary**
    * _Type:_ 
    * _Description:_ Known category/value pairs


* **category**
    * _Type:_ 
    * _Description:_ Category for which the drop down contents are desired


* **inputValidationRegex**
    * _Type:_ 
    * _Description:_ Regular expression used to validate user input to the web service (to prevent XPath injection attacks)


## Client events

### populated

 Fires after the control is populated. 

_Add event handler method:_ add_populated(handler)<br>_Remove event handler method:_ remove_populated(handler)<br>_Raise event method:_ raise_populated()



### populating

 Fires when the control is being populated. 

_Add event handler method:_ add_populating(handler)<br>_Remove event handler method:_ remove_populating(handler)<br>_Raise event method:_ raise_populating()



### selectionChanged

 Fires when selection is changed. 

_Add event handler method:_ add_selectionChanged(handler)<br>_Remove event handler method:_ remove_selectionChanged(handler)<br>_Raise event method:_ raise_selectionChanged()


