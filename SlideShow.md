


# SlideShowExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/SlideShow/SlideShow.aspx))

 SlideShow is an extender that targets image controls and dynamically shows each image for a certain amount of time. 



## Properties

| Name | Description |
| --- | --- |
| AutoPlay |  Setting this to true will play the slideshow automatically on render <br> |
| ContextKey |  User/page specific context provided to an optional overload of the web method described by ServiceMethod/ServicePath <br>_**Remarks:**_ _If the context key is used, it should have the same signature with an additional parameter named contextKey of the string type_ |
| ImageDescriptionLabelID |  ID of Label describing the current picture <br> |
| ImageHeight |  Height of the image container to animate slides smoothly from up to down or down to up <br> |
| ImageTitleLabelID |  ID of Label displaying the current picture's title <br> |
| ImageWidth |  Width of the image container to animate slides smoothly from left to right or right to left <br> |
| Loop |  Setting this to true will allow you to view images in a round-robin fashion <br> |
| NextButtonID |  ID of the button that will allow you to see the next picture <br> |
| PlayButtonID |  ID of the button that will allow you to play/stop the slideshow <br> |
| PlayButtonText |  The text to be shown in the play button to play the slideshow <br> |
| PlayInterval |  An interval in milliseconds between slide transitions in play mode <br> |
| PreviousButtonID |  ID of the button that will allow you to see the previous picture <br> |
| SlideShowAnimationType |  Type of animation used on changing from one slide to another <br>_**Remarks:**_ _If you set SlideShowAnimationType to either SlideDown or SlideRight, then you must set both the Height and Width properties on the Image control being extended by the SlideShow extender_ |
| SlideShowServiceMethod |  The webservice method that will be called to supply images <br> |
| SlideShowServicePath |  The path to the webservice that the extender will pull the images from <br> |
| StopButtonText |  The text to be shown in the play button to stop the slideshow <br> |
| UseContextKey |  Whether or not the ContextKey property should be used <br>_**Remarks:**_ _This will be automatically enabled if the ContextKey property is ever set (on either the client or the server). If the context key is used, it should have the same signature with an additional parameter named contextKey of the string type_ |


## Client properties

