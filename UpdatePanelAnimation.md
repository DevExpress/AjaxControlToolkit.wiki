


# UpdatePanelAnimationExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/UpdatePanelAnimation/UpdatePanelAnimation.aspx))

 UpdatePanelAnimationExtender is an extender that allows you to play animations both while an UpdatePanel is updating and after its update is finished. The animations to be played are declaratively specified by using XML. 



## Properties

| Name | Description |
| --- | --- |
| AlwaysFinishOnUpdatingAnimation |  An optional property that makes sure the OnUpdated event will fire only after the onUpdating event is completed <br> |
| OnUpdated |  Generic animation played after the UpdatePanel has finished updating (but only if the UpdatePanel was changed) <br> |
| OnUpdating |  Generic animation played as when any UpdatePanel begins updating <br> |
| TriggerControlsClientID |  ClientID's of the trigger controls <br> |


## Methods

| Name | Description |
| --- | --- |
| [GetControl(id)](#getcontrolid) |  Returns the control specified by its ID <br> |
| [GetTargetControl()](#gettargetcontrol) |  Returns the UpdatePanel, whose updates are used to play animations (this is also the default target of animations) <br> |


## Client properties

| Name | Description |
| --- | --- |
| [alwaysFinishOnUpdatingAnimation](#alwaysfinishonupdatinganimation) |  An optional property that makes sure the OnUpdated event will fire only after the onUpdating event is completed <br> |
| [onUpdated](#onupdated) |  Generic animation played after the UpdatePanel has finished updating (but only if the UpdatePanel was changed) <br> |
| [onUpdatedBehavior](#onupdatedbehavior) |  Generic OnUpdated Animation's behavior <br> |
| [onUpdating](#onupdating) |  Generic animation played as when any UpdatePanel begins updating <br> |
| [onUpdatingBehavior](#onupdatingbehavior) |  Generic OnUpdating Animation's behavior <br> |
| [triggerControlsClientID](#triggercontrolsclientid) |  ClientIDs of the trigger controls <br> |


## Client properties

### onUpdating

 Generic animation played as when any UpdatePanel begins updating 

_Getter name:_ get_onUpdating()<br>_Setter name:_ set_onUpdating(value)

### onUpdatingBehavior

 Generic OnUpdating Animation's behavior 

_Getter name:_ get_onUpdatingBehavior()

### onUpdated

 Generic animation played after the UpdatePanel has finished updating (but only if the UpdatePanel was changed) 

_Getter name:_ get_onUpdated()<br>_Setter name:_ set_onUpdated(value)

### onUpdatedBehavior

 Generic OnUpdated Animation's behavior 

_Getter name:_ get_onUpdatedBehavior()

### alwaysFinishOnUpdatingAnimation

 An optional property that makes sure the OnUpdated event will fire only after the onUpdating event is completed 

_Getter name:_ get_alwaysFinishOnUpdatingAnimation()<br>_Setter name:_ set_alwaysFinishOnUpdatingAnimation(value)

### triggerControlsClientID

 ClientIDs of the trigger controls 

_Getter name:_ get_triggerControlsClientID()<br>_Setter name:_ set_triggerControlsClientID(value)

## Methods

### GetControl(id)

 Returns the control specified by its ID 

_Params:_

* **id**
    * _Type:_ Number
    * _Description:_ ID of the control


### GetTargetControl()

 Returns the UpdatePanel, whose updates are used to play animations (this is also the default target of animations) 