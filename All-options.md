Options
<table>
 <tr>
  <td><b>Name</b></td>
  <td><b>Description</b></td>
  <td><b>Options</b></td>
  <td><b>Default</b></td>
 </tr>
 <tr>
  <td>cal</td>
  <td>calendar type to view</td>
  <td>-'jewish' (for jewish calendar).<br>-'gre' (for gregorian calendar)</td>
  <td>'gre'</td>
 </tr> 
 <tr>
  <td>lang</td>
  <td>languge of the calendar</td>
  <td>-'en' (english).<br>-'he' (hebrew)</td>
  <td>'en'</td>
 </tr>
 <tr>
  <td>caldate</td>
  <td>if you wish to use other then local time , you can use this option to specify your time you want.<br>
      for Example:<br>
      'October 13, 2014 11:13:00',<br>
      'Wed Dec 07 2016 18:17:07 GMT+0200'<br>
       or any other javascript date format.</td>
  <td><i>false</i> or time format you wish</td>
  <td><i>false</i></td>
 </tr>
 <tr>
  <td>dataType</td>
  <td>Type of data file</td>
  <td>'xml','json','php'</td>
  <td>'xml'</td>
 </tr>
 <tr>
  <td>url</td>
  <td>Path to events file</td>
  <td>'path/to/myevents.json'</td>
  <td>''</td>
 </tr>
 <tr>
  <td>phpPlatform</td>
  <td>if you wish to use joomla Platform only</td>
  <td>'joomla' or ''(empty)</td>
  <td>''</td>
 </tr>
 <tr>
  <td>moduleName</td>
  <td>joomla module name without 'mod_'.</td>
  <td>module name.<br>for Example: if the jooma module name is: 'mod_mymodule' then<br>
   the moduleName option will be: <b>moduleName: 'mymodule'</b></td>
  <td>''</td>
 </tr>
 <tr>
  <td>eventNum</td>
  <td>the number of events showen in the calsendar in 'month' view mode.</td>
  <td>'<i>number</i>'</td>
  <td>'2'</td>
 </tr>
 <tr>
  <td>maxWidth</td>
  <td>Sets a maximum width of the calendar</td>
  <td><i>false</i> or value in px, for Example: '800px'</td>
  <td><i>false</i></td>
 </tr>
 <tr>
  <td>setWidth</td>
  <td>Sets the width of the calendar.</td>
  <td><i>false</i> or value in px, for Example: '500px'</td>
  <td><i>false</i></td>
 </tr>
 <tr>
  <td>buttons</td>
  <td>Basic or buttons.</td>
  <td><i>false</i>-for basic or <i>true</i>-for buttons.</td>
  <td><i>false</i></td>
 </tr>
 <tr>
  <td>jQueryui</td>
  <td>Basic view or JQuery-ui them view.</td>
  <td><i>false</i>-for basic view or <i>true</i>-for JQuery-ui them view.</td>
  <td><i>false</i></td>
 </tr>
 <tr>
  <td>timeFormat</td>
  <td>the time format for events with start time and end time, in event detail view mode.
</td>
  <td>'24h'- for 24 hour time format.<br>'12h'- for 12 hour time format with 'AM' and 'PM' suffix.</td>
  <td>'12h'</td>
 </tr>
 <tr>
  <td>monthToView</td>
  <td>Which month to show first, when page loaded.</td>
  <td><i>false</i> - show the current month.<br>['mm','yyyy'] format to show specific 'mm' month , when 'mm' is the month and 'yyyy' is the year.<br> for example:['01','2017'] will display the January 2017.</td>
  <td><i>false</i></td>
 </tr>
 <tr>
  <td>calBorder</td>
  <td>set border to calendar, for Example: <i>calBorder:'4px solid #ff3300'</i>.
