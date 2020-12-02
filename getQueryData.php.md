<h1>getQueryData.php</h1>

<p>///Summary of function: Parameter needed is a mysql query in string format, output is formatted as a JavaScript Object Notation file</p>
<p>Function name to call getJSONData($query)</p>
<p>Example of a query: 'SELECT count(*) as count FROM [DBName.TableName]'</p>
<p>Example of an output: {count: 6597}</p>
<p>What is needed: Need to create an instance if the $query variable is not a mySQL string, or a string. </p>
<ul>
<li>*Make this function more dynamic(call out to polymorphism) maybe take a different server IP to use this function for multiple mysql DB calls.</li>
</ul>
