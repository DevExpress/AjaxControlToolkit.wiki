


# PasswordStrength ([demo](http://ajaxcontroltoolkit.devexpress.com/PasswordStrength/PasswordStrength.aspx))

 PasswordStrength is an ASP.NET AJAX extender that can be attached to an ASP.NET TextBox control used for the entry of passwords. The PasswordStrength extender shows the strength of the password in the TextBox and updates itself as a user types the password. 



## Properties

| Name | Description |
| --- | --- |
| BarBorderCssClass |  A CSS class applied to the bar indicator's border when StrengthIndicatorType=BarIndicator <br> |
| BarIndicatorCssClass |  A CSS class applied to the bar indicator's inner bar when StrengthIndicatorType=BarIndicator <br> |
| CalculationWeightings |  A list of semi-colon separated numeric values used to determine the weight of password strength's characteristic. <br>_**Remarks:**_ _There must be 4 values specified which must total 100. The default weighting values are defined as 50;15;15;20. This corresponds to password length is 50% of the strength calculation, Numeric criteria is 15% of strength calculation, casing criteria is 15% of calculation, and symbol criteria is 20% of calculation. So the format is 'A;B;C;D' where A = length weighting, B = numeric weighting, C = casing weighting, D = symbol weighting._ |
| DisplayPosition |  Positioning of the strength indicator relative to the target control <br> |
| HelpHandleCssClass |  A CSS class applied to the help element used to display a dialog box describing password requirements <br>_**Remarks:**_ _This is used so that the user can click on this image and get a display on what is required to make the password strong according to the current properties_ |
| HelpHandlePosition |  Positioning of the help handle element relative to the target control <br> |
| HelpStatusLabelID |  Control ID of the label used to display help text <br> |
| MinimumLowerCaseCharacters |  A minimum number of lowercase characters required when requiring mixed case characters as part of your password strength considerations <br>_**Remarks:**_ _Only in effect if RequiresUpperAndLowerCaseCharacters property is true. The default value is 0 which means this property is not in effect and there is no minimum limit._ |
| MinimumNumericCharacters |  Minimum number of numeric characters <br>_**Remarks:**_ _If there are less than this property, then the password is not considered strong. If there are equal to or more than this value, then this will contribute 15% to the overall password strength percentage value._ |
| MinimumSymbolCharacters |  Minimum number of symbol characters (ex. $ ^ \*) <br>_**Remarks:**_ _If there are less than this property, then the password is not considered strong. If there are equal to or more than this value, then this will contribute 15% to the overall password strength percentage value._ |
| MinimumUpperCaseCharacters |  Minimum number of uppercase characters required when requiring mixed case characters as part of your password strength considerations. <br>_**Remarks:**_ _Only in effect if RequiresUpperAndLowerCaseCharacters property is true. The default value is 0 which means this property is not in effect and there is no minimum limit._ |
| PreferredPasswordLength |  Preferred length of the password <br>_**Remarks:**_ _Passwords could be less than this amount but wont reach the 100% calculation if less than this count. This is used to calculate 50% of the percentage strength of the password Ideally, a password should be 20 characters in length to be a strong password._ |
| PrefixText |  Text prefixed to the display text when StrengthIndicatorType=Text <br> |
| RequiresUpperAndLowerCaseCharacters |  Specifies whether mixed case characters are required <br>_**Remarks:**_ _Determines if mixed case passwords are required to be considered strong. If true, then there must be at least one occurrence of mixed case (upper and lower) letters in the password to be considered strong. If there is, this will contribute 20% to the overall password strength percentage value._ |
| StrengthIndicatorType |  Strength indicator type (Text or BarIndicator) <br>_**Remarks:**_ _BarIndicator - progress bar indicating password strength Text - low, medium, high or excellent_ |
| StrengthStyles |  List of semi-colon separated CSS classes that are used depending on the password's strength. <br>_**Remarks:**_ _This property will override the BarIndicatorCssClass / TextIndicatorCssClass property if present. The BarIndicatorCssClass / TextIndicatorCssClass property differs in that it attributes one CSS style to the BarIndicator or Text Strength indicator (depending on which type is chosen) regardless of password strength. This property will cause the style to change based on the password strength and also to the number of styles specified in this property. For example, if 2 styles are defined like StrengthStyles="style1;style2" then style1 is applied when the password strength is less than 50%, and style2 is applied when password strength is >= 50%. This property can have up to 10 styles._ |
| TextCssClass |  CSS class applied to the text display when StrengthIndicatorType=Text <br> |
| TextStrengthDescriptions |  List of semi-colon separated descriptions used when StrengthIndicatorType=Text (Minimum of 2, maximum of 10; order is weakest to strongest) <br>_**Remarks:**_ _Example: None;Weak;Medium;Strong;Excellent_ |
| TextStrengthDescriptionStyles |  A semi-colon delimited string that specifies the styles applicable to each string descriptions for the password strength when using a textual display <br>_**Remarks:**_ _Deprecated. Use StrengthStyles instead_ |


