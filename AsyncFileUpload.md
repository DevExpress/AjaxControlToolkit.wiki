


# AsyncFileUpload ([demo](http://ajaxcontroltoolkit.devexpress.com/AsyncFileUpload/AsyncFileUpload.aspx))

 AsyncFileUpload is an ASP.NET AJAX Control that allows you to asynchronously upload files to the server. The file uploading results can be checked both on the server and client sides. 



## Properties

| Name | Description |
| --- | --- |
| CompleteBackColor |  The control's background color on upload complete. The default value is Lime. <br> |
| ContentType |  Gets the name of a file on the client that is uploaded using the control. <br> |
| ErrorBackColor |  The control's background color on an upload error. The default value is Red. <br> |
| FailedValidation |  Whether validation is failed <br> |
| FileBytes |  Uploaded file bytes <br> |
| FileContent |  Gets a Stream object that points to an uploaded file to prepare for reading the content of the file. <br> |
| FileName |  Gets the name of a file on the client that is uploaded using the control. <br> |
| HasFile |  A bool value indicating whether the control contains a file <br> |
| IsUploading |  Whether a file is being uploaded. <br> |
| OnClientUploadComplete |  The name of a javascript function executed on the client side after a file is successfully uploaded. <br> |
| OnClientUploadError |  The name of a javascript function executed on the client side if the file upload failed. <br> |
| OnClientUploadStarted |  The name of a javascript function executed on the client side if the file upload started. <br> |
| PersistFile |  Whether a file is stored in session. The default value is false. <br> |
| PostedFile |  A HttpPostedFile object that provides access to the uploaded file <br> |
| ThrobberID |  ID of a control that is shown while the file is being uploaded. <br> |
| UploaderStyle |  The control's appearance style (Traditional, Modern). The default value is Traditional. <br> |
| UploadingBackColor |  The control's background color when uploading is in progress. The default value is White. <br> |
| Width |  The control's width (Unit). The default value is 355px. <br> |


## Methods

| Name | Description |
| --- | --- |
| [ClearAllFilesFromPersistedStore()](#clearallfilesfrompersistedstore) |  Clears all uploaded files of a current control from session. <br> |
| [ClearFileFromPersistedStore()](#clearfilefrompersistedstore) |  Clears all uploaded files of current control from session <br> |
| [SaveAs(fileName)](#saveasfilename) |  Saves the content of an uploaded file. <br> |


## Events

| Name | Description |
| --- | --- |
| UploadedComplete |  Fires when the file is successfully uploaded. <br> |
| UploadedFileError |  Fires when the uploaded file is corrupted. <br> |


## Client properties

| Name | Description |
| --- | --- |
| [completeBackColor](#completebackcolor) |  The control's background color on upload complete. The default value - 'Lime'. <br> |
| [errorBackColor](#errorbackcolor) |  The control's background color on upload error. The default value - 'Red'. <br> |
| [formName](#formname) |  A name of the form. <br> |
| [hiddenField](#hiddenfield) |  Stores the file path. <br> |
| [innerTB](#innertb) |  An inner throbber. <br> |
| [inputFile](#inputfile) |  Inputs an element with type='file'. <br> |
| [postBackUrl](#postbackurl) |  Url that receives posted data relative to the form. <br> |
| [throbber](#throbber) |  The control that is shown while the file is being uploaded. <br> |
| [uploadingBackColor](#uploadingbackcolor) |  The control's background color when uploading is in progress. The default value - 'White'. <br> |


## Client methods

| Name | Description |
| --- | --- |
| [setThrobber(value)](#setthrobbervalue) |  Set throbber visual style <br> |


## Client events

| Name | Description |
| --- | --- |
| [uploadComplete](#uploadcomplete) |  Occurs when file uploading is completed. <br> |
| [uploadError](#uploaderror) |  Fires when file uploading encounters an error <br> |
| [uploadStarted](#uploadstarted) |  Occurs when file uploading starts. <br> |


## Client properties

### hiddenField

 Stores the file path. 

_Getter name:_ get_hiddenField()<br>_Setter name:_ set_hiddenField(value)

### inputFile

 Inputs an element with type='file'. 

_Getter name:_ get_inputFile()<br>_Setter name:_ set_inputFile(value)

### innerTB

 An inner throbber. 

_Getter name:_ get_innerTB()<br>_Setter name:_ set_innerTB(value)

### postBackUrl

 Url that receives posted data relative to the form. 

_Getter name:_ get_postBackUrl()<br>_Setter name:_ set_postBackUrl(value)

### formName

 A name of the form. 

_Getter name:_ get_formName()<br>_Setter name:_ set_formName(value)

### completeBackColor

 The control's background color on upload complete. The default value - 'Lime'. 

_Getter name:_ get_completeBackColor()<br>_Setter name:_ set_completeBackColor(value)

### uploadingBackColor

 The control's background color when uploading is in progress. The default value - 'White'. 

_Getter name:_ get_uploadingBackColor()<br>_Setter name:_ set_uploadingBackColor(value)

### errorBackColor

 The control's background color on upload error. The default value - 'Red'. 

_Getter name:_ get_errorBackColor()<br>_Setter name:_ set_errorBackColor(value)

### throbber

 The control that is shown while the file is being uploaded. 

_Getter name:_ get_throbber()<br>_Setter name:_ set_throbber(value)

## Methods

### ClearAllFilesFromPersistedStore()

 Clears all uploaded files of a current control from session. 

### ClearFileFromPersistedStore()

 Clears all uploaded files of current control from session 

### SaveAs(fileName)

 Saves the content of an uploaded file. 

_Params:_

* **fileName**
    * _Type:_ String
    * _Description:_ Uploaded file name


## Client methods

### setThrobber(value)

 Set throbber visual style 

_Params:_

* **value**
    * _Type:_ String
    * _Description:_ Visual style value


## Client events

### uploadStarted

 Occurs when file uploading starts. 

_Add event handler method:_ add_uploadStarted(handler)<br>_Remove event handler method:_ remove_uploadStarted(handler)<br>_Raise event method:_ raise_uploadStarted()



### uploadComplete

 Occurs when file uploading is completed. 

_Add event handler method:_ add_uploadComplete(handler)<br>_Remove event handler method:_ remove_uploadComplete(handler)<br>_Raise event method:_ raise_uploadComplete()



### uploadError

 Fires when file uploading encounters an error 

_Add event handler method:_ add_uploadError(handler)<br>_Remove event handler method:_ remove_uploadError(handler)<br>_Raise event method:_ raise_uploadError()

