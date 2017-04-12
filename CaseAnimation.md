* [[Animation]]
    * [[ParentAnimation]]
        * [[ParallelAnimation]]
        * [[SequenceAnimation]]
        * [[SelectionAnimation]]
            * [[ConditionAnimation]]
            * CaseAnimation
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
        * [[StyleAction]]
        * [[OpacityAction]]
        * [[ScriptAction]]



# CaseAnimation (inherits [[SelectionAnimation]])

 The CaseAnimation is used as a control structure to play a specific child animation depending on the result of executing the selectScript, which should return the index of the child animation to play (this is similar to the case or select statements in C\#/VB, etc.). If the provided index is outside the bounds of the child animations array (or if nothing was returned) then we will not play anything. 



## Client properties

| Name | Description |
| --- | --- |
| [selectScript](#selectscript) |  JavaScript that should evaluate to the index of the appropriate child animation to play. If this returns an index outside the bounds of the child animations array, then nothing is played. <br> |


## Client methods

| Name | Description |
| --- | --- |
| [constructor(target, duration, fps, animations, selectScript)](#constructortarget-duration-fps-animations-selectscript) | <br> |
| [getSelectedIndex()](#getselectedindex) |  Get the index of the animation that is selected to be played. If this returns an index outside the bounds of the child animations array, then nothing is played. <br> |


## Client properties

### selectScript

 JavaScript that should evaluate to the index of the appropriate child animation to play. If this returns an index outside the bounds of the child animations array, then nothing is played. 

_Getter name:_ get_selectScript()<br>_Setter name:_ set_selectScript(value)

## Client methods

### constructor(target, duration, fps, animations, selectScript)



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


* **animations**
    * _Type:_ Object
    * _Description:_ Array of child animations to be played.


* **selectScript**
    * _Type:_ Object
    * _Description:_ JavaScript that should evaluate to the index of the appropriate child animation to play. If this returns an index outside the bounds of the child animations array, then nothing is played.


### getSelectedIndex()

 Get the index of the animation that is selected to be played. If this returns an index outside the bounds of the child animations array, then nothing is played. 