## Client properties

| Name | Description |
| --- | --- |
| [barBorderCssClass](#barbordercssclass) |  CSS class applied to the bar indicator's border when StrengthIndicatorType=BarIndicator <br> |
| [barIndicatorCssClass](#barindicatorcssclass) |  CSS class applied to the bar indicator's inner bar when StrengthIndicatorType=BarIndicator <br> |
| [calculationWeightings](#calculationweightings) |  List of semi-colon separated numeric values used to determine the weighting of a strength characteristic. <br> |
| [displayPosition](#displayposition) |  Positioning of the strength indicator relative to the target control <br> |
| [helpHandleCssClass](#helphandlecssclass) |  CSS class applied to the help element used to display a dialog box describing the password requirements <br> |
| [helpHandlePosition](#helphandleposition) |  Positioning of the help handle element relative to the target control <br> |
| [helpStatusLabelID](#helpstatuslabelid) |  Control ID of the label used to display help text <br> |
| [helpText](#helptext) |  Help text to show <br> |
| [minimumLowerCaseCharacters](#minimumlowercasecharacters) |  Minimum number of lowercase characters required when requiring mixed case characters as part of your password strength considerations <br> |
| [minimumNumericCharacters](#minimumnumericcharacters) |  Minimum number of numeric characters <br> |
| [minimumSymbolCharacters](#minimumsymbolcharacters) |  Minimum number of symbol characters (ex. $ ^ \*) <br> |
| [minimumUpperCaseCharacters](#minimumuppercasecharacters) |  Minimum number of uppercase characters required when requiring mixed case characters as part of your password strength considerations. <br> |
| [preferredPasswordLength](#preferredpasswordlength) |  Preferred length of the password <br> |
| [prefixText](#prefixtext) |  Text prefixed to the display text when StrengthIndicatorType=Text <br> |
| [requiresUpperAndLowerCaseCharacters](#requiresupperandlowercasecharacters) |  Specifies whether mixed case characters are required <br> |
| [strengthIndicatorType](#strengthindicatortype) |  Strength indicator type (Text or BarIndicator) <br> |
| [strengthStyles](#strengthstyles) |  List of semi-colon separated CSS classes that are used depending on the password's strength. <br> |
| [textCssClass](#textcssclass) |  CSS class applied to the text display when StrengthIndicatorType=Text <br> |
| [textStrengthDescriptions](#textstrengthdescriptions) |  List of semi-colon separated descriptions used when StrengthIndicatorType=Text (Minimum of 2, maximum of 10; order is weakest to strongest) <br> |
| [TextStrengthDescriptionStyles](#textstrengthdescriptionstyles) |  A semi-colon delimited string that specifies the styles applicable to each string descriptions for the password strength when using a textual display <br> |


## Client properties

### preferredPasswordLength

 Preferred length of the password 

_**Remarks:**_ _Passwords could be less than this amount but wont reach the 100% calculation if less than this count. This is used to calculate 50% of the percentage strength of the password Ideally, a password should be 20 characters in length to be a strong password._

_Getter name:_ get_preferredPasswordLength()<br>_Setter name:_ set_preferredPasswordLength(value)

### minimumNumericCharacters

 Minimum number of numeric characters 

_**Remarks:**_ _If there are less than this property, then the password is not considered strong. If there are equal to or more than this value, then this will contribute 15% to the overall password strength percentage value._

_Getter name:_ get_minimumNumericCharacters()<br>_Setter name:_ set_minimumNumericCharacters(value)

### minimumSymbolCharacters

 Minimum number of symbol characters (ex. $ ^ \*) 

_**Remarks:**_ _If there are less than this property, then the password is not considered strong. If there are equal to or more than this value, then this will contribute 15% to the overall password strength percentage value._

_Getter name:_ get_minimumSymbolCharacters()<br>_Setter name:_ set_minimumSymbolCharacters(value)

### requiresUpperAndLowerCaseCharacters

 Specifies whether mixed case characters are required 

_**Remarks:**_ _Determines if mixed case passwords are required to be considered strong. If true, then there must be at least one occurrence of mixed case (upper and lower) letters in the password to be considered strong. If there is, this will contribute 20% to the overall password strength percentage value._

_Getter name:_ get_requiresUpperAndLowerCaseCharacters()<br>_Setter name:_ set_requiresUpperAndLowerCaseCharacters(value)

### textCssClass

 CSS class applied to the text display when StrengthIndicatorType=Text 

_Getter name:_ get_textCssClass()<br>_Setter name:_ set_textCssClass(value)

### barBorderCssClass

 CSS class applied to the bar indicator's border when StrengthIndicatorType=BarIndicator 

_Getter name:_ get_barBorderCssClass()<br>_Setter name:_ set_barBorderCssClass(value)

### barIndicatorCssClass

 CSS class applied to the bar indicator's inner bar when StrengthIndicatorType=BarIndicator 

_Getter name:_ get_barIndicatorCssClass()<br>_Setter name:_ set_barIndicatorCssClass(value)

### displayPosition

 Positioning of the strength indicator relative to the target control 

_Getter name:_ get_displayPosition()<br>_Setter name:_ set_displayPosition(value)

### prefixText

 Text prefixed to the display text when StrengthIndicatorType=Text 

_Getter name:_ get_prefixText()<br>_Setter name:_ set_prefixText(value)

### strengthIndicatorType

 Strength indicator type (Text or BarIndicator) 

_**Remarks:**_ _BarIndicator - progress bar indicating password strength Text - low, medium, high or excellent_

_Getter name:_ get_strengthIndicatorType()<br>_Setter name:_ set_strengthIndicatorType(value)

### textStrengthDescriptions

 List of semi-colon separated descriptions used when StrengthIndicatorType=Text (Minimum of 2, maximum of 10; order is weakest to strongest) 

_**Remarks:**_ _Example: None;Weak;Medium;Strong;Excellent_

_Getter name:_ get_textStrengthDescriptions()<br>_Setter name:_ set_textStrengthDescriptions(value)

### strengthStyles

 List of semi-colon separated CSS classes that are used depending on the password's strength. 

_**Remarks:**_ _This property will override the BarIndicatorCssClass / TextIndicatorCssClass property if present. The BarIndicatorCssClass / TextIndicatorCssClass property differs in that it attributes one CSS style to the BarIndicator or Text Strength indicator (depending on which type is chosen) regardless of password strength. This property will cause the style to change based on the password strength and also to the number of styles specified in this property. For example, if 2 styles are defined like StrengthStyles="style1;style2" then style1 is applied when the password strength is less than 50%, and style2 is applied when password strength is >= 50%. This property can have up to 10 styles._

_Getter name:_ get_strengthStyles()<br>_Setter name:_ set_strengthStyles(value)

### TextStrengthDescriptionStyles

 A semi-colon delimited string that specifies the styles applicable to each string descriptions for the password strength when using a textual display 

_**Remarks:**_ _Deprecated. Use StrengthStyles instead_

_Getter name:_ get_TextStrengthDescriptionStyles()<br>_Setter name:_ set_TextStrengthDescriptionStyles(value)

### helpHandleCssClass

 CSS class applied to the help element used to display a dialog box describing the password requirements 

_**Remarks:**_ _This is used so that the user can click on this image and get a display on what is required to make the password strong according to the current properties_

_Getter name:_ get_helpHandleCssClass()<br>_Setter name:_ set_helpHandleCssClass(value)

### helpHandlePosition

 Positioning of the help handle element relative to the target control 

_Getter name:_ get_helpHandlePosition()<br>_Setter name:_ set_helpHandlePosition(value)

### calculationWeightings

 List of semi-colon separated numeric values used to determine the weighting of a strength characteristic. 

_**Remarks:**_ _There must be 4 values specified which must total 100. The default weighting values are defined as 50;15;15;20. This corresponds to password length is 50% of the strength calculation, Numeric criteria is 15% of strength calculation, casing criteria is 15% of calculation, and symbol criteria is 20% of calculation. So the format is 'A;B;C;D' where A = length weighting, B = numeric weighting, C = casing weighting, D = symbol weighting._

_Getter name:_ get_calculationWeightings()<br>_Setter name:_ set_calculationWeightings(value)

### helpText

 Help text to show 

_Getter name:_ get_helpText()<br>_Setter name:_ set_helpText(value)

### minimumLowerCaseCharacters

 Minimum number of lowercase characters required when requiring mixed case characters as part of your password strength considerations 

_**Remarks:**_ _Only in effect if RequiresUpperAndLowerCaseCharacters property is true. The default value is 0 which means this property is not in effect and there is no minimum limit._

_Getter name:_ get_minimumLowerCaseCharacters()<br>_Setter name:_ set_minimumLowerCaseCharacters(value)

### minimumUpperCaseCharacters

 Minimum number of uppercase characters required when requiring mixed case characters as part of your password strength considerations. 

_**Remarks:**_ _Only in effect if RequiresUpperAndLowerCaseCharacters property is true. The default value is 0 which means this property is not in effect and there is no minimum limit._

_Getter name:_ get_minimumUpperCaseCharacters()<br>_Setter name:_ set_minimumUpperCaseCharacters(value)

### helpStatusLabelID

 Control ID of the label used to display help text 

_Getter name:_ get_helpStatusLabelID()<br>_Setter name:_ set_helpStatusLabelID(value)