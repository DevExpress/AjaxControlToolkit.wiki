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
            * [[ColorAnimation]]
            * [[LengthAnimation]]
            * [[MoveAnimation]]
            * [[ResizeAnimation]]
    * [[ScaleAnimation]]
    * [[Action]]
        * [[EnableAction]]
        * [[HideAction]]
        * StyleAction
        * [[OpacityAction]]
        * [[ScriptAction]]



# StyleAction (inherits [[Action]])

 The StyleAction is used to set a particular attribute of the target's style. 



## Client properties

| Name | Description |
| --- | --- |
| [attribute](#attribute) |  Style attribute to set (this must be in a JavaScript friendly format, i.e. backgroundColor instead of background-color). <br> |
| [value](#value) |  The attribute's value. <br> |


## Client methods

| Name | Description |
| --- | --- |
| [constructor(target, duration, fps, attribute, value)](#constructortarget-duration-fps-attribute-value) | <br> |
| [doAction()](#doaction) |  Assigns the value to the style's attribute. <br> |


## Client properties

### attribute

 Style attribute to set (this must be in a JavaScript friendly format, i.e. backgroundColor instead of background-color). 

_Getter name:_ get_attribute()<br>_Setter name:_ set_attribute(value)

### value

 The attribute's value. 

_Getter name:_ get_value()<br>_Setter name:_ set_value(value)

## Client methods

### constructor(target, duration, fps, attribute, value)



_Params:_

* **target**
    * _Type:_ Object
    * _Description:_ Target of the animation.


* **duration**
    * _Type:_ Number
    * _Description:_ Length of the animation in seconds. The default is 1.


* **fps**
    * _Type:_ Number
    * _Description:_ Number of steps per second. The default is 25.


* **attribute**
    * _Type:_ String
    * _Description:_ Style attribute to set (this must be in a JavaScript friendly format, i.e. backgroundColor instead of background-color).


* **value**
    * _Type:_ Object
    * _Description:_ Value to set the attribute.


### doAction()

 Assigns the value to the style's attribute. 
