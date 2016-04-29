

# MaskedEditExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/MaskedEdit/MaskedEdit.aspx))

 MaskedEdit is an ASP.NET AJAX extender that attaches to the TextBox control to restrict what text that can be entered. MaskedEdit applies a mask to the input that permits only certain types of characters/text to be entered. The supported data formats are: Number, Date, Time, and DateTime. 

 MaskedEdit uses culture settings specified in the CultureName property. If none of these settings is specified, the culture setting will be the same as the page: English (United States). 

## Properties

| Name | Description |
| --- | --- |
| AcceptAMPM |  Determines whether or not AM/PM is accepted on time. The default value is false <br> |
| AcceptNegative |  Set to True if the negative sign (-) is allowed <br>_**Remarks:**_ _Possible values: None - Do not show the negative sign Left- Show the negative sign on the left of the mask Right - Show the negative sign on the right of the mask_ |
| AutoComplete |  Set to True to automatically fill in empty mask characters not specified by a user <br>_**Remarks:**_ _MaskType=Number - Empty mask characters will be filled with zeros MaskType=Time - Empty mask characters will be filled with the current time MaskType=Date - Empty mask characters will be filled with the current date MaskType=DateTime - Empty mask characters will be filled with the current date/time_ |
| AutoCompleteValue |  A Default character to use when AutoComplete is enabled <br> |
| Century |  A default century used when a date mask only has two digits for the year <br> |
| ClearMaskOnLostFocus |  Set to True to remove a mask when the TextBox loses focus <br> |
| ClearTextOnInvalid |  Set to True to clear the TextBox when invalid text is entered <br> |
| ClipboardEnabled |  Set to True to allow the copy/paste operation with the clipboard <br> |
| ClipboardText |  Prompt text to use when the clipboard paste is performed <br> |
| CultureAMPMPlaceholder |  Culture override <br> |
| CultureCurrencySymbolPlaceholder |  Culture override <br> |
| CultureDateFormat |  Culture override <br> |
| CultureDatePlaceholder |  Culture override <br> |
| CultureDecimalPlaceholder |  Culture override <br> |
| CultureName |  The name of a culture to use (overrides the default page culture) <br> |
| CultureThousandsPlaceholder |  Culture override <br> |
| CultureTimePlaceholder |  Culture override <br> |
| DisplayMoney |  Specifies how the currency symbol is displayed <br>_**Remarks:**_ _Possible values: None - Do not show the currency symbol Left - Show the currency symbol on the left of the mask Right - Show the currency symbol on the right of the mask_ |
| ErrorTooltipCssClass |  A CSS class for the tooltip message <br> |
| ErrorTooltipEnabled |  Set to True to show a tooltip message when the mouse hovers over an invalid TextBox <br> |
| Filtered |  Valid characters for mask type C (case-sensitive) <br> |
| InputDirection |  Text input direction <br>_**Remarks:**_ _Possible values: LeftToRight - Left to Right RightToLeft - Right to left_ |
| Mask |  A mask to be applied to the target TextBox <br> |
| MaskType |  A type of validation to perform <br>_**Remarks:**_ _Possible values: None - No validation Number - Number validation Date - Date validation Time - Time validation DateTime - Date and time validation_ |
| MessageValidatorTip |  A message displayed when editing in the TextBox <br> |
| OnBlurCssNegative |  A CSS class used when the TextBox loses focus with a negative value <br> |
| OnFocusCssClass |  A CSS class used when the TextBox receives focus <br> |
| OnFocusCssNegative |  A CSS class used when the TextBox gets focus with a negative value <br> |
| OnInvalidCssClass |  A CSS class used when the text is not valid <br> |
| PromptCharacter |  Prompt character <br> |
| UserDateFormat |  A custom date format <br> |
| UserTimeFormat |  A custom time format <br> |


## Client properties

