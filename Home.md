<h1>Reporting software structure</h1>
<br>
<h3>Files needed for software to work</h3>
<p> This is as of version 1.0
<ol>
<li>CryticaReports.php</li>
<li>crytica.css</li>
<li>calendarScripts.js</li>
<li>ReportScripts.js</li>
<li>queryToChart.js</li>
<li>testingTimes.js</li>
<li>QueryDatabase.php</li>
<li>getQueryData.php</li>
</ol>

<h3>Basic summary of each component</h3>
<ol>
<li><h4>CryticaReports.php</h4>
<p>
Crytica landing page and UI to create reporting software, does have JQUERY, CHARTS.js, BOOTSTRAP and POPPER.js dependancies. 
</p>
</li>
<li><h4>crytica.css</h4>
<p>
CSS for landing page, with v 1.0 this is stable for desktop machines, is not responsive, want to change that come version 1.1.
</p>
</li>
<li><h4>calendarScripts.js</h4>
<p>
Uses Jquery to create a calendar, gets unique dates and posts them to notify user that data(sql data) exists. 
</p>
</li>
<li><h4>ReportScripts.js</h4>
<p>
Responsible for the UI experience, clears, writes and holds all info of reports. 
</p>
</li>
<li><h4>queryToChart.js</h4>
<p>
Creates charts based on queried data. 
</p>
</li>
<li><h4>testingTimes.js</h4></li>
<p>
Chunks data of a given date to 15 min intervals. 
</p>
<li><h4>QueryDatabase.php</h4>
<p>
API to create the reports server side. 
</p>
</li>
<li><h4>getQueryData.php</h4></li>
<p>
API gets data in JSON format from a given query.
</p>
</ol>

<h3>CDN Dependencies</h3>
<ol>
<li>
Chart.js

https://cdnjs.cloudflare.com/ajax/libs/Chart.js/2.7.2/Chart.js
</li>
<li> JQuery CSS,JS and UI JS

https://code.jquery.com/ui/1.10.4/themes/ui-lightness/jquery-ui.css
https://code.jquery.com/jquery-1.10.2.js
https://code.jquery.com/ui/1.10.4/jquery-ui.js
</li>
<li> Bootstrap CSS, Select CSS and JS

https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/css/bootstrap.min.css
https://cdn.jsdelivr.net/npm/bootstrap-select@1.13.14/dist/css/bootstrap-select.min.css
https://cdn.jsdelivr.net/npm/bootstrap-select@1.13.14/dist/js/bootstrap-select.min.js
</li>
</ol>

