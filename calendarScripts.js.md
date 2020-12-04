<h2>calendarScripts.js</h2>

<h3>Summary:</h3>
<p> We are using a third party Jquery library, the dependencies will be listed below to make this library run. In essence, this library generates a 
calendar. Our code then fills(color based) the date that has data. The code calls our API getQueryData and our internal functions change the date to the Jquery datepicker format, ie from 2001-02-03 to 02-03-2001. 

<h3>Future Updates:</h3> 
<p> One thing we can expect is that data will grow, once data populates all dates on a calendar for example. How do I quickly access a date from 6 months, 12 months ago? Well, how do I access it quicker. What should be in place once a calendar becomes too populated and worthless to properly convey 'held' data?
This is the issue that this script will face and will have to solve in a future update. For now a quick implementation is to add a recent box, that has the ten last dates that have data. For a sort of quick reference. 

<h3>Edge Cases </h3>
<p>Because this file has a function call our API: getQueryData, we are bound by its edge cases. So a string and actual MySQL query. 
</p>

