

# Rating ([demo](http://ajaxcontroltoolkit.devexpress.com/Rating/Rating.aspx))

 The Rating control provides intuitive rating experience that allows users to select the number of stars that represents their rating 



## Properties

| Name | Description |
| --- | --- |
| AutoPostBack |  Set to True to cause a postback on a rating item click <br> |
| BehaviorID |  ID of the behavior object <br> |
| CurrentRating |  An Initial rating value <br> |
| EmptyStarCssClass |  A CSS class for a star in empty mode <br> |
| FilledStarCssClass |  A CSS class for a star in filled mode <br> |
| ID |  Rating control ID <br> |
| MaxRating |  Maximum rating value <br> |
| RatingAlign |  Alignment of the stars (Vertical or Horizontal) <br> |
| RatingDirection |  Orientation of stars (LeftToRightTopToBottom or RightToLeftBottomToTop) <br> |
| ReadOnly |  Whether or not the rating can be changed <br> |
| StarCssClass |  A CSS class for a visible star <br> |
| Tag |  A custom parameter to pass to ClientCallBack <br> |
| WaitingStarCssClass |  A CSS class for a star in waiting mode <br> |


## Methods

| Name | Description |
| --- | --- |
| [GetCallbackResult()](#getcallbackresult) |  Returns a callback result <br> |
| [RaiseCallbackEvent(eventArgument)](#raisecallbackeventeventargument) |  Raises the callback event <br> |
| [RaisePostBackEvent(eventArgument)](#raisepostbackeventeventargument) |  Raises the postback event <br> |


## Events

| Name | Description |
| --- | --- |
| Changed |  Fires when rating is changed <br> |
| Click |  Fires when rating is set <br> |


## Methods

### GetCallbackResult()

 Returns a callback result 

### RaiseCallbackEvent(eventArgument)

 Raises the callback event 

_Params:_

* **eventArgument**
    * _Type:_ String
    * _Description:_ Event argument


### RaisePostBackEvent(eventArgument)

 Raises the postback event 

_Params:_

* **eventArgument**
    * _Type:_ String
    * _Description:_ Event argument


# RatingExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/Rating/Rating.aspx))

 The Rating extender provides intuitive rating experience that allows users to select the number of stars that represents their rating. The page designer can specify the initial rating, the maximum rating to allow, the alignment and direction of stars, and custom styles for the different states a star can have. Rating also supports a ClientCallBack event that allows custom code to run after the user has rated something. 



## Properties

| Name | Description |
| --- | --- |
| AutoPostBack |  True to cause a postback on a rating item click <br> |
| CallbackID |  ID of the callback <br> |
| EmptyStarCssClass |  A CSS class for a star in empty mode <br> |
| FilledStarCssClass |  A CSS class for star in filled mode <br> |
| MaxRating |  A maximum rating value <br> |
| Rating |  A current rating value <br> |
| RatingDirection |  Orientation of stars (LeftToRightTopToBottom or RightToLeftBottomToTop) <br> |
| ReadOnly |  Whether or not the rating can be changed <br> |
| StarCssClass |  A CSS class for a visible star <br> |
| Tag |  A custom parameter to pass to the ClientCallBack <br> |
| WaitingStarCssClass |  A CSS class for a star in waiting mode <br> |
