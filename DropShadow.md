


# DropShadowExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/DropShadow/DropShadow.aspx))

 DropShadow is an extender that applies drop shadow to an ASP.NET Panel control. 



## Properties

| Name | Description |
| --- | --- |
| Opacity |  The opacity of the shadow, from 0 (transparent - no shadow rendered) to 1.0, which is fully opaque black. <br>_**Remarks:**_ _The default is .5._ |
| Radius |  Specifies the radius of rounded corners in pixels. <br> |
| Rounded |  A Boolean value that specifies whether or not corners of the target and drop shadow should be rounded. <br> |
| TrackPosition |  Determines whether or not the DropShadow tracks position or size changes of the panel it is targeting. <br>_**Remarks:**_ _This is false by default. If true, DropShadowBehavior uses a timer to poll for the position of its target, so don't turn it on unless it's needed._ |
| Width |  The shadow width on each side in pixels. <br>_**Remarks:**_ _The default is 5._ |


## Client properties

| Name | Description |
| --- | --- |
| [opacity](#opacity) |  A number that represents the opacity of the drop shadow from 0 (fully transparent) to 1.0 (fully opaque). <br> |
| [radius](#radius) |  An integer that specifies the radius of rounded corners in pixels. <br> |
| [rounded](#rounded) |  A Boolean value that specifies whether or not corners of the target and drop shadow should be rounded. <br> |
| [trackPosition](#trackposition) |  A Boolean value that specifies whether the drop shadow should track the position of the panel to which it is attached. <br> |
| [trackPositionDelay](#trackpositiondelay) |  A number that specifies the length of the timer interval that is used when tracking the targer position. <br> |
| [width](#width) |  An integer that specifies the drop shadow width in pixels. <br> |


## Client methods

| Name | Description |
| --- | --- |
| [setShadow(force, norecurse)](#setshadowforce-norecurse) |  Draws shadow around the control. <br> |


## Client properties

### opacity

 A number that represents the opacity of the drop shadow from 0 (fully transparent) to 1.0 (fully opaque). 

_**Remarks:**_ _The default is .5._

_Getter name:_ get_opacity()<br>_Setter name:_ set_opacity(value)

### rounded

 A Boolean value that specifies whether or not corners of the target and drop shadow should be rounded. 

_Getter name:_ get_rounded()<br>_Setter name:_ set_rounded(value)

### radius

 An integer that specifies the radius of rounded corners in pixels. 

_Getter name:_ get_radius()<br>_Setter name:_ set_radius(value)

### width

 An integer that specifies the drop shadow width in pixels. 

_**Remarks:**_ _The default is 5._

_Getter name:_ get_width()<br>_Setter name:_ set_width(value)

### trackPositionDelay

 A number that specifies the length of the timer interval that is used when tracking the targer position. 

_Getter name:_ get_trackPositionDelay()<br>_Setter name:_ set_trackPositionDelay(value)

### trackPosition

 A Boolean value that specifies whether the drop shadow should track the position of the panel to which it is attached. 

_**Remarks:**_ _Set this property to true if the panel is absolutely positioned or if it might move at runtime. The default is false._

_Getter name:_ get_trackPosition()<br>_Setter name:_ set_trackPosition(value)

## Client methods

### setShadow(force, norecurse)

 Draws shadow around the control. 

_**Remarks:**_ _This function does most part of work when positioning and sizing the shadow. It caches values to avoid extra work. It's called on a timer so we need to keep its weight light._

_Params:_

* **force**
    * _Type:_ Boolean
    * _Description:_ Whether to force the bounds change.


* **norecurse**
    * _Type:_ Boolean
    * _Description:_ Whether to recurse if we need to recreate the shadow div
