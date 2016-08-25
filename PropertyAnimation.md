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
    * PropertyAnimation
        * [[DiscreteAnimation]]
        * [[InterpolatedAnimation]]
            * [[ColorAnimation]]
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



# PropertyAnimation (inherits [[Animation]])

 The PropertyAnimation is a useful base animation that will assign the value from getAnimatedValue to a specified property. You can provide the name of a property alongside an optional propertyKey (which indicates the value property[propertyKey], like style['backgroundColor']). 



## Client properties

| Name | Description |
| --- | --- |
| [property](#property) |  Property of the target element to set when animating. <br> |
| [propertyKey](#propertykey) |  Optional key of the property to be set (which indicates the value property[propertyKey], like style['backgroundColor']). Note that for the style property, the key must be in a JavaScript friendly format (i.e. backgroundColor instead of background-color). <br> |


## Client methods

| Name | Description |
| --- | --- |
| [.ctor(target, duration, fps, property, propertyKey)](#ctortarget-duration-fps-property-propertykey) | <br> |
| [getValue()](#getvalue) |  Get the current value from the property. <br> |
| [onStart()](#onstart) |  The onStart method is called just before the animation is played each time. <br> |
| [setValue(value)](#setvaluevalue) |  Set the current value of the property. <br> |


## Client properties

### property

 Property of the target element to set when animating. 

_Getter name:_ get_property()<br>_Setter name:_ set_property(value)

### propertyKey

 Optional key of the property to be set (which indicates the value property[propertyKey], like style['backgroundColor']). Note that for the style property, the key must be in a JavaScript friendly format (i.e. backgroundColor instead of background-color). 

_Getter name:_ get_propertyKey()<br>_Setter name:_ set_propertyKey(value)

## Client methods

### .ctor(target, duration, fps, property, propertyKey)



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


### onStart()

 The onStart method is called just before the animation is played each time. 

### setValue(value)

 Set the current value of the property. 

_Params:_

* **value**
    * _Type:_ Object
    * _Description:_ Value to set.


### getValue()

 Get the current value from the property. 
