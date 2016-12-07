#events file format
##xml format
###
    <?xml version="1.0" encoding="UTF-8"?>
    <jcal>
        <event>
            <id>event index</id>
            <name>event name</name>
            <type>event type</type>
            <startdate>event start date</startdate>
            <enddate>event end date<enddate/>
            <starttime>event start time<starttime/>
            <endtime>event end time<endtime/>
            <bgcolor>event background color<bgcolor/>
            <color>event text color<color/>
            <url>event url link<url/>
        </event>
    </jcal>
##json format
###
    {
    "jcal": [
        {
            "id":"event index",
            "name":"event name",
            "type":"event type",
            "startdate":"event start date",
            "enddate":"event end date",
            "starttime":"event start time",
            "endtime":"event end time",
            "bgcolor":"event background color",
            "color":"event text color",
            "url":"event url link"
        }
    ]}
##xml and json parametrs Description:
_event index_ - number wish use to Identify each event [_1,2,3,_...].<br>
_event name_ - the name of the event [_text_].<br>
_event type_ - (optional)[_text_].<br>
_event start date_ - the start date of the event.**must be in format**: **YYYY**-**mm**-**dd** where **YYYY**-year,   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**mm**-month, **dd**-day [_2016-11-30_].<br>
_event end date_ - (optional) the end date of the event. **same format as start date**.<br>
_event start time_ - (optional) the start time of the event. in 24 hour format, **hh**:**mm **where hh-hour, mm-minute [23:30].<br> 
_event end time_ - (optional) the end time of the event.same format as the start time.<br>
_event background color_ - (optional) background color of event ['red' or '#ff0000'].<br>
_event text color_ - (optional) text color of event ['blue' or '#0000ff'].<br>
_event url link_ - (optional) in list view mode, when click on the event ,the link will be run ['http://my/link'].<br>

##using ajax and php


##using joomla Platform