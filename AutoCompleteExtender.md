[Demo Page](http://ajaxcontroltoolkit.devexpress.com/AutoComplete/AutoComplete.aspx)

 AutoComplete extends any ASP.NET TextBox control. It associates that control with a popup panel to display words that begin with the prefix that is entered into the text box. 



## Properties

| Name | Description |
| --- | --- |
| CompletionInterval |  Time in milliseconds when the timer will kick in to get suggestions using the web service. The default is 1000 <br> |
| CompletionListCssClass |  A CSS class that will be used to style the completion list flyout. <br> |
| CompletionListElementID |  ID of an element that will serve as the completion list. <br>_**Remarks:**_ _Deprecated. Use the default flyout and style that using the CssClass properties._ |
| CompletionListHighlightedItemCssClass |  A CSS class that will be used to style a highlighted item in the autocomplete list. <br> |
| CompletionListItemCssClass |  A CSS class that will be used to style an item in the autocomplete list. <br> |
| CompletionSetCount |  A number of suggestions to be provided. The default is 10 <br> |
| ContextKey |  User/page specific context provided to an optional overload of the web method described by ServiceMethod/ServicePath. If the context key is used, it should have the same signature with an additional parameter named contextKey of a string type. <br> |
| DelimiterCharacters |  The character(s) used to separate words for autocomplete <br> |
| EnableCaching |  A flag to denote whether client-side caching is enabled. The default is true. <br> |
| FirstRowSelected |  Determines if the first row of the Search Results is selected by default. The default is false. <br> |
| MinimumPrefixLength |  Minimum length of text before the webservice provides suggestions. The default is 3 <br> |
| OnClientHidden |  A handler attached to the client-side hidden event <br> |
| OnClientHiding |  A handler attached to the client-side hiding event <br> |
| OnClientItemOut |  A handler attached to the client-side itemOut event <br> |
| OnClientItemOver |  A handler attached to the client-side itemOver event <br> |
| OnClientItemSelected |  A handler attached to the client-side itemSelected event <br> |
| OnClientPopulated |  A handler attached to the client-side populated event <br> |
| OnClientPopulating |  A handler attached to the client-side populating event <br> |
| OnClientShowing |  A handler attached to the client-side showing event <br> |
| OnClientShown |  A handler attached to the client-side shown event <br> |
| OnHide |  OnHide animation <br> |
| OnShow |  OnShow animation <br> |
| ServiceMethod |  The web service method to be called <br> |
| ServicePath |  The path to the web service that the extender will pull the word/sentence completions from. If this is not provided, the service method should be a page method. <br> |
| ShowOnlyCurrentWordInCompletionListItem |  If delimiter characters are specified and ShowOnlyCurrentWordInCompletionListItem is set to true, then the completion list displays suggestions just for the current word, otherwise, it displays the whole string that will show up in the TextBox if that item is selected, which is the current default. The default is false. <br> |
| UseContextKey |  Whether or not the ContextKey property should be used. This will be automatically enabled if the ContextKey property is ever set (on either the client or the server). If the context key is used, it should have the same signature with an additional parameter named contextKey of a string type. <br> |


## Methods

| Name | Description |
| --- | --- |
| [CreateAutoCompleteItem(text, value)](#createautocompleteitemtext-value) |  Creates a serialized JSON object representing a text/value pair that can be returned by the webservice <br> |


## Client properties

| Name | Description |
| --- | --- |
| [completionInterval](#completioninterval) |  Auto completion timer interval in milliseconds. The default is 1000 <br> |
| [completionList](#completionlist) |  List dom element <br> |
| [completionListCssClass](#completionlistcssclass) |  A CSS class name that will be used to style the completion list element. <br> |
| [completionListElementID](#completionlistelementid) |  ID of the completion div element <br> |
| [completionListItemCssClass](#completionlistitemcssclass) |  A CSS class name that will be used to style an item in the completion list. <br> |
| [completionSetCount](#completionsetcount) |  Maximum completion set size. The default is 10 <br> |
| [contextKey](#contextkey) |  User/page specific context provided to an optional overload of the web method described by ServiceMethod/ServicePath. If the context key is used, it should have the same signature with an additional parameter named contextKey of a string type. <br> |
| [delimiterCharacters](#delimitercharacters) |  The character(s) used to seperate words for autocomplete <br> |
| [enableCaching](#enablecaching) |  Whether suggestions retrieved from the webservice should be cached <br> |
| [firstRowSelected](#firstrowselected) |  A flag to determine if the first option in the flyout is selected or not. The default is false <br> |
| [get_onHide](#get_onhide) |  Generic OnHide Animation's JSON definition <br> |
| [highlightedItemCssClass](#highlighteditemcssclass) |  A CSS class name that will be used to style a highlighted item in the list. <br> |
| [isMultiWord](#ismultiword) |  Whether the behavior is currently in multi-word mode <br> |
| [minimumPrefixLength](#minimumprefixlength) |  Minimum text prefix length required to call the webservice. The default is 3 <br> |
| [onHideBehavior](#onhidebehavior) |  Generic OnHide Animation's behavior <br> |
| [onShow](#onshow) |  Generic OnShow Animation's JSON definition <br> |
| [onShowBehavior](#onshowbehavior) |  Generic OnShow Animation's behavior <br> |
| [serviceMethod](#servicemethod) |  Web service method <br> |
| [servicePath](#servicepath) |  Web service url <br> |
| [showOnlyCurrentWordInCompletionListItem](#showonlycurrentwordincompletionlistitem) |  If Delimiter characters are specified and showOnlyCurrentWordInCompletionListItem is set to true, then the completion list displays suggestions just for the current word, otherwise, it displays the whole string that will show up in the TextBox if that item is selected, which is the current default. The default is false <br> |
| [useContextKey](#usecontextkey) |  Whether or not the ContextKey property should be used. This will be automatically enabled if the ContextKey property is ever set (on either the client or the server). If the context key is used, it should have the same signature with an additional parameter named contextKey of a string type. The default is false <br> |


## Client methods

| Name | Description |
| --- | --- |
| [hidePopup()](#hidepopup) |  Hides the completion list popup <br> |
| [onHide()](#onhide) |  Play the OnHide animation <br> |
| [onShow()](#onshow) |  Play the OnShow animation <br> |
| [showPopup()](#showpopup) |  Shows the completion list popup <br> |


## Client events

| Name | Description |
| --- | --- |
| [hidden](#hidden) |  Occurs when a control is hidden. <br> |
| [hiding](#hiding) |  Occurs when a control is hiding. <br> |
| [itemOut](#itemout) |  Occurs when the mouse cursor is out of the item. <br> |
| [itemOver](#itemover) |  Occurs when the mouse cursor is over item. <br> |
| [itemSelected](#itemselected) |  Occurs when an item is selected. <br> |
| [populated](#populated) |  Occurs when a control is populated. <br> |
| [populating](#populating) |  Occurs when a control is populating. <br> |
| [showing](#showing) |  Occurs when a control is showing. <br> |
| [shown](#shown) |  Occurs when a control is shown. <br> |


## Client properties

### completionInterval

 Auto completion timer interval in milliseconds. The default is 1000 

_Getter name:_ get_completionInterval()<br>_Setter name:_ set_completionInterval(value)

### completionList

 List dom element 

_Getter name:_ get_completionList()<br>_Setter name:_ set_completionList(value)

### completionListCssClass

 A CSS class name that will be used to style the completion list element. 

_Getter name:_ get_completionListCssClass()<br>_Setter name:_ set_completionListCssClass(value)

### completionListElementID

 ID of the completion div element 

_Getter name:_ get_completionListElementID()<br>_Setter name:_ set_completionListElementID(value)

### completionListItemCssClass

 A CSS class name that will be used to style an item in the completion list. 

_Getter name:_ get_completionListItemCssClass()<br>_Setter name:_ set_completionListItemCssClass(value)

### completionSetCount

 Maximum completion set size. The default is 10 

_Getter name:_ get_completionSetCount()<br>_Setter name:_ set_completionSetCount(value)

### contextKey

 User/page specific context provided to an optional overload of the web method described by ServiceMethod/ServicePath. If the context key is used, it should have the same signature with an additional parameter named contextKey of a string type. 

_Getter name:_ get_contextKey()<br>_Setter name:_ set_contextKey(value)

### delimiterCharacters

 The character(s) used to seperate words for autocomplete 

_Getter name:_ get_delimiterCharacters()<br>_Setter name:_ set_delimiterCharacters(value)

### enableCaching

 Whether suggestions retrieved from the webservice should be cached 

_Getter name:_ get_enableCaching()<br>_Setter name:_ set_enableCaching(value)

### firstRowSelected

 A flag to determine if the first option in the flyout is selected or not. The default is false 

_Getter name:_ get_firstRowSelected()<br>_Setter name:_ set_firstRowSelected(value)

### get_onHide

 Generic OnHide Animation's JSON definition 

_Getter name:_ get_onHide()<br>_Setter name:_ set_onHide(value)

### highlightedItemCssClass

 A CSS class name that will be used to style a highlighted item in the list. 

_Getter name:_ get_highlightedItemCssClass()<br>_Setter name:_ set_highlightedItemCssClass(value)

### isMultiWord

 Whether the behavior is currently in multi-word mode 

_Getter name:_ get_isMultiword()

### minimumPrefixLength

 Minimum text prefix length required to call the webservice. The default is 3 

_Getter name:_ get_minimumPrefixLength()<br>_Setter name:_ set_minimumPrefixLength(value)

### onHideBehavior

 Generic OnHide Animation's behavior 

_Getter name:_ get_onHideBehavior()

### onShow

 Generic OnShow Animation's JSON definition 

_Getter name:_ get_onShow()<br>_Setter name:_ set_onShow(value)

### onShowBehavior

 Generic OnShow Animation's behavior 

_Getter name:_ get_onShowBehavior()

### serviceMethod

 Web service method 

_Getter name:_ get_serviceMethod()<br>_Setter name:_ set_serviceMethod(value)

### servicePath

 Web service url 

_Getter name:_ get_servicePath()<br>_Setter name:_ set_servicePath(value)

### showOnlyCurrentWordInCompletionListItem

 If Delimiter characters are specified and showOnlyCurrentWordInCompletionListItem is set to true, then the completion list displays suggestions just for the current word, otherwise, it displays the whole string that will show up in the TextBox if that item is selected, which is the current default. The default is false 

_Getter name:_ get_showOnlyCurrentWordInCompletionListItem()<br>_Setter name:_ set_showOnlyCurrentWordInCompletionListItem(value)

### useContextKey

 Whether or not the ContextKey property should be used. This will be automatically enabled if the ContextKey property is ever set (on either the client or the server). If the context key is used, it should have the same signature with an additional parameter named contextKey of a string type. The default is false 

_Getter name:_ get_useContextKey()<br>_Setter name:_ set_useContextKey(value)

## Methods

### CreateAutoCompleteItem(text, value)

 Creates a serialized JSON object representing a text/value pair that can be returned by the webservice 

_Params:_

* **text**
    * _Type:_ String
    * _Description:_ Text part


* **value**
    * _Type:_ String
    * _Description:_ Value part


## Client methods

### hidePopup()

 Hides the completion list popup 

### onHide()

 Play the OnHide animation 

### onShow()

 Play the OnShow animation 

### showPopup()

 Shows the completion list popup 

## Client events

### hidden

 Occurs when a control is hidden. 

_Add event handler method:_ add_hidden(handler)<br>_Remove event handler method:_ remove_hidden(handler)<br>_Raise event method:_ raise_hidden()



### hiding

 Occurs when a control is hiding. 

_Add event handler method:_ add_hiding(handler)<br>_Remove event handler method:_ remove_hiding(handler)<br>_Raise event method:_ raise_hiding()



### itemOut

 Occurs when the mouse cursor is out of the item. 

_Add event handler method:_ add_itemOut(handler)<br>_Remove event handler method:_ remove_itemOut(handler)<br>_Raise event method:_ raise_itemOut()



### itemOver

 Occurs when the mouse cursor is over item. 

_Add event handler method:_ add_itemOver(handler)<br>_Remove event handler method:_ remove_itemOver(handler)<br>_Raise event method:_ raise_itemOver()



### itemSelected

 Occurs when an item is selected. 

_Add event handler method:_ add_itemSelected(handler)<br>_Remove event handler method:_ remove_itemSelected(handler)<br>_Raise event method:_ raise_itemSelected()



### populated

 Occurs when a control is populated. 

_Add event handler method:_ add_populated(handler)<br>_Remove event handler method:_ remove_populated(handler)<br>_Raise event method:_ raise_populated()



### populating

 Occurs when a control is populating. 

_Add event handler method:_ add_populating(handler)<br>_Remove event handler method:_ remove_populating(handler)<br>_Raise event method:_ raise_populating()



### showing

 Occurs when a control is showing. 

_Add event handler method:_ add_showing(handler)<br>_Remove event handler method:_ remove_showing(handler)<br>_Raise event method:_ raise_showing()



### shown

 Occurs when a control is shown. 

_Add event handler method:_ add_shown(handler)<br>_Remove event handler method:_ remove_shown(handler)<br>_Raise event method:_ raise_shown()


