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
##using ajax and php

##using joomla Platform