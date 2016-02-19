


# NumericUpDownExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/NumericUpDown/NumericUpDown.aspx))

 NumericUpDown is an ASP.NET AJAX extender that can be attached to an ASP.NET TextBox control to add the up and down buttons that increment and decrement a value in the TextBox. The increment and decrement actions can be simple +1/-1 arithmetic, cycle through the provided list of values (like months of the year), or call a Web Service to determine the next value. Page authors can also provide custom images to be used instead of the default up/down button graphics. 



## Properties

| Name | Description |
| --- | --- |
| Maximum |  The maximum value allowed by the extender <br> |
| Minimum |  The minimum value allowed by the extender <br>_**Remarks:**_ _Currently, it does not prevent out-of-range values from being entered into the textbox even if Minimum or Maximum values are specified on the extender, but the use of the up/down buttons should bring a value into the allowed range on a click_ |
| RefValues |  A list of strings separated by semicolons (;) to be used as an enumeration by NumericUpDown <br> |
| ServiceDownMethod |  A Web service method that returns data used to get the previous value or the name of a method declared on the page which is decorated with the WebMethodAttribute <br>_**Remarks:**_ _The signature of this method must match the following: [System.Web.Services.WebMethod] [System.Web.Script.Services.ScriptMethod] public int NextValue(int current, string tag) { ... }_ |
| ServiceDownPath |  A path to a web service that returns data used to get the previous value <br>_**Remarks:**_ _This property should be left null if ServiceUpMethod or ServiceDownMethod refers to a page method. The Web service should be decorated with the System.Web.Script.Services.ScriptService attribute_ |
| ServiceUpMethod |  A Web service method that returns data used to get the next value or the name of a method declared on the page that is decorated with the WebMethodAttribute <br>_**Remarks:**_ _The signature of this method must match the following: [System.Web.Services.WebMethod] [System.Web.Script.Services.ScriptMethod] public int NextValue(int current, string tag) { ... }_ |
| ServiceUpPath |  A path to a web service that returns data used to get the next value <br>_**Remarks:**_ _This property should be left null if ServiceUpMethod or ServiceDownMethod references a page method. The Web service should be decorated with the System.Web.Script.Services.ScriptService attribute_ |
| Step |  A step used for simple numeric incrementing and decrementing. The default value is 1 <br> |
| Tag |  A custom parameter to pass to the Web Service <br> |
| TargetButtonDownID |  A reference to a custom Down button <br> |
| TargetButtonUpID |  A reference to a custom Up button <br> |
| Width |  Combined size of the TextBox and Up/Down buttons. The minimum value 25 <br>_**Remarks:**_ _This property is not used if you provide custom buttons_ |


## Client properties

| Name | Description |
| --- | --- |
| [maximum](#maximum) |  The maximum value allowed by the extender <br> |
| [minimum](#minimum) |  The minimum value allowed by the extender <br> |
| [refValues](#refvalues) |  A list of strings separated by semicolons (;) to be used as an enumeration by NumericUpDown <br> |
| [serviceDownMethod](#servicedownmethod) |  A name of the method to call on the Web service (or the name of the PageMethod) to get the previous value <br> |
| [serviceDownPath](#servicedownpath) |  A path to a Web service that returns data used to get the previous value <br> |
| [serviceUpMethod](#serviceupmethod) |  A name of the method to call on the Web service (or the name of the PageMethod) to get the next value <br> |
| [serviceUpPath](#serviceuppath) |  A path to a web service that returns data used to get the next value <br> |
| [step](#step) |  A step used for simple numeric incrementing and decrementing. The default value is 1 <br> |
| [tag](#tag) |  Custom parameter to pass to the Web Service <br> |
| [targetButtonDownID](#targetbuttondownid) |  A reference to a custom Down button <br> |
| [targetButtonUpID](#targetbuttonupid) |  A reference to a custom Up button <br> |
| [width](#width) |  Combined size of the TextBox and Up/Down buttons. Minimum value 25 <br> |


## Client methods

| Name | Description |
| --- | --- |
| [readValue()](#readvalue) |  Reads a value of the associated textbox <br> |
| [setCurrentToTextBox(value)](#setcurrenttotextboxvalue) |  Sets a value of the associated textbox <br> |


## Client events

| Name | Description |
| --- | --- |
| [currentChanged](#currentchanged) |  Fires when the current textbox value changes <br> |


## Client properties

### width

 Combined size of the TextBox and Up/Down buttons. Minimum value 25 

_**Remarks:**_ _This property is not used if you provide custom buttons_

_Getter name:_ get_width()<br>_Setter name:_ set_width(value)

### tag

 Custom parameter to pass to the Web Service 

_Getter name:_ get_tag()<br>_Setter name:_ set_tag(value)

### targetButtonUpID

 A reference to a custom Up button 

_Getter name:_ get_targetButtonUpID()<br>_Setter name:_ set_targetButtonUpID(value)

### targetButtonDownID

 A reference to a custom Down button 

_Getter name:_ get_targetButtonDownID()<br>_Setter name:_ set_targetButtonDownID(value)

### serviceUpPath

 A path to a web service that returns data used to get the next value 

_**Remarks:**_ _If the ServiceUpPath property is empty, the PageMethod will be used instead of the Web service_

_Getter name:_ get_serviceUpPath()<br>_Setter name:_ set_serviceUpPath(value)

### serviceUpMethod

 A name of the method to call on the Web service (or the name of the PageMethod) to get the next value 

_Getter name:_ get_serviceUpMethod()<br>_Setter name:_ set_serviceUpMethod(value)

### serviceDownPath

 A path to a Web service that returns data used to get the previous value 

_**Remarks:**_ _If the ServiceDownPath property is empty, the PageMethod will be used instead of the Web service_

_Getter name:_ get_serviceDownPath()<br>_Setter name:_ set_serviceDownPath(value)

### serviceDownMethod

 A name of the method to call on the Web service (or the name of the PageMethod) to get the previous value 

_Getter name:_ get_serviceDownMethod()<br>_Setter name:_ set_serviceDownMethod(value)

### refValues

 A list of strings separated by semicolons (;) to be used as an enumeration by NumericUpDown 

_Getter name:_ get_refValues()<br>_Setter name:_ set_refValues(value)

### step

 A step used for simple numeric incrementing and decrementing. The default value is 1 

_Getter name:_ get_step()<br>_Setter name:_ set_step(value)

### minimum

 The minimum value allowed by the extender 

_**Remarks:**_ _Currently, it does not prevent out of range values from being entered into the textbox even if Minimum or Maximum are specified on the extender, but using the up/down buttons should bring the value into the allowed range when clicked_

_Getter name:_ get_minimum()<br>_Setter name:_ set_minimum(value)

### maximum

 The maximum value allowed by the extender 

_Getter name:_ get_maximum()<br>_Setter name:_ set_maximum(value)

## Client methods

### readValue()

 Reads a value of the associated textbox 

### setCurrentToTextBox(value)

 Sets a value of the associated textbox 

_Params:_

* **value**
    * _Type:_ String
    * _Description:_ Value to set


## Client events

### currentChanged

 Fires when the current textbox value changes 

_Add event handler method:_ add_currentChanged(handler)<br>_Remove event handler method:_ remove_currentChanged(handler)<br>_Raise event method:_ raise_currentChanged()

