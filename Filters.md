Filters manipulate the output of variables. Filters look like this {{ variablename | filtername }}

<table width="100%">
<tr>
<th width="20%">Filter</th>
<th width="40%">Code</th>
<th width="40%">Notes</th>
</tr><tr>
<td>country_name</td>
<td>{{ contact.country | country_name }}</td>
<td>Show the name of the country in contact's language</td>
</tr><tr>
<td>money</td>
<td>{{ document.total | money }}</td>
<td>Converts a number into a string based on amount's currency</td>
</tr><tr>
<td>precision</td>
<td>{{ item.quantity | precision }}</td>
<td>Format a number with two decimals</td>
</tr>
</table>