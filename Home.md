Welcome to the tCalendar wiki!

![With JQuery UI deep purple roller theme](http://i57.tinypic.com/2jdqic0.png)

#Requirements:
> * jQuery v1.6 and up
> * jQuery UI v 1.10.x and up

#Verified Supported Browsers:
> * Chrome
> * Firefox
> * Safari

#Attributes:
##debug
> a flag that is by default false but can be set to true to enable debug print in the console

##date
> a value that can be set upon initialization or through option setting function of the jQuery UI widget factory. It denotes the current date of the calendar.

##mode
> mode denoting value for the calendar. valid values are (y/m/w/d/a) which are Year, Month, Week, Day and Agenda List respectively. Only one value permitted at any given time.

##agenda
> an array of agenda that must satisfy the basic agenda format
```javascript
{
    id:"", //an unique identity for the given entry of agenda, can be either string or number
    startDate: '', //string or date object representing the starting datetime of the agenda
    endDate: '', //string or date object representing the ending datetime of the agenda
    allDay: '', //true|false denotes whether this is a full day agenda or not
    repeat: {
        enabled: '', //true|false to enable or disable the repetition format
        format:{ ... }
    },
    color: '', //the color of the agenda to be used when displaying on the calendar, any valid css color will do
    calendar: '', //the calendar group this agenda belongs to,
    description: '', //the description of this agenda
    ext: {...} //extended key and value pair of the extra data to be attached to the calendar
}
```

#Method:
##refresh()
> refreshes the data displayed on the calendar

##gridfix()
> fixes layout irregularity of the calendar UI

##dimensionfix()
> fixes size rendering issue of the calendar UI

##datefix()
> fixes date rendering error of the calendar UI

##next()
> triggers action of next on the calendar, regardless of the view

##prev()
> triggers action of previous on the calendar, regardless of the view

##removeAgendaById(id)
> removes an agenda from the list by the id

##resetAgenda()
> removes all agenda

##addAgenda(agenda)
> adds an agenda to the calendar. Must adhere to the agenda format or errors will be thrown

##getAgendaById(id)
> retrieves an agenda by it's id. return will be undefined if id does not already exist

##updateAgendaById(id, agenda)
> updates an agenda by it's id and return the updated agenda. if the id is not found nothing will be returned.

##startDate()
> get the start date defined by the current view mode of the calendar

##endDate()
> get the end date defined by the current view mode of the calendar

#Events:
##prev (event)
> this is a callback that will be triggered when previous action is triggered on the calendar

##next (event)
> this is a callback that will be triggered when next action is triggered on the calendar

##agendaClick (event, src, agendaData)
> this event will be a callback that consist of event, source dom object and agenda data of the agenda that was clicked

##agendaMouseEnter (event, src, agendaData)
> this event will be a callback that consist of event, source dom object and agenda data of the agenda that the mouse has just entered

##agendaMouseExit (event, src, agendaData)
> this event will be a callback that consist of event, source dom object and agenda data of the agenda that the mouse has just exited

##agendaTooltip (src, agendaData)
> this event is called once per creation of individual agenda to attach a tooltip onto the agenda through a third party library, the src will be the DOM object to attach tooltip onto. It is recommended to use any tooltip library developer desired to create tooltips (e.g. qtip2)
> * it is not recommended to use qtip since it actually alters parent container size

##today (event, todayDate)
> this event will be a callback that gets fired when a change date to today action has been triggered. Every act of changing date via datepicker will resulting in this event being fired. The value supplied in the arguments will be the event object and today's date.

##modeChanged (event, mode_value)
> this event will be a callback that gets fired when a mode change has occurred. The value supplied in the arguments will be the event object and the mode values (y, m, w, d, a)

##agendaAdded (event, agendaData)
> this event will be a callback that gets fired when an agenda has been added. The value supplied in the arguments will be the event object and the agenda data of the agenda that was added.

##cellClick (event, src, startDate, endDate, allDay)
> this event will be a callback that gets fired when an empty cell is being clicked. The value supplied in the arguments will be the event object, the object that was clicked on, startDate, endDate and allDay flag.

#Example:

**to start a calendar with debug mode:
```javascript
$("#inventory-tool-calendar").tcalendar({debug: true});
```
**to start a calendar with some event callback:
```javascript
$("#inventory-tool-calendar").tcalendar({debug: true, agendaClick : function(e, agendaData){}})
```