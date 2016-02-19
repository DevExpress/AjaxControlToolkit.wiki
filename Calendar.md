


# CalendarExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/Calendar/Calendar.aspx))

 The Calendar control extender can be attached to any ASP.NET TextBox control. It provides client-side date-picking functionality with a customizable date format and UI in a popup control. 



## Properties

| Name | Description |
| --- | --- |
| Animated |  Sets whether or not changing modes is animated. The default value is true <br> |
| ClearTime |  Sets whether or not time should be cleared in edited date/time. The default value is false <br> |
| CssClass |  The name of the Cascading Style Sheet class used to style the calendar. <br> |
| DaysModeTitleFormat |  A format string used to display the Days Mode Title. The default value is MMMM, yyyy. <br> |
| DefaultView |  The default view of the calender. The default value is Days. <br> |
| EnabledOnClient |  Sets whether or not this behavior is available for the current element. The default value is true <br> |
| EndDate |  The end date for a range. <br> |
| FirstDayOfWeek |  The first day of the week. The default value is Default <br> |
| Format |  A format string used to display the selected date. The default value is d <br> |
| OnClientDateSelectionChanged |  A script that is executed when a new date is selected. <br> |
| OnClientHidden |  A client script that is executed immediately after the calendar is hidden. <br> |
| OnClientHiding |  A client script that is executed immediately before the calendar is hidden. <br> |
| OnClientShowing |  A client script that is executed immediately before the calendar is displayed. <br> |
| OnClientShown |  A client script that is executed immediately after the calendar is displayed. <br> |
| PopupButtonID |  The ID of a control to show the calendar popup when clicked. If this value is not set, the calendar will pop up when the textbox receives focus. <br> |
| PopupPosition |  The popup position of the calendar. The default value is BottomLeft. <br> |
| SelectedDate |  The date that the calendar is initialized with. <br> |
| StartDate |  The start date for a range. <br> |
| TodaysDateFormat |  A format string used to display today's date. The default value is MMMM d, yyyy. <br> |


## Client properties

