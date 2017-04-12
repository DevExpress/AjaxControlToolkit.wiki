* [[Animation]]
    * [[ParentAnimation]]
        * [[ParallelAnimation]]
        * [[SequenceAnimation]]
        * [[SelectionAnimation]]
            * [[ConditionAnimation]]
            * [[CaseAnimation]]
    * [[FadeAnimation]]
        * [[FadeInAnimation]]
        * [[FadeOutAnimation]]
            * [[PulseAnimation]]
    * [[PropertyAnimation]]
        * [[DiscreteAnimation]]
        * [[InterpolatedAnimation]]
            * ColorAnimation
            * [[LengthAnimation]]
            * [[MoveAnimation]]
            * [[ResizeAnimation]]
    * [[ScaleAnimation]]
    * [[Action]]
        * [[EnableAction]]
        * [[HideAction]]
        * [[StyleAction]]
        * [[OpacityAction]]
        * [[ScriptAction]]



# ColorAnimation (inherits [[InterpolatedAnimation]])

 The ColorAnimation transitions the value of the property between two colors (although it does ignore the alpha channel). The colors must be 7-character hex strings (like \#246ACF). 



## Client properties

| Name | Description |
| --- | --- |
| [endValue](#endvalue) |  Ending color of the transition formatted as a 7-character hex string (like \#246ACF). <br> |
| [startValue](#startvalue) |  Starting color of the transition formatted as a 7-character hex string (like \#246ACF). <br> |


## Client methods

| Name | Description |
| --- | --- |
| [constructor(target, duration, fps, property, propertyKey, startValue, endValue)](#constructortarget-duration-fps-property-propertykey-startvalue-endvalue) | <br> |
| [getAnimatedValue(percentage)](#getanimatedvaluepercentage) |  Get the interpolated color values. <br> |
| [getRGB(color)](#getrgbcolor) |  Convert the color to an RGB triplet. <br> |
| [onStart()](#onstart) |  Determine which dimensions of color will be animated. <br> |
| [toColor(red, green, blue)](#tocolorred-green-blue) |  Convert an RBG triplet into a 7-character hex string (like \#246ACF). <br> |


## Client properties

### endValue

 Ending color of the transition formatted as a 7-character hex string (like \#246ACF). <br>_Setter name:_ set_startValue(value)

### startValue

 Starting color of the transition formatted as a 7-character hex string (like \#246ACF). <br>_Setter name:_ set_startValue(value)

## Client methods

### constructor(target, duration, fps, property, propertyKey, startValue, endValue)



_Params:_

* **target**
    * _Type:_ Object
    * _Description:_ Length of the animation in seconds. The default is 1.


* **duration**
    * _Type:_ Number
    * _Description:_ Length of the animation in seconds. The default is 1.


* **fps**
    * _Type:_ Number
    * _Description:_ Number of steps per second. The default is 25.


* **property**
    * _Type:_ Object
    * _Description:_ Property of the target element to set when animating.


* **propertyKey**
    * _Type:_ Object
    * _Description:_ optional key of the property to be set (which indicates the value property[propertyKey], like style['backgroundColor']). Note that for the style property, the key must be in a JavaScript friendly format (i.e. backgroundColor instead of background-color).


* **startValue**
    * _Type:_ Object
    * _Description:_ Start of the range of values.


* **endValue**
    * _Type:_ Object
    * _Description:_ End of the range of values.


### getAnimatedValue(percentage)

 Get the interpolated color values. 

_Params:_

* **percentage**
    * _Type:_ Number
    * _Description:_ Percentage of the animation already complete.


### getRGB(color)

 Convert the color to an RGB triplet. 

_Params:_

* **color**
    * _Type:_ String
    * _Description:_ Color formatted as a 7-character hex string (like \#246ACF).


### onStart()

 Determine which dimensions of color will be animated. 

### toColor(red, green, blue)

 Convert an RBG triplet into a 7-character hex string (like \#246ACF). 

_Params:_

* **red**
    * _Type:_ Object
    * _Description:_ Value of the color's red dimension.


* **green**
    * _Type:_ Object
    * _Description:_ Value of the color's green dimension.


* **blue**
    * _Type:_ Object
    * _Description:_ Value of the color's blue dimension.

