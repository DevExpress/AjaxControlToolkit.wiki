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
    * Action
        * [[EnableAction]]
        * [[HideAction]]
        * [[StyleAction]]
        * [[OpacityAction]]
        * [[ScriptAction]]



# Action (inherits [[Animation]])

 Action is a base class for all "non-animating" animations that provides empty implementations for abstract methods and adds a doAction method that will be called to perform the action's operation. While regular animations perform an operation in a sequence of small steps spread over an interval, the actions perform a single operation instantaneously. By default, all actions have a duration of zero. The actions are very useful for defining complex animations. 



## Client methods

| Name | Description |
| --- | --- |
| [constructor(target, duration, fps)](#constructortarget-duration-fps) | <br> |
| [doAction()](#doaction) |  The doAction method must be implemented by all actions. <br> |
| [getAnimatedValue()](#getanimatedvalue) |  Empty implementation of required abstract method. <br> |
| [onEnd()](#onend) |  Calls the doAction method when the animation completes. <br> |
| [setValue()](#setvalue) |  Empty implementation of required abstract method. <br> |


## Client methods

### constructor(target, duration, fps)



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


### doAction()

 The doAction method must be implemented by all actions. 

### getAnimatedValue()

 Empty implementation of required abstract method. 

### onEnd()

 Calls the doAction method when the animation completes. 

### setValue()

 Empty implementation of required abstract method. 