</td>
  <td><i>false</i> or border width and color.</td>
  <td><i>false</i></td>
 </tr>
 <tr>
  <td>calTitleBgcolor</td>
  <td>Background color of the calendar title area. <br>(Does not affect <b>jQueryui</b> mode)</td>
  <td>''(empty) or Any CSS standard colors, for Example:<br>'red' , '#ff0000' , 'rgb(255, 0, 0)' , etc. </td>
  <td><i>'#dbecfc'</i></td>
 </tr>
 <tr>
  <td>calTitleTxtcolor</td>
  <td>Text color of the calendar title area.<br>(Does not affect <b>jQueryui</b> mode)</td>
  <td>''(empty) or Any CSS standard colors, for Example:<br>'red' , '#ff0000' , 'rgb(255, 0, 0)' , etc.</td>
  <td><i>'#545454'</i></td>
 </tr>
 <tr>
  <td>calTitleFontSize</td>
  <td>Font size of the calendar title area.<br>(Does not affect <b>jQueryui</b> mode)</td>
  <td></td>
  <td><i>''</i></td>
 </tr>
 <tr>
  <td>weekdaysBgcolor</td>
  <td>background color of the weekdays names.<br>(Does not affect <b>jQueryui</b> mode)</td>
  <td>''(empty) or Any CSS standard colors, for Example:<br>'red' , '#ff0000' , 'rgb(255, 0, 0)' , etc.</td>
  <td><i>'#3588fc'</i></td>
 </tr>
 <tr>
  <td>weekdaysTxtcolor</td>
  <td>Text color of the weekdays names.<br>(Does not affect <b>jQueryui</b> mode)</td>
  <td>''(empty) or Any CSS standard colors, for Example:<br>'red' , '#ff0000' , 'rgb(255, 0, 0)' , etc.</td>
  <td><i>'#ffffff'</i></td>
 </tr>
 <tr>
  <td>weekdaysFontSize</td>
  <td>Font size of the weekdays names.<br>(Does not affect <b>jQueryui</b> mode)</td>
  <td>''(empty) or Any CSS standard size</td>
  <td><i>''</i></td>
 </tr>
 <tr>
  <td>daysBgcolor</td>
  <td>background color of manth days (excluding Saturdays/Sabbath).<br>(Does not affect <b>jQueryui</b> mode)</td>
  <td>''(empty) or Any CSS standard colors, for Example:<br>'red' , '#ff0000' , 'rgb(255, 0, 0)' , etc.</td>
  <td><i>'#ffffff'</i></td>
 </tr>
 <tr>
  <td>daysTxtcolor</td>
  <td>Text color of manth days (excluding Saturdays/Sabbath).<br>(Does not affect <b>jQueryui</b> mode)</td>
  <td>''(empty) or Any CSS standard colors, for Example:<br>'red' , '#ff0000' , 'rgb(255, 0, 0)' , etc.</td>
  <td><i>'#3588fc'</i></td>
 </tr>
 <tr>
  <td>daysFontSize</td>
  <td>Font size of manth days (excluding Saturdays/Sabbath).<br>(Does not affect <b>jQueryui</b> mode)</td>
  <td>''(empty) or Any CSS standard size</td>
  <td><i>''</i></td>
 </tr>
 <tr>
  <td>shabatDaysBgcolor</td>
  <td>background color of Weekends (Saturdays/Sabbath only).<br>(Does not affect <b>jQueryui</b> mode)</td>
  <td>''(empty) or Any CSS standard colors, for Example:<br>'red' , '#ff0000' , 'rgb(255, 0, 0)' , etc.</td>
  <td><i>'#e3edff'</i></td>
 </tr>
 <tr>
  <td>shabatDaysTxtcolor</td>
  <td>Text color of Weekends (Saturdays/Sabbath only).<br>(Does not affect <b>jQueryui</b> mode)</td>
  <td>''(empty) or Any CSS standard colors, for Example:<br>'red' , '#ff0000' , 'rgb(255, 0, 0)' , etc.</td>
  <td><i>'#0828fc'</i></td>
 </tr>
 <tr>
  <td>shabatDaysFontSize</td>
  <td>Font size of Weekends (Saturdays/Sabbath only).<br>(Does not affect <b>jQueryui</b> mode)</td>
  <td>''(empty) or Any CSS standard size</td>
  <td><i>''</i></td>
 </tr>
 <tr>
  <td>blankDaysBgcolor</td>
  <td>blank days background color <br>(Does not affect <b>jQueryui</b> mode)</td>
  <td>''(empty) or Any CSS standard colors, for Example:<br>'red' , '#ff0000' , 'rgb(255, 0, 0)' , etc.</td>
  <td><i>'#dbdbdb'</i></td>
 </tr>
</table>