| Name | Description |
| --- | --- |
| [autoPlay](#autoplay) |  Setting it to true will play the slideshow automatically on render <br> |
| [contextKey](#contextkey) |  User/page specific context provided to an optional overload of the web method described by ServiceMethod/ServicePath <br> |
| [imageDescriptionLabelID](#imagedescriptionlabelid) |  ID of Label describing the current picture <br> |
| [imageHeight](#imageheight) |  Height of the image container to animate slides smoothly from up to down or down to up <br> |
| [imageTitleLabelID](#imagetitlelabelid) |  ID of Label displaying the current picture's title <br> |
| [imageWidth](#imagewidth) |  Width of the image container to animate slides smoothly from left to right or right to left <br> |
| [loop](#loop) |  Setting it to true will allow displaying pictures in cycle <br> |
| [nextButtonID](#nextbuttonid) |  ID of the button that will allow you to see the next picture <br> |
| [playButtonID](#playbuttonid) |  ID of the button that will allow you to play/stop the slideshow <br> |
| [playButtonText](#playbuttontext) |  The text to be shown in the play button to play the slideshow <br> |
| [playInterval](#playinterval) |  An interval in milliseconds between slide transitions in play mode <br> |
| [previousButtonID](#previousbuttonid) |  ID of the button that will allow you to see the previous picture <br> |
| [slideShowAnimationType](#slideshowanimationtype) |  Type of animation used on changing one slide to another <br> |
| [slideShowServiceMethod](#slideshowservicemethod) |  The webservice method that will be called to supply images <br> |
| [slideShowServicePath](#slideshowservicepath) |  The path to the webservice that the extender will pull the images from <br> |
| [stopButtonText](#stopbuttontext) |  The text to be shown in the play button to stop the slideshow <br> |
| [useContextKey](#usecontextkey) |  Whether or not the ContextKey property should be used <br> |


## Client methods

| Name | Description |
| --- | --- |
| [controlsSetup()](#controlssetup) |  Gets handles to various slideshow controls if specified <br> |
| [resetButtons()](#resetbuttons) |  Maintains various button states <br> |
| [resetSlideShowButtonState()](#resetslideshowbuttonstate) |  Maintains the play button state to reflect whether the slideshow is in play mode <br> |
| [setCurrentImage()](#setcurrentimage) |  Maintains a slideshow current image <br> |
| [setCurrentSlide()](#setcurrentslide) |  Maintains a slideshow current slide <br> |
| [setImage(value)](#setimagevalue) |  Sets a slideshow image <br> |
| [supportsAnimation(animationName)](#supportsanimationanimationname) |  Whether a slideshow supports a given animation name <br> |
| [updateImage(value)](#updateimagevalue) |  Updates a slideshow current image <br> |


## Client events

| Name | Description |
| --- | --- |
| [slideChanged](#slidechanged) |  Fires when a slide changes <br> |
| [slideChanging](#slidechanging) |  Fires when a slide begins to change <br> |


## Client properties

### contextKey

 User/page specific context provided to an optional overload of the web method described by ServiceMethod/ServicePath 

_**Remarks:**_ _If the context key is used, it should have the same signature with an additional parameter named contextKey of the string type_

_Getter name:_ get_contextKey()<br>_Setter name:_ set_contextKey(value)

### useContextKey

 Whether or not the ContextKey property should be used 

_**Remarks:**_ _This will be automatically enabled if the ContextKey property is ever set (on either the client or the server). If the context key is used, it should have the same signature with an additional parameter named contextKey of the string type_

_Getter name:_ get_useContextKey()<br>_Setter name:_ set_useContextKey(value)

### imageWidth

 Width of the image container to animate slides smoothly from left to right or right to left 

_Getter name:_ get_imageWidth()<br>_Setter name:_ set_imageWidth(value)

### imageHeight

 Height of the image container to animate slides smoothly from up to down or down to up 

_Getter name:_ get_imageHeight()<br>_Setter name:_ set_imageHeight(value)

### imageDescriptionLabelID

 ID of Label describing the current picture 

_Getter name:_ get_imageDescriptionLabelID()<br>_Setter name:_ set_imageDescriptionLabelID(value)

### imageTitleLabelID

 ID of Label displaying the current picture's title 

_Getter name:_ get_imageTitleLabelID()<br>_Setter name:_ set_imageTitleLabelID(value)

### nextButtonID

 ID of the button that will allow you to see the next picture 

_Getter name:_ get_nextButtonID()<br>_Setter name:_ set_nextButtonID(value)

### playButtonID

 ID of the button that will allow you to play/stop the slideshow 

_Getter name:_ get_playButtonID()<br>_Setter name:_ set_playButtonID(value)

### playButtonText

 The text to be shown in the play button to play the slideshow 

_Getter name:_ get_playButtonText()<br>_Setter name:_ set_playButtonText(value)

### stopButtonText

 The text to be shown in the play button to stop the slideshow 

_Getter name:_ get_stopButtonText()<br>_Setter name:_ set_stopButtonText(value)

### playInterval

 An interval in milliseconds between slide transitions in play mode 

_Getter name:_ get_playInterval()<br>_Setter name:_ set_playInterval(value)

### previousButtonID

 ID of the button that will allow you to see the previous picture 

_Getter name:_ get_previousButtonID()<br>_Setter name:_ set_previousButtonID(value)

### slideShowServicePath

 The path to the webservice that the extender will pull the images from 

_Getter name:_ get_slideShowServicePath()<br>_Setter name:_ set_slideShowServicePath(value)

### slideShowServiceMethod

 The webservice method that will be called to supply images 

_Getter name:_ get_slideShowServiceMethod()<br>_Setter name:_ set_slideShowServiceMethod(value)

### loop

 Setting it to true will allow displaying pictures in cycle 

_Getter name:_ get_loop()<br>_Setter name:_ set_loop(value)

### autoPlay

 Setting it to true will play the slideshow automatically on render 

_Getter name:_ get_autoPlay()<br>_Setter name:_ set_autoPlay(value)

### slideShowAnimationType

 Type of animation used on changing one slide to another 

_**Remarks:**_ _If you set SlideShowAnimationType to either SlideDown or SlideRight, then you must set both the Height and Width properties on the Image control being extended by the SlideShow extender_

_Getter name:_ get_slideShowAnimationType()<br>_Setter name:_ set_slideShowAnimationType(value)

## Client methods

### controlsSetup()

 Gets handles to various slideshow controls if specified 

### resetButtons()

 Maintains various button states 

### resetSlideShowButtonState()

 Maintains the play button state to reflect whether the slideshow is in play mode 

### setCurrentImage()

 Maintains a slideshow current image 

### updateImage(value)

 Updates a slideshow current image 

_Params:_

* **value**
    * _Type:_ Slide
    * _Description:_ Image to update


### setImage(value)

 Sets a slideshow image 

_Params:_

* **value**
    * _Type:_ Slide
    * _Description:_ Image to set


### setCurrentSlide()

 Maintains a slideshow current slide 

### supportsAnimation(animationName)

 Whether a slideshow supports a given animation name 

_Params:_

* **animationName**
    * _Type:_ String
    * _Description:_ Name of the animation


## Client events

### slideChanged

 Fires when a slide changes 

_Add event handler method:_ add_slideChanged(handler)<br>_Remove event handler method:_ remove_slideChanged(handler)<br>_Raise event method:_ raise_slideChanged()



### slideChanging

 Fires when a slide begins to change 

_Add event handler method:_ add_slideChanging(handler)<br>_Remove event handler method:_ remove_slideChanging(handler)<br>_Raise event method:_ raise_slideChanging()

