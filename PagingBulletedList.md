


# PagingBulletedListExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/PagingBulletedList/PagingBulletedList.aspx))

 PagingBulletedList is an ASP.NET AJAX extender that can be attached to an ASP.NET BulletedList control and provide client-side sorted paging. It is very flexible and lets you specify either the number of characters used in the heading indices or the maximum number of items to display per index. If the input is not sorted (either on the server or client), it will generate more header indices but still function appropriately. 



## Properties

| Name | Description |
| --- | --- |
| ClientSort |  Determines whether or not items should be sorted on the client side <br> |
| Height |  Bulleted list height <br> |
| IndexSize |  The number of characters in index headings (ignored if MaxItemPerPage is set) <br> |
| MaxItemPerPage |  Maximum number of items per page (ignores the IndexSize property) <br> |
| SelectIndexCssClass |  A CSS class for the selected index <br> |
| Separator |  Separator text to be placed between indices <br> |
| UnselectIndexCssClass |  A CSS class for indices that aren't selected <br> |


## Client properties

| Name | Description |
| --- | --- |
| [clientSort](#clientsort) |  Determines whether or not items should be sorted on the client side <br> |
| [height](#height) |  Bulleted list height <br> |
| [indexSize](#indexsize) |  The number of characters in the index headings (ignored if MaxItemPerPage is set) <br> |
| [maxItemPerPage](#maxitemperpage) |  Maximum number of items per page (ignores the IndexSize property) <br> |
| [selectIndexCssClass](#selectindexcssclass) |  A CSS class for the selected index <br> |
| [separator](#separator) |  Separator text to be placed between indices <br> |
| [tabIndex](#tabindex) |  DOM elements of the indices <br> |
| [tabValue](#tabvalue) |  DOM elements of items to display for each index <br> |
| [unselectIndexCssClass](#unselectindexcssclass) |  A CSS class for indices that aren't selected <br> |


## Client events

| Name | Description |
| --- | --- |
| [indexChanged](#indexchanged) |  Fires when the selected index changes <br> |


## Client properties

### tabIndex

 DOM elements of the indices 

_Getter name:_ get_tabIndex()

### tabValue

 DOM elements of items to display for each index 

_Getter name:_ get_tabValue()

### height

 Bulleted list height 

_Getter name:_ get_height()<br>_Setter name:_ set_height(value)

### indexSize

 The number of characters in the index headings (ignored if MaxItemPerPage is set) 

_Getter name:_ get_indexSize()<br>_Setter name:_ set_indexSize(value)

### maxItemPerPage

 Maximum number of items per page (ignores the IndexSize property) 

_Getter name:_ get_maxItemPerPage()<br>_Setter name:_ set_maxItemPerPage(value)

### separator

 Separator text to be placed between indices 

_Getter name:_ get_separator()<br>_Setter name:_ set_separator(value)

### clientSort

 Determines whether or not items should be sorted on the client side 

_Getter name:_ get_clientSort()<br>_Setter name:_ set_clientSort(value)

### selectIndexCssClass

 A CSS class for the selected index 

_Getter name:_ get_selectIndexCssClass()<br>_Setter name:_ set_selectIndexCssClass(value)

### unselectIndexCssClass

 A CSS class for indices that aren't selected 

_Getter name:_ get_unselectIndexCssClass()<br>_Setter name:_ set_unselectIndexCssClass(value)

## Client events

### indexChanged

 Fires when the selected index changes 

_Add event handler method:_ add_indexChanged(handler)<br>_Remove event handler method:_ remove_indexChanged(handler)<br>_Raise event method:_ raise_indexChanged()

