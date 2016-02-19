


# Seadragon ([demo](http://ajaxcontroltoolkit.devexpress.com/Seadragon/Seadragon.aspx))

 The SeaDragon control can be used for viewing images in an interactive manner. Use the mouse to pan and zoom around an image. 



## Properties

| Name | Description |
| --- | --- |
| AlwaysBlend |  Determines whether or not tiles should always blend in and out, not just when they're first loaded. Default is false <br> |
| AnimationTime |  The amount of time in seconds during which animations should last. Default is \1\.5 <br> |
| AutoHideControls |  Determines whether or not controls should be automatically hidden when the user mover the mouse away from the viewer and the image has stopped animating. Default is true <br> |
| BlendTime |  The amount of time in seconds when new tiles' blend changes from transparent to opaque. Default is 0.5 <br> |
| clickDistThreshold |  The maximum number of pixels the mouse can move between a mousedown and mouseup for an action to be considered as a quick click. Default is 5 <br> |
| ClickTimeThreshold |  The maximum number of milliseconds that can pass between a mousedown and mouseup for an action to be considered as a quick click. Default is 200 <br> |
| Controls |  A collection of controls <br> |
| ControlsCollection |  A collection of SeaDragon controls <br> |
| ImageLoaderLimit |  The maximum number of concurrent image downloads that can be performed by each viewer. Default is 2 <br> |
| ImmediateRender |  Determines whether or not the most appropriate tiles should always be rendered before any low-resolution tiles are rendered. The sharpening effect is lost, and instead a visible tiling effect occurs. Default is false <br> |
| MaxImageCacheCount |  Maximum number of cached images <br> |
| MaxZoomPixelRatio |  Maximum pixel ratio (screen pixel to content pixel) that can be obtained by zooming in. Default is 4 <br> |
| MinPixelRatio |  Minimum pixel ratio <br> |
| MinZoomDimension |  Minimum size (in screen pixels) of any dimension that can be obtained by zooming out. Default is 16 <br> |
| MouseNavEnabled |  Determines whether or not mouse navigation is enabled <br> |
| OnClientAnimation |  The name of a JavaScript function executed on animation on the client side <br> |
| OnClientAnimationEnd |  The name of a JavaScript function executed on the client side when animation ends <br> |
| OnClientAnimationStart |  The name of a JavaScript function executed on the client side when animation starts <br> |
| OnClientError |  The name of a JavaScript function executed on the client side when the error event occurs <br> |
| OnClientIgnore |  The name of a JavaScript function executed on the client side when the ignore event occurs <br> |
| OnClientOpen |  The name of a JavaScript function executed on the client side after an image is opened <br> |
| OnClientResize |  The name of a JavaScript function executed on the client side when an image is resized <br> |
| OverlaysCollection |  A collection of overlays <br> |
| ShowNavigationControl |  Determines whether or not navigation buttons should be shown <br> |
| SourceUrl |  A path for all UI images. It can be absolute or relative. If it is relative, it must be relative to an HTML page. This value change will affect only new viewers. Default is img <br> |
| SpringStiffness |  Determines how sharply springs used for animation move. Default is 5.0 <br> |
| VisibilityRatio |  The minimum portion of the viewport that must show visible content in both dimensions. Default is 0.1 <br> |
| WrapHorizontal |  Determines whether or not the control uses horizontal wrapping <br> |
| WrapVertical |  Determines whether or not the control uses vertical wrapping <br> |
| ZoomPerClick |  The factor by which images should zoom in on being clicked. Default is 2 <br> |
| ZoomPerSecond |  The factor by which images should zoom in each second the zoom buttons are held down. Default is 2 <br> |


# Viewer ([demo](http://ajaxcontroltoolkit.devexpress.com/Viewer/Viewer.aspx))





## Client properties

