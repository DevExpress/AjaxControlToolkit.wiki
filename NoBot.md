


# NoBot ([demo](http://ajaxcontroltoolkit.devexpress.com/NoBot/NoBot.aspx))

 NoBot is a control that prevents CAPTCHA-like bot/spam without user interactions. This approach is easier to bypass than the implementation that requires actual human intervention, but NoBot has the benefit of being completely invisible. NoBot is probably most relevant for low-traffic sites where blog/comment spam is a problem and 100% effectiveness is not required. 

 NoBot employs a few different anti-bot techniques: <br>\* Forcing the client's browser to perform a configurable JavaScript calculation and verifying the result as part of a postback. For example, the calculation may be simple numeric or may involve the DOM for added assurance that a browser is involved <br>\* Enforcing a configurable delay between a request sent to a form and the time it can be posted back. For example, a human is unlikely to complete a form in less than two seconds <br>\* Enforcing a configurable limit to the number of acceptable requests for each IP address per unit of time. For example, a human is unlikely to submit the same form more than five times in a minute. NoBot can be tested by violating any of the above mentioned techniques: posting back quickly, posting back many times, or disabling JavaScript in the browser. 

## Properties

| Name | Description |
| --- | --- |
| CutoffMaximumInstances |  Optional maximum number of postbacks to allow by a single IP address within the cutoff window <br> |
| CutoffWindowSeconds |  Optional number of seconds specifying the length of the cutoff window that tracks previous postbacks from each IP address <br> |
| ResponseMinimumDelaySeconds |  Optional minimum number of seconds before which a response (postback) is considered valid <br> |


## Methods

| Name | Description |
| --- | --- |
| [EmptyUserAddressCache()](#emptyuseraddresscache) |  Clears the user address cache <br> |
| [GetCopyOfUserAddressCache()](#getcopyofuseraddresscache) |  Returns a copy of the user address cache <br> |
| [IsValid()](#isvalid) |  Returns whether or not the user is valid <br> |
| [IsValid(state)](#isvalidstate) |  Returns whether or not the user is valid <br> |


## Events

| Name | Description |
| --- | --- |
| GenerateChallengeAndResponse |  An optional EventHandler providing a custom implementation of the challenge/response code <br> |


## Methods

### EmptyUserAddressCache()

 Clears the user address cache 

### GetCopyOfUserAddressCache()

 Returns a copy of the user address cache 

### IsValid(state)

 Returns whether or not the user is valid 

_Params:_

* **state**
    * _Type:_ NoBotState
    * _Description:_ NoBot state


### IsValid()

 Returns whether or not the user is valid 