| Name | Description |
| --- | --- |
| [animated](#animated) |  Sets whether or not changing modes is animated. The default is true <br> |
| [button](#button) |  The button to use to show the calendar (optional). <br> |
| [clearTime](#cleartime) |  Determines whether or not time should be cleared in the edited date/time. The default is false <br> |
| [cssClass](#cssclass) |  The name of a CSS class used to style the calendar. The default value is ajax\_\_calendar <br> |
| [dayCell](#daycell) |  Gets a day cell at the specified row or column <br> |
| [daysModeTitleFormat](#daysmodetitleformat) |  A format string used to display Days Mode Title. The default value is MMMM, yyyy. <br> |
| [defaultView](#defaultview) |  The default view of the calender. The default value is Days. <br> |
| [enabled](#enabled) |  Determines whether or not this behavior is available for the current element. <br> |
| [endDate](#enddate) |  The end date for a range. <br> |
| [firstDayOfWeek](#firstdayofweek) |  The first day of the week. The default value is Default <br> |
| [format](#format) |  A format string used to display the selected date. The default value is d <br> |
| [isOpen](#isopen) |  Determines whether or not the calendar is open. The default value is false <br> |
| [popupPosition](#popupposition) |  The popup position of the calendar. The default is BottomLeft <br> |
| [selectedDate](#selecteddate) |  A date that the calendar is initialized with. <br> |
| [startDate](#startdate) |  The start date for the range. <br> |
| [todayButton](#todaybutton) |  The button used to select today's date. <br> |
| [todaysDate](#todaysdate) |  The date to use for "Today". <br> |
| [todaysDateFormat](#todaysdateformat) |  A format string used to display today's date. The default value is MMMM d, yyyy. <br> |
| [visibleDate](#visibledate) |  The date currently visible in the calendar. <br> |


## Client methods

| Name | Description |
| --- | --- |
| [blur()](#blur) |  Blurs the calendar. <br> |
| [focus()](#focus) |  Focuses the calendar. <br> |
| [hide()](#hide) |  Hides the calendar. <br> |
| [show()](#show) |  Shows the calendar. <br> |


## Client events

| Name | Description |
| --- | --- |
| [dateSelectionChanged](#dateselectionchanged) |  Fires when calendar date selection is changed. <br> |
| [hidden](#hidden) |  Fires after the calendar is hidden. <br> |
| [hiding](#hiding) |  Fires when the calendar is being hidden. <br> |
| [showing](#showing) |  Fires when the calendar is being shown. <br> |
| [shown](#shown) |  Fires after the calendar is shown. <br> |


## Client properties

### format

 A format string used to display the selected date. The default value is d 

_Getter name:_ get_format()<br>_Setter name:_ set_format(value)

### todaysDateFormat

 A format string used to display today's date. The default value is MMMM d, yyyy. 

_Getter name:_ get_todaysDateFormat()<br>_Setter name:_ set_todaysDateFormat(value)

### daysModeTitleFormat

 A format string used to display Days Mode Title. The default value is MMMM, yyyy. 

_Getter name:_ get_daysModeTitleFormat()<br>_Setter name:_ set_daysModeTitleFormat(value)

### cssClass

 The name of a CSS class used to style the calendar. The default value is ajax\_\_calendar 

_Getter name:_ get_cssClass()<br>_Setter name:_ set_cssClass(value)

### enabled

 Determines whether or not this behavior is available for the current element. 

_Getter name:_ get_enabled()<br>_Setter name:_ set_enabled(value)

### animated

 Sets whether or not changing modes is animated. The default is true 

_Getter name:_ get_animated()<br>_Setter name:_ set_animated(value)

### button

 The button to use to show the calendar (optional). 

_Getter name:_ get_button()<br>_Setter name:_ set_button(value)

### selectedDate

 A date that the calendar is initialized with. 

_Getter name:_ get_selectedDate()<br>_Setter name:_ set_selectedDate(value)

### startDate

 The start date for the range. 

_Getter name:_ get_startDate()<br>_Setter name:_ set_startDate(value)

### endDate

 The end date for a range. 

_Getter name:_ get_endDate()<br>_Setter name:_ set_endDate(value)

### visibleDate

 The date currently visible in the calendar. 

_Getter name:_ get_visibleDate()<br>_Setter name:_ set_visibleDate(value)

### todaysDate

 The date to use for "Today". 

_Getter name:_ get_todaysDate()<br>_Setter name:_ set_todaysDate(value)

### firstDayOfWeek

 The first day of the week. The default value is Default 

_Getter name:_ get_firstDayOfWeek()<br>_Setter name:_ set_firstDayOfWeek(value)

### todayButton

 The button used to select today's date. 

_Getter name:_ get_todayButton()

### popupPosition

 The popup position of the calendar. The default is BottomLeft 

_Getter name:_ get_popupPosition()<br>_Setter name:_ set_popupPosition(value)

### defaultView

 The default view of the calender. The default value is Days. 

_Getter name:_ get_defaultView()<br>_Setter name:_ set_defaultView(value)

### isOpen

 Determines whether or not the calendar is open. The default value is false 

_Getter name:_ get_isOpen()

### clearTime

 Determines whether or not time should be cleared in the edited date/time. The default is false 

_Getter name:_ get_clearTime()<br>_Setter name:_ set_clearTime(value)

### dayCell

 Gets a day cell at the specified row or column 

_Getter name:_ get_dayCell()

## Client methods

### show()

 Shows the calendar. 

### hide()

 Hides the calendar. 

### focus()

 Focuses the calendar. 

### blur()

 Blurs the calendar. 

## Client events

### showing

 Fires when the calendar is being shown. 

_Add event handler method:_ add_showing(handler)<br>_Remove event handler method:_ remove_showing(handler)<br>_Raise event method:_ raise_showing()



### shown

 Fires after the calendar is shown. 

_Add event handler method:_ add_shown(handler)<br>_Remove event handler method:_ remove_shown(handler)<br>_Raise event method:_ raise_shown()



### hiding

 Fires when the calendar is being hidden. 

_Add event handler method:_ add_hiding(handler)<br>_Remove event handler method:_ remove_hiding(handler)<br>_Raise event method:_ raise_hiding()



### hidden

 Fires after the calendar is hidden. 

_Add event handler method:_ add_hidden(handler)<br>_Remove event handler method:_ remove_hidden(handler)<br>_Raise event method:_ raise_hidden()



### dateSelectionChanged

 Fires when calendar date selection is changed. 

_Add event handler method:_ add_dateSelectionChanged(handler)<br>_Remove event handler method:_ remove_dateSelectionChanged(handler)<br>_Raise event method:_ raise_dateSelectionChanged()