| Name | Description |
| --- | --- |
| [alwaysBlend](#alwaysblend) |  Determines whether or not tiles should always blend in and out, not just when they're first loaded. Default is false <br> |
| [animationTime](#animationtime) |  The amount of time in seconds that animations should last. Default is \1\.5 <br> |
| [autoHideControls](#autohidecontrols) |  Determines whether or not controls should be automatically hidden when a user moves the mouse away from the viewer and the image has stopped animating. Default is true <br> |
| [blendTime](#blendtime) |  The amount of time in seconds that new tiles take to blend from transparent to opaque. Default is 0.5 <br> |
| [clickDistThreshold](#clickdistthreshold) |  Maximum number of pixels the mouse can move between a mousedown and mouseup fo an action to be considered as a quick click. Default is 5 <br> |
| [clickTimeThreshold](#clicktimethreshold) |  Maximum number of milliseconds that can pass between a mousedown and mouseup for an action to be considered as a quick click. Default is 200 <br> |
| [controls](#controls) |  A list of controls <br> |
| [debugMode](#debugmode) |  Determines whether or not the debug mode is enabled <br> |
| [imageLoaderLimit](#imageloaderlimit) |  Maximum number of concurrent image downloads that can be performed by each viewer. Default is 2 <br> |
| [immediateRender](#immediaterender) |  Determines whether or not the most appropriate tiles should always be rendered before any low-resolution tiles are rendered. The sharpening effect is lost, and instead a visible tiling effect occurs. Default is false <br> |
| [maxImageCacheCount](#maximagecachecount) |  Maximum number of cached images <br> |
| [maxZoomPixelRatio](#maxzoompixelratio) |  Maximum pixel ratio (screen pixel to content pixel) that can be obtained from zooming in. Default is 4 <br> |
| [minPixelRatio](#minpixelratio) |  Minimum pixel ratio <br> |
| [minZoomDimension](#minzoomdimension) |  Minimum size (in screen pixels) of a dimension that can be obtained from zooming out. Default is 16 <br> |
| [mouseNavEnabled](#mousenavenabled) |  Determines whether or not mouse navigation is enabled <br> |
| [overlays](#overlays) |  A list of overlay controls <br> |
| [prefixUrl](#prefixurl) |  Prefix URL <br> |
| [showNavigationControl](#shownavigationcontrol) |  Determines whether or not navigation buttons should be shown <br> |
| [springStiffness](#springstiffness) |  Determines how sharply springs used for animations move. Default is 5.0 <br> |
| [visibilityRatio](#visibilityratio) |  Minimum portion of the viewport that must show visible content in both dimensions. Default is 0.1 <br> |
| [wrapHorizontal](#wraphorizontal) |  Determines whether or not the control uses horizontal wrapping <br> |
| [wrapVertical](#wrapvertical) |  Determines whether or not the control uses vertical wrapping <br> |
| [xmlPath](#xmlpath) |  An XML path <br> |
| [zoomPerClick](#zoomperclick) |  The factor by which images should zoom in on being clicked. Default is 2 <br> |
| [zoomPerSecond](#zoompersecond) |  The factor by which images should zoom in each second the zoom buttons are held down. Default is 2 <br> |


## Client methods

| Name | Description |
| --- | --- |
| [getNavControl()](#getnavcontrol) |  Returns a navigation control of the viewer <br> |


## Client events

| Name | Description |
| --- | --- |
| [animationend](#animationend) |  Fires when animation ends <br> |
| [animationstart](#animationstart) |  Fires when animation starts <br> |
| [error](#error) |  Fires when the error occurs <br> |
| [ignore](#ignore) |  Fires when the ignore event occurs <br> |
| [open](#open) |  Fires when the viewer opens <br> |
| [resize](#resize) |  Fires on viewer resizing <br> |


## Client properties

### xmlPath

 An XML path 

_Getter name:_ get_xmlPath()<br>_Setter name:_ set_xmlPath(value)

### debugMode

 Determines whether or not the debug mode is enabled 

_Getter name:_ get_debugMode()<br>_Setter name:_ set_debugMode(value)

### animationTime

 The amount of time in seconds that animations should last. Default is \1\.5 

_Getter name:_ get_animationTime()<br>_Setter name:_ set_animationTime(value)

### blendTime

 The amount of time in seconds that new tiles take to blend from transparent to opaque. Default is 0.5 

_Getter name:_ get_blendTime()<br>_Setter name:_ set_blendTime(value)

### alwaysBlend

 Determines whether or not tiles should always blend in and out, not just when they're first loaded. Default is false 

_Getter name:_ get_alwaysBlend()<br>_Setter name:_ set_alwaysBlend(value)

### autoHideControls

 Determines whether or not controls should be automatically hidden when a user moves the mouse away from the viewer and the image has stopped animating. Default is true 

_Getter name:_ get_autoHideControl()<br>_Setter name:_ set_autoHideControl(value)

### immediateRender

 Determines whether or not the most appropriate tiles should always be rendered before any low-resolution tiles are rendered. The sharpening effect is lost, and instead a visible tiling effect occurs. Default is false 

_Getter name:_ get_immediateRender()<br>_Setter name:_ set_immediateRender(value)

### wrapHorizontal

 Determines whether or not the control uses horizontal wrapping 

_Getter name:_ get_wrapHorizontal()<br>_Setter name:_ set_wrapHorizontal(value)

### wrapVertical

 Determines whether or not the control uses vertical wrapping 

_Getter name:_ get_wrapVertical()<br>_Setter name:_ set_wrapVertical(value)

### minZoomDimension

 Minimum size (in screen pixels) of a dimension that can be obtained from zooming out. Default is 16 

_Getter name:_ get_minZoomDimension()<br>_Setter name:_ set_minZoomDimension(value)

### maxZoomPixelRatio

 Maximum pixel ratio (screen pixel to content pixel) that can be obtained from zooming in. Default is 4 

_Getter name:_ get_maxZoomPixelRation()<br>_Setter name:_ set_maxZoomPixelRation(value)

### visibilityRatio

 Minimum portion of the viewport that must show visible content in both dimensions. Default is 0.1 

_Getter name:_ get_visibilityRatio()<br>_Setter name:_ set_visibilityRatio(value)

### springStiffness

 Determines how sharply springs used for animations move. Default is 5.0 

_Getter name:_ get_springStiffness()<br>_Setter name:_ set_springStiffness(value)

### imageLoaderLimit

 Maximum number of concurrent image downloads that can be performed by each viewer. Default is 2 

_Getter name:_ get_imageLoaderLimit()<br>_Setter name:_ set_imageLoaderLimit(value)

### clickTimeThreshold

 Maximum number of milliseconds that can pass between a mousedown and mouseup for an action to be considered as a quick click. Default is 200 

_Getter name:_ get_clickTimeThreshold()<br>_Setter name:_ set_clickTimeThreshold(value)

### clickDistThreshold

 Maximum number of pixels the mouse can move between a mousedown and mouseup fo an action to be considered as a quick click. Default is 5 

_Getter name:_ get_clickDistThreshold()<br>_Setter name:_ set_clickDistThreshold(value)

### zoomPerClick

 The factor by which images should zoom in on being clicked. Default is 2 

_Getter name:_ get_zoomPerClick()<br>_Setter name:_ set_zoomPerClick(value)

### zoomPerSecond

 The factor by which images should zoom in each second the zoom buttons are held down. Default is 2 

_Getter name:_ get_zoomPerSecond()<br>_Setter name:_ set_zoomPerSecond(value)

### maxImageCacheCount

 Maximum number of cached images 

_Getter name:_ get_maxImageCacheCount()<br>_Setter name:_ set_maxImageCacheCount(value)

### showNavigationControl

 Determines whether or not navigation buttons should be shown 

_Getter name:_ get_showNavigationControl()<br>_Setter name:_ set_showNavigationControl(value)

### minPixelRatio

 Minimum pixel ratio 

_Getter name:_ get_minPixelRatio()<br>_Setter name:_ set_minPixelRatio(value)

### mouseNavEnabled

 Determines whether or not mouse navigation is enabled 

_Getter name:_ get_mouseNavEnabled()<br>_Setter name:_ set_mouseNavEnabled(value)

### controls

 A list of controls 

_Getter name:_ get_controls()<br>_Setter name:_ set_controls(value)

### overlays

 A list of overlay controls 

_Getter name:_ get_overlays()<br>_Setter name:_ set_overlays(value)

### prefixUrl

 Prefix URL 

_Getter name:_ get_prefixUrl()<br>_Setter name:_ set_prefixUrl(value)

## Client methods

### getNavControl()

 Returns a navigation control of the viewer 

## Client events

### open

 Fires when the viewer opens 

_Add event handler method:_ add_open(handler)<br>_Remove event handler method:_ remove_open(handler)



### error

 Fires when the error occurs 

_Add event handler method:_ add_error(handler)<br>_Remove event handler method:_ remove_error(handler)



### ignore

 Fires when the ignore event occurs 

_Add event handler method:_ add_ignore(handler)<br>_Remove event handler method:_ remove_ignore(handler)



### resize

 Fires on viewer resizing 

_Add event handler method:_ add_resize(handler)<br>_Remove event handler method:_ remove_resize(handler)



### animationstart

 Fires when animation starts 

_Add event handler method:_ add_animationstart(handler)<br>_Remove event handler method:_ remove_animationstart(handler)



### animationend

 Fires when animation ends 

_Add event handler method:_ add_animationend(handler)<br>_Remove event handler method:_ remove_animationend(handler)



# Viewport ([demo](http://ajaxcontroltoolkit.devexpress.com/Viewport/Viewport.aspx))





## Client methods

| Name | Description |
| --- | --- |
| [getAspectRatio()](#getaspectratio) |  Returns viewport aspect ratio <br> |
| [getBounds()](#getbounds) |  Returns viewport bounds <br> |
| [getCenter()](#getcenter) |  Returns viewport center point <br> |
| [getContainerSize()](#getcontainersize) |  Returns viewport container size <br> |
| [getZoom()](#getzoom) |  Returns viewport current zoom level <br> |


## Client methods

### getAspectRatio()

 Returns viewport aspect ratio 

### getContainerSize()

 Returns viewport container size 

### getBounds()

 Returns viewport bounds 

### getCenter()

 Returns viewport center point 

### getZoom()

 Returns viewport current zoom level 