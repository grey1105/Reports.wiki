<h2>queryToChart.js</h2>

<h3>Summary:</h3>
<p>We are using a third party library: Charts.js, https://www.chartjs.org/. Our functions call our API's getQueryData.php function to get chart data in
JSON format. We then call a chart.js function to render our charts. 

<h3>Future updates:</h3>
<p>The charts generated at the moment are basic. Once enough data becomes available, the complexity of the charts will change along. What I mean by this is that we currently have a hardcoded date:2001-02-03 date as a scan_date. The chart software is taking the topmost element given this array to chart for a specific date. The query is this:
"SELECT DISTINCT DATE(scan_date) as date, DATEDIFF(alert_process_date,scan_date) as param2 from cs_audit.v_alert_log";
From this distinct date we get an array with all distinct dates and a date difference, this time is currently set as days, so that is what it displays. 
For example alert_process date for unique date: 2020-12-02 is 2020-12-02 03:03:03(this means the date completed at this Datetime). The scan date is 2020-12-01 02:02:02 so the DATEDIFF function returns a 1, for one day. Here is where the DATEDIFF function can return seconds instead of days.
</p>
<h3>Edge Cases:</h3>
<p>The function will break given that the DB name changes or the naming convention of each column, for example and it has happened: scan_date was changed from alert_process_date. This caused our function to break, same if we sent in another data type that is not a string. 

<h3>Function Calls:</h3>
<p> Calls the API getQueryData, you can check more about it in the wiki. 