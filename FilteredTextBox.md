


# FilteredTextBoxExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/FilteredTextBox/FilteredTextBox.aspx))

 FFilteredTextBox is an extender that either allows users to enter only characters that you define into a text box or prevents users from entering specified characters. 

 Note that as the extender relies on JavaScript, you should never assume that data that is sent to the server consists only of allowed characters. Always perform server-side validation check on data that is sent from the client. 

## Properties

| Name | Description |
| --- | --- |
| FilterInterval |  An integer that specifies an interval in milliseconds, in which the field's content is filtered. <br>_**Remarks:**_ _The default is 250_ |
| FilterMode |  A filter mode to apply. Supported values are ValidChars and InvalidChars. If the property is set to InvalidChars, FilterType must be set to Custom. ValidChars is default. <br>_**Remarks:**_ _If the property is set to ValidChars, FilterType must be set to Custom._ |
| FilterType |  A filter type to apply that is specified as a comma-separated combination of the following values: Numbers, LowercaseLetters, UppercaseLetters, and Custom. Custom is default. <br>_**Remarks:**_ _If Custom is specified, the ValidChars property will be used in addition to other settings, such as Numbers._ |
| InvalidChars |  A string that consists of all characters that are considered invalid for the text box when the field type is Custom. <br>_**Remarks:**_ _If the field type is not Custom, this property value is ignored._ |
| ValidChars |  A string that consists of all characters that are considered valid for the text box when the field type is Custom. <br>_**Remarks:**_ _If the field type is not Custom, this property value is ignored._ |


## Client properties

| Name | Description |
| --- | --- |
| [filterInterval](#filterinterval) |  An interval in milliseconds, in which the field's content is filtered. <br> |
| [filterMode](#filtermode) |  The Sys.Extended.UI.FilterModes object that specifies the mode to apply to a FilterTextBox instance. <br> |
| [filterType](#filtertype) |  The Sys.Extended.UI.FilterTypes object to apply to a FilterTextBox instance. <br> |
| [invalidChars](#invalidchars) |  A string that consists of all characters that are considered invalid for the text box when the field type is Custom. <br> |
| [validChars](#validchars) |  A string that consists of all characters that are considered valid for the text box when the field type is Custom. <br> |


## Client events

| Name | Description |
| --- | --- |
| [filtered](#filtered) |  Fires when the TextBox is filtered. <br> |
| [processKey](#processkey) |  Fires when a key is processed. <br> |


## Client properties

### validChars

 A string that consists of all characters that are considered valid for the text box when the field type is Custom. 

_**Remarks:**_ _If the field type is not Custom, this property value is ignored._

_Getter name:_ get_validChars()<br>_Setter name:_ set_validChars(value)

### invalidChars

 A string that consists of all characters that are considered invalid for the text box when the field type is Custom. 

_**Remarks:**_ _If the field type is not Custom, this property value is ignored._

_Getter name:_ get_invalidChars()<br>_Setter name:_ set_invalidChars(value)

### filterType

 The Sys.Extended.UI.FilterTypes object to apply to a FilterTextBox instance. 

_**Remarks:**_ _The filter type to apply can be a comma-separated combination of the following values: Numbers, LowercaseLetters, UppercaseLetters, and Custom. If Custom is specified, the ValidChars property will be used in addition to other settings, such as Numbers._

_Getter name:_ get_filterType()<br>_Setter name:_ set_filterType(value)

### filterMode

 The Sys.Extended.UI.FilterModes object that specifies the mode to apply to a FilterTextBox instance. 

_**Remarks:**_ _Supported values are ValidChars and InvalidChars._

_Getter name:_ get_filterMode()<br>_Setter name:_ set_filterMode(value)

### filterInterval

 An interval in milliseconds, in which the field's content is filtered. 

_Getter name:_ get_filterInterval()<br>_Setter name:_ set_filterInterval(value)

## Client events

### processKey

 Fires when a key is processed. 

_Add event handler method:_ add_processKey(handler)<br>_Remove event handler method:_ remove_processKey(handler)<br>_Raise event method:_ raise_processKey()



### filtered

 Fires when the TextBox is filtered. 

_Add event handler method:_ add_filtered(handler)<br>_Remove event handler method:_ remove_filtered(handler)<br>_Raise event method:_ raise_filtered()

