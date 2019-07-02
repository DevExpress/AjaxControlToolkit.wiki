[Demo Page](http://ajaxcontroltoolkit.devexpress.com/AjaxFileUpload/AjaxFileUpload.aspx)

 AjaxFileUpload is an ASP.NET AJAX Control that allows you to asynchronously upload files to the server. 



## Properties

| Name | Description |
| --- | --- |
| AllowedFileTypes |  A comma-separated list of allowed file extensions. The default is an empty string. <br> |
| AutoStartUpload |  Whether or not automatically start upload files after drag/drop or select in file dialog. The default is false <br> |
| ChunkSize |  The size of a chunk used by HTML5 to upload large files in bytes. The default is 4096. <br> |
| ClearFileListAfterUpload |  Whether or not to hide file upload list container after the uploading finished <br> |
| IsInFileUploadPostBack |  This will be true when a postback will be performed from the control. This can be used to avoid execution of unnecessary code during a partial postback. The default is false. <br>_**Remarks:**_ _Deprecated. Always false._ |
| MaxFileSize |  The maximum size of a file to be uploaded in Kbytes. A non-positive value means the size is unlimited. The default is 0. <br> |
| MaximumNumberOfFiles |  A maximum number of files in an upload queue. The default is 10. <br> |
| Mode |  Specifies how AjaxFileUpload uploads files. If set to Auto or Client and the client browser supports HTML 5, AjaxFileUpload uploads files using AJAX requests. If set to Server or the browser does not support HTML 5, AjaxFileUpload uploads files by posting the HTML form. The default is Auto. <br> |
| OnClientUploadComplete |  The name of a JavaScript function executed on the client side after a file is uploaded successfully. <br> |
| OnClientUploadCompleteAll |  The client script that executes when all of files in queue uploaded, or when user hits Cancel button to stop uploading <br> |
| OnClientUploadError |  The name of a JavaScript function executed on the client side if the file upload failed. <br> |
| OnClientUploadStart |  The name of a JavaScript function executed on the client side before any files are uploaded. <br> |
| ServerPollingSupport |  Whether or not AjaxFileUpload supports server polling. <br> |
| ThrobberID |  The ID of a control that is shown on the file upload. The throbber image is displayed for browsers that do not support the HTML5 File API or server-side polling. <br> |
| UploadHandlerPath |  Upload handler path <br> |
| UseAbsoluteHandlerPath |  Whether or not to use absolute path for AjaxFileUploadHandler <br>_**Remarks:**_ _Deprecated. Use UploadHandlerPath instead._ |


## Methods

| Name | Description |
| --- | --- |
| [SaveAs(fileName)](#saveasfilename) |  Saves the uploaded file with the specified file name <br> |


## Events

| Name | Description |
| --- | --- |
| UploadComplete |  An event raised when the file upload is complete. <br> |
| UploadCompleteAll |  An event handler that will be raised when the UploadComplete event is raised in all files in an upload queue, or when a user presses the Cancel button to stop uploading. <br> |
| UploadStart |  An event raised when the file upload starts. <br> |


## Client properties

| Name | Description |
| --- | --- |
| [allowedFileTypes](#allowedfiletypes) |  A comma-separated list of allowed file extensions. <br> |
| [autoStartUpload](#autostartupload) |  Whether or not automatically start upload files after drag/drop or select in file dialog. The default is false <br> |
| [chunkSize](#chunksize) |  The size of a chunk used by HTML5 to upload a large file in bytes. <br> |
| [clearQueueContainerAfterUpload](#clearqueuecontainerafterupload) |  Whether or not to hide the file upload list container after uploading finished <br> |
| [enabled](#enabled) |  Whether the control is enabled. <br> |
| [maxFileSize](#maxfilesize) |  The maximum size of a file to be uploaded in Kbytes. A non-positive value means the size is unlimited. <br> |
| [maximumNumberOfFiles](#maximumnumberoffiles) |  A maximum number of files in an upload queue. Default value is 10. <br> |
| [mode](#mode) |  Specifies how AjaxFileUpload uploads files. If set to Auto or Client and the client browser supports HTML 5, AjaxFileUpload uploads files using AJAX requests. If set to Server or the browser does not support HTML 5, AjaxFileUpload uploads files by posting the HTML form. The default is Auto. <br> |
| [postBackUrl](#postbackurl) |  A url of the page where the control is located. <br> |
| [serverPollingSupport](#serverpollingsupport) |  Whether or not AjaxFileUpload supports server polling. <br> |
| [throbber](#throbber) |  A control that is shown while a file is uploading. The throbber image is displayed for browsers that do not support the HTML5 File API or server-side polling. <br> |
| [uploadHandlerPath](#uploadhandlerpath) |  The path to the upload handler. <br> |
| [useAbsoluteHandlerPath](#useabsolutehandlerpath) |  Whether or not to use absolute path for AjaxFileUploadHandler <br> |


## Client methods

| Name | Description |
| --- | --- |
| [addFileToQueue(item)](#addfiletoqueueitem) |  The processor will call this method to add a selected file to the queue. It will return true if a file item is successfully added, otherwise, it returnes false. <br> |
| [attachEvents(elements)](#attacheventselements) |  Attaches the click event hanlder to an upload button. <br> |
| [cancelUpload()](#cancelupload) |  Cancels upload process. <br> |
| [confirmFileIsInvalid(fileItem)](#confirmfileisinvalidfileitem) |  Sends alert to a user that the file type is not acceptable. The processor uses this method after validation. <br> |
| [confirmFileIsTooLarge(fileItem)](#confirmfileistoolargefileitem) |  Sends alert to a user that the file size is too large. The processor uses this method after validation. <br> |
| [done()](#done) |  Call this method when all files has been uploaded. This method will reset states of the control. <br> |
| [doneAndUploadNextFile(fileItem)](#doneanduploadnextfilefileitem) |  Marks fileItem as uploaded, and uploads the next file in a queue. <br> |
| [enableControls(enable)](#enablecontrolsenable) |  If set to true, it will set the control state to enabled (ready to upload), otherwise the control will be disabled and the button state turns to the Cancel button. <br> |
| [fileSizeExceeded(fileSize)](#filesizeexceededfilesize) |  Checks if the file size is larger than the upload size limit. <br> |
| [fileTypeIsValid(fileType)](#filetypeisvalidfiletype) |  Checks whether the file type is allowed to be uploaded by checking it against the AlowedFileTypes property. <br> |
| [getCurrentFileItem()](#getcurrentfileitem) |  Gets a file item based on the current file id. <br> |
| [getFileItem(id)](#getfileitemid) |  Get file in upload queue by ID <br> |
| [getNextFile()](#getnextfile) |  Gets a file in an upload queue by id. <br> |
| [removeFileFromQueueHandler(e)](#removefilefromqueuehandlere) |  Removes a file from the queue and updates user interface. <br> |
| [setAsUploading(fileItem)](#setasuploadingfileitem) |  Sets the file item status to uploading. <br> |
| [setDefaultElementsLayout(elements)](#setdefaultelementslayoutelements) |  Sets default elements layout during initializing. <br> |
| [setFileStatus(fileItem, fileStatusText, text)](#setfilestatusfileitem-filestatustext-text) |  Sets file item status text. <br> |
| [setPercent(percent)](#setpercentpercent) |  Sets upload percentage. <br> |
| [setStatusMessage(msg)](#setstatusmessagemsg) |  Sets a message in a status bar. <br> |
| [startUpload()](#startupload) |  Manually starts upload process <br> |
| [validateFiles(files)](#validatefilesfiles) |  Validates files in queue before uploading. Returns true if validation is passed, otherwise false <br> |


## Client events

| Name | Description |
| --- | --- |
| [uploadComplete](#uploadcomplete) |  Occurs when the file upload completes. <br> |
| [uploadCompleteAll](#uploadcompleteall) |  An event handler that will be raised when the UploadComplete event is raised in all files in an upload queue, or when a user presses the Cancel button to stop uploading. <br> |
| [uploadError](#uploaderror) |  An event handler raised when an upload error occurs. <br> |
| [uploadStart](#uploadstart) |  Occurs when the file upload starts <br> |


## Client properties

### allowedFileTypes

 A comma-separated list of allowed file extensions. 

_Getter name:_ get_allowedFileTypes()<br>_Setter name:_ set_allowedFileTypes(value)

### autoStartUpload

 Whether or not automatically start upload files after drag/drop or select in file dialog. The default is false 

_Getter name:_ get_autoStartUpload()<br>_Setter name:_ set_autoStartUpload(value)

### chunkSize

 The size of a chunk used by HTML5 to upload a large file in bytes. 

_Getter name:_ get_chunkSize()<br>_Setter name:_ set_chunkSize(value)

### clearQueueContainerAfterUpload

 Whether or not to hide the file upload list container after uploading finished 

_Getter name:_ get_clearQueueContainerAfterUpload()<br>_Setter name:_ set_clearQueueContainerAfterUpload(value)

### enabled

 Whether the control is enabled. 

_Getter name:_ get_enabled()<br>_Setter name:_ set_enabled(value)

### maxFileSize

 The maximum size of a file to be uploaded in Kbytes. A non-positive value means the size is unlimited. 

_Getter name:_ get_maxFileSize()<br>_Setter name:_ set_maxFileSize(value)

### maximumNumberOfFiles

 A maximum number of files in an upload queue. Default value is 10. 

_Getter name:_ get_maximumNumberOfFiles()<br>_Setter name:_ set_maximumNumberOfFiles(value)

### mode

 Specifies how AjaxFileUpload uploads files. If set to Auto or Client and the client browser supports HTML 5, AjaxFileUpload uploads files using AJAX requests. If set to Server or the browser does not support HTML 5, AjaxFileUpload uploads files by posting the HTML form. The default is Auto. 

_Getter name:_ get_mode()<br>_Setter name:_ set_mode(value)

### postBackUrl

 A url of the page where the control is located. 

_Getter name:_ get_postBackUrl()<br>_Setter name:_ set_postBackUrl(value)

### serverPollingSupport

 Whether or not AjaxFileUpload supports server polling. 

_Getter name:_ get_serverPollingSupport()<br>_Setter name:_ set_serverPollingSupport(value)

### throbber

 A control that is shown while a file is uploading. The throbber image is displayed for browsers that do not support the HTML5 File API or server-side polling. 

_Getter name:_ get_throbber()<br>_Setter name:_ set_throbber(value)

### uploadHandlerPath

 The path to the upload handler. 

_Getter name:_ get_uploadHandlerPath()<br>_Setter name:_ set_uploadHandlerPath(value)

### useAbsoluteHandlerPath

 Whether or not to use absolute path for AjaxFileUploadHandler 

_Getter name:_ get_useAbsoluteHandlerPath()<br>_Setter name:_ set_useAbsoluteHandlerPath(value)

## Methods

### SaveAs(fileName)

 Saves the uploaded file with the specified file name 

_Params:_

* **fileName**
    * _Type:_ String
    * _Description:_ Name of the file to save


## Client methods

### addFileToQueue(item)

 The processor will call this method to add a selected file to the queue. It will return true if a file item is successfully added, otherwise, it returnes false. 

_Params:_

* **item**
    * _Type:_ Object
    * _Description:_ File to add to the queue


### attachEvents(elements)

 Attaches the click event hanlder to an upload button. 

_Params:_

* **elements**
    * _Type:_ Object
    * _Description:_ Collection of AjaxFileUpload visual elements


### cancelUpload()

 Cancels upload process. 

### confirmFileIsInvalid(fileItem)

 Sends alert to a user that the file type is not acceptable. The processor uses this method after validation. 

_Params:_

* **fileItem**
    * _Type:_ Object
    * _Description:_ A file attempting to be added to the upload queue.


### confirmFileIsTooLarge(fileItem)

 Sends alert to a user that the file size is too large. The processor uses this method after validation. 

_Params:_

* **fileItem**
    * _Type:_ Object
    * _Description:_ A file attempting to be added to the upload queue.


### done()

 Call this method when all files has been uploaded. This method will reset states of the control. 

### doneAndUploadNextFile(fileItem)

 Marks fileItem as uploaded, and uploads the next file in a queue. 

_Params:_

* **fileItem**
    * _Type:_ Object
    * _Description:_ Uploaded file


### enableControls(enable)

 If set to true, it will set the control state to enabled (ready to upload), otherwise the control will be disabled and the button state turns to the Cancel button. 

_Params:_

* **enable**
    * _Type:_ Boolean
    * _Description:_ true to enable controls, otherwise false


### fileSizeExceeded(fileSize)

 Checks if the file size is larger than the upload size limit. 

_Params:_

* **fileSize**
    * _Type:_ Number
    * _Description:_ File size in bytes


### fileTypeIsValid(fileType)

 Checks whether the file type is allowed to be uploaded by checking it against the AlowedFileTypes property. 

_Params:_

* **fileType**
    * _Type:_ String
    * _Description:_ File extension


### getCurrentFileItem()

 Gets a file item based on the current file id. 

### getFileItem(id)

 Get file in upload queue by ID 

_Params:_

* **id**
    * _Type:_ Number
    * _Description:_ File ID


### getNextFile()

 Gets a file in an upload queue by id. 

### removeFileFromQueueHandler(e)

 Removes a file from the queue and updates user interface. 

_Params:_

* **e**
    * _Type:_ Sys.Extended.UI.AjaxFileUpload.Item
    * _Description:_ An item to remove


### setAsUploading(fileItem)

 Sets the file item status to uploading. 

_Params:_

* **fileItem**
    * _Type:_ Sys.Extended.UI.AjaxFileUpload.Item
    * _Description:_ Uploading file


### setDefaultElementsLayout(elements)

 Sets default elements layout during initializing. 

_Params:_

* **elements**
    * _Type:_ Object
    * _Description:_ Elements to set up


### setFileStatus(fileItem, fileStatusText, text)

 Sets file item status text. 

_Params:_

* **fileItem**
    * _Type:_ Sys.Extended.UI.AjaxFileUpload.Item
    * _Description:_ Uploading file


* **fileStatusText**
    * _Type:_ String
    * _Description:_ Text displayed in file info container


* **text**
    * _Type:_ String
    * _Description:_ Text displayed in status bar


### setPercent(percent)

 Sets upload percentage. 

_Params:_

* **percent**
    * _Type:_ Number
    * _Description:_ Upload percent


### setStatusMessage(msg)

 Sets a message in a status bar. 

_Params:_

* **msg**
    * _Type:_ String
    * _Description:_ Text to set


### startUpload()

 Manually starts upload process 

### validateFiles(files)

 Validates files in queue before uploading. Returns true if validation is passed, otherwise false 

_Params:_

* **files**
    * _Type:_ Object
    * _Description:_ An array of files in the upload queue


## Client events

### uploadComplete

 Occurs when the file upload completes. 

_Add event handler method:_ add_uploadComplete(handler)<br>_Remove event handler method:_ remove_uploadComplete(handler)<br>_Raise event method:_ raise_uploadComplete()



### uploadCompleteAll

 An event handler that will be raised when the UploadComplete event is raised in all files in an upload queue, or when a user presses the Cancel button to stop uploading. 

_Add event handler method:_ add_uploadCompleteAll(handler)<br>_Remove event handler method:_ remove_uploadCompleteAll(handler)<br>_Raise event method:_ raise_uploadCompleteAll()



### uploadError

 An event handler raised when an upload error occurs. 

_Add event handler method:_ add_uploadError(handler)<br>_Remove event handler method:_ remove_uploadError(handler)<br>_Raise event method:_ raise_uploadError()



### uploadStart

 Occurs when the file upload starts 

_Add event handler method:_ add_uploadStart(handler)<br>_Remove event handler method:_ remove_uploadStart(handler)<br>_Raise event method:_ raise_uploadStart()