| Name | Description |
| --- | --- |
| [acceptAMPM](#acceptampm) |  Whether or not AM/PM is accepted on times. The default value is false <br> |
| [acceptNegative](#acceptnegative) |  True if the negative sign (-) is allowed <br> |
| [autoComplete](#autocomplete) |  True to automatically fill in empty mask characters not specified by the user <br> |
| [autoCompleteValue](#autocompletevalue) |  Default character to use when AutoComplete is enabled <br> |
| [century](#century) |  Default century used when a date mask only has two digits for the year <br> |
| [clearMaskOnLostFocus](#clearmaskonlostfocus) |  True to remove the mask when the TextBox loses focus <br> |
| [clearTextOnInvalid](#cleartextoninvalid) |  True to clear the TextBox when invalid text is entered <br> |
| [clipboardEnabled](#clipboardenabled) |  True to allow copy/paste with the clipboard <br> |
| [clipboardText](#clipboardtext) |  Prompt text to use when a clipboard paste is performed <br> |
| [cultureAMPMPlaceholder](#cultureampmplaceholder) |  Culture override <br> |
| [cultureCurrencySymbolPlaceholder](#culturecurrencysymbolplaceholder) |  Culture override <br> |
| [cultureDateFormat](#culturedateformat) |  Culture override <br> |
| [cultureDatePlaceholder](#culturedateplaceholder) |  Culture override <br> |
| [cultureDecimalPlaceholder](#culturedecimalplaceholder) |  Culture override <br> |
| [cultureName](#culturename) |  Name of culture to use (overrides the default page culture) <br> |
| [cultureThousandsPlaceholder](#culturethousandsplaceholder) |  Culture override <br> |
| [cutlureTimePlaceholder](#cutluretimeplaceholder) |  Culture override <br> |
| [displayMoney](#displaymoney) |  Specifies how the currency symbol is displayed <br> |
| [errorTooltipCssClass](#errortooltipcssclass) |  CSS class for the tooltip message <br> |
| [errorTooltipEnabled](#errortooltipenabled) |  True to show a tooltip message when the mouse hovers over an invalid TextBox <br> |
| [filtered](#filtered) |  Valid characters for mask type "C" (case-sensitive) <br> |
| [inputDirection](#inputdirection) |  Text input direction <br> |
| [mask](#mask) |  Mask to be applied to target TextBox <br> |
| [maskType](#masktype) |  Type of validation to perform <br> |
| [messageValidatorTip](#messagevalidatortip) |  Message displayed when editing in TextBox <br> |
| [onBlurCssNegative](#onblurcssnegative) |  CSS class used when the TextBox loses focus with a negative value <br> |
| [onFocusCssClass](#onfocuscssclass) |  CSS class used when the TextBox receives focus <br> |
| [onFocusCssNegative](#onfocuscssnegative) |  CSS class used when the TextBox gets focus with a negative value <br> |
| [onInvalidCssClass](#oninvalidcssclass) |  CSS class used when the text is not valid <br> |
| [promptCharacter](#promptcharacter) |  Prompt character <br> |
| [userDateFormat](#userdateformat) |  Custom date format <br> |
| [userTimeFormat](#usertimeformat) |  Custom time format <br> |


## Client methods

| Name | Description |
| --- | --- |
| [addCssClassMaskedEdit(cssClass)](#addcssclassmaskededitcssclass) |  Sets the CSS class from MaskedEdit <br> |
| [getCultureFirstLetterAM()](#getculturefirstletteram) |  Returns culture's first AM letter <br> |
| [getCultureFirstLetterPM()](#getculturefirstletterpm) |  Returns culture's first PM letter <br> |
| [getCultureFirstLettersAMPM()](#getculturefirstlettersampm) |  Returns culture's first AMPM letters <br> |
| [insertAMPM(value)](#insertampmvalue) |  Inserts AM/PM symbol <br> |
| [insertSignal(value)](#insertsignalvalue) |  Inserts symbol negative <br> |
| [setSelectionRange(selectionStart, selectionEnd)](#setselectionrangeselectionstart-selectionend) |  Sets Cursor at position in TextBox <br> |
| [showTooltipMessage(visible)](#showtooltipmessagevisible) |  Shows or hides the message tip <br> |


## Client properties

### mask

 Mask to be applied to target TextBox 

_Getter name:_ get_mask()<br>_Setter name:_ set_mask(value)

### filtered

 Valid characters for mask type "C" (case-sensitive) 

_Getter name:_ get_filtered()<br>_Setter name:_ set_filtered(value)

### inputDirection

 Text input direction 

_**Remarks:**_ _Possible values: LeftToRight - Left to Right RightToLeft - Right to left_

_Getter name:_ get_inputDirection()<br>_Setter name:_ set_inputDirection(value)

### promptCharacter

 Prompt character 

_Getter name:_ get_promptCharacter()<br>_Setter name:_ set_promptCharacter(value)

### onFocusCssClass

 CSS class used when the TextBox receives focus 

_Getter name:_ get_onFocusCssClass()<br>_Setter name:_ set_onFocusCssClass(value)

### onInvalidCssClass

 CSS class used when the text is not valid 

_Getter name:_ get_onInvalidCssClass()<br>_Setter name:_ set_onInvalidCssClass(value)

### cultureName

 Name of culture to use (overrides the default page culture) 

_Getter name:_ get_cultureName()<br>_Setter name:_ set_cultureName(value)

### cultureDatePlaceholder

 Culture override 

_Getter name:_ get_cultureDatePlaceholder()<br>_Setter name:_ set_cultureDatePlaceholder(value)

### cutlureTimePlaceholder

 Culture override 

_Getter name:_ get_cultureTimePlaceholder()<br>_Setter name:_ set_cultureTimePlaceholder(value)

### cultureDecimalPlaceholder

 Culture override 

_Getter name:_ get_cultureDecimalPlaceholder()<br>_Setter name:_ set_cultureDecimalPlaceholder(value)

### cultureThousandsPlaceholder

 Culture override 

_Getter name:_ get_cultureThousandsPlaceholder()<br>_Setter name:_ set_cultureThousandsPlaceholder(value)

### cultureDateFormat

 Culture override 

_Getter name:_ get_cultureDateFormat()<br>_Setter name:_ set_cultureDateFormat(value)

### cultureCurrencySymbolPlaceholder

 Culture override 

_Getter name:_ get_cultureCurrencySymbolPlaceholder()<br>_Setter name:_ set_cultureCurrencySymbolPlaceholder(value)

### cultureAMPMPlaceholder

 Culture override 

_Getter name:_ get_cultureAMPMPlaceholder()<br>_Setter name:_ set_cultureAMPMPlaceholder(value)

### clearMaskOnLostFocus

 True to remove the mask when the TextBox loses focus 

_Getter name:_ get_clearMaskOnLostFocus()<br>_Setter name:_ set_clearMaskOnLostFocus(value)

### messageValidatorTip

 Message displayed when editing in TextBox 

_Getter name:_ get_messageValidatorTip()<br>_Setter name:_ set_messageValidatorTip(value)

### acceptAMPM

 Whether or not AM/PM is accepted on times. The default value is false 

_Getter name:_ get_acceptAMPM()<br>_Setter name:_ set_acceptAMPM(value)

### acceptNegative

 True if the negative sign (-) is allowed 

_**Remarks:**_ _Possible values: None - Do not show the negative sign Left - Show the negative sign on the left of the mask Right - Show the negative sign on the right of the mask_

_Getter name:_ get_acceptNegative()<br>_Setter name:_ set_acceptNegative(value)

### displayMoney

 Specifies how the currency symbol is displayed 

_**Remarks:**_ _Possible values: None - Do not show the currency symbol Left - Show the currency symbol on the left of the mask Right - Show the currency symbol on the right of the mask_

_Getter name:_ get_displayMoney()<br>_Setter name:_ set_displayMoney(value)

### onFocusCssNegative

 CSS class used when the TextBox gets focus with a negative value 

_Getter name:_ get_onFocusCssNegative()<br>_Setter name:_ set_onFocusCssNegative(value)

### onBlurCssNegative

 CSS class used when the TextBox loses focus with a negative value 

_Getter name:_ get_onBlurCssNegative()<br>_Setter name:_ set_onBlurCssNegative(value)

### century

 Default century used when a date mask only has two digits for the year 

_Getter name:_ get_century()<br>_Setter name:_ set_century(value)

### autoComplete

 True to automatically fill in empty mask characters not specified by the user 

_**Remarks:**_ _MaskType=Number - Empty mask characters will be filled with zeros MaskType=Time - Empty mask characters will be filled with the current time MaskType=Date - Empty mask characters will be filled with the current date MaskType=DateTime - Empty mask characters will be filled with the current date/time_

_Getter name:_ get_autoComplete()<br>_Setter name:_ set_autoComplete(value)

### autoCompleteValue

 Default character to use when AutoComplete is enabled 

_Getter name:_ get_autoCompleteValue()<br>_Setter name:_ set_autoCompleteValue(value)

### maskType

 Type of validation to perform 

_**Remarks:**_ _Possible values: None - No validation Number - Number validation Date - Date validation Time - Time validation DateTime - Date and time validation_

_Getter name:_ get_maskType()<br>_Setter name:_ set_maskType(value)

### clearTextOnInvalid

 True to clear the TextBox when invalid text is entered 

_Getter name:_ get_clearTextOnInvalid()<br>_Setter name:_ set_clearTextOnInvalid(value)

### clipboardText

 Prompt text to use when a clipboard paste is performed 

_Getter name:_ get_clipboardText()<br>_Setter name:_ set_clipboardText(value)

### clipboardEnabled

 True to allow copy/paste with the clipboard 

_Getter name:_ get_clipboardEnabled()<br>_Setter name:_ set_clipboardEnabled(value)

### errorTooltipEnabled

 True to show a tooltip message when the mouse hovers over an invalid TextBox 

_Getter name:_ get_errorTooltipEnabled()<br>_Setter name:_ set_errorTooltipEnabled(value)

### errorTooltipCssClass

 CSS class for the tooltip message 

_Getter name:_ get_errorTooltipCssClass()<br>_Setter name:_ set_errorTooltipCssClass(value)

### userDateFormat

 Custom date format 

_Getter name:_ get_userDateFormat()<br>_Setter name:_ set_userDateFormat(value)

### userTimeFormat

 Custom time format 

_Getter name:_ get_userTimeFormat()<br>_Setter name:_ set_userTimeFormat(value)

## Client methods

### addCssClassMaskedEdit(cssClass)

 Sets the CSS class from MaskedEdit 

_Params:_

* **cssClass**
    * _Type:_ String
    * _Description:_ CSS class to add


### showTooltipMessage(visible)

 Shows or hides the message tip 

_Params:_

* **visible**
    * _Type:_ Boolean
    * _Description:_ Indicates whether or not to show or hide the message tip


### insertAMPM(value)

 Inserts AM/PM symbol 

_Params:_

* **value**
    * _Type:_ String
    * _Description:_ Value to insert


### insertSignal(value)

 Inserts symbol negative 

_Params:_

* **value**
    * _Type:_ String
    * _Description:_ Value to insert


### setSelectionRange(selectionStart, selectionEnd)

 Sets Cursor at position in TextBox 

_Params:_

* **selectionStart**
    * _Type:_ Number
    * _Description:_ Selection start index


* **selectionEnd**
    * _Type:_ Number
    * _Description:_ Selection end index


### getCultureFirstLettersAMPM()

 Returns culture's first AMPM letters 

### getCultureFirstLetterAM()

 Returns culture's first AM letter 

### getCultureFirstLetterPM()

 Returns culture's first PM letter 