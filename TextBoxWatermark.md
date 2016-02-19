


# TextBoxWatermarkExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/TextBoxWatermark/TextBoxWatermark.aspx))

 TextBoxWatermark is an ASP.NET AJAX extender that can be attached to an ASP.NET TextBox control to get watermark behavior. When a watermarked TextBox is empty, it displays a message to a user with a custom CSS style. Once the user has typed text into the TextBox, the watermarked appearance disappears. The watermark is intended to provide more information to a user about the TextBox without cluttering up the rest of the page. 



## Properties

| Name | Description |
| --- | --- |
| WatermarkCssClass |  A CSS class to apply to the TextBox when it has no value (e.g. watermark text is shown) <br> |
| WatermarkText |  Text to show when the control has no value <br> |


## Client properties

| Name | Description |
| --- | --- |
| [text](#text) |  Text of the target TextBox <br> |
| [watermarkCssClass](#watermarkcssclass) |  A CSS class to apply to the TextBox when it has no value (e.g. watermark text is shown) <br> |
| [watermarkText](#watermarktext) |  Text to show when the control has no value <br> |


## Client methods

| Name | Description |
| --- | --- |
| [clearText(focusing)](#cleartextfocusing) |  Clears the text from the target <br> |
| [registerPropertyChanged()](#registerpropertychanged) |  A method to call to be assigned to Sys.Preview.UI.TextBox if any <br> |


## Client properties

### watermarkText

 Text to show when the control has no value 

_Getter name:_ get_watermarkText()<br>_Setter name:_ set_watermarkText(value)

### watermarkCssClass

 A CSS class to apply to the TextBox when it has no value (e.g. watermark text is shown) 

_Getter name:_ get_watermarkCssClass()<br>_Setter name:_ set_watermarkCssClass(value)

### text

 Text of the target TextBox 

_Getter name:_ get_text()<br>_Setter name:_ set_text(value)

## Client methods

### clearText(focusing)

 Clears the text from the target 

_Params:_

* **focusing**
    * _Type:_ Boolean
    * _Description:_ Whether or not we are focusing on the textbox


### registerPropertyChanged()

 A method to call to be assigned to Sys.Preview.UI.TextBox if any 

_**Remarks:**_ _This method must be called manually if Sys.Preview.UI.TextBox is added after TextBoxWatermarkBehavior is initialized_