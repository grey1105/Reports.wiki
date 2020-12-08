<h2>QueryDatabase.php</h2>

<h3>Summary:</h3>
<p>
Responsible for rendering the reports server side. Another function here also changes the name from DB column names to regular report names.
</p>

<h3>Future Updates:</h3>
<p>
To make this function more robust, ie more polymorphic, we can add a DB and server parameter to have the ability to query another DB on another server. 
</p>

<h3>Edge Cases</h3>
<p>
I had to change the input query parameter, it used to be a csv string and this specific string 'DATEDIFF(date1,date2)'. Really this was only for my function to change names from a query DB name such as "scan_date" to "Alert Scan Date". I can create a seperate function that converts the csv to a period separated values(psv) and then change the names and store in an array. 
</p>

<h3>Function Calls</h3>
<p>
Since this is only for rendering reports the only function that calls this API is in ReportScripts.js. 
</p>