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
</tr><tr valign="top">
<td>resize</td>
<td>{{ account.logo_url | resize: '100x100#' }}</td>
<td>
Resize the image. See [http://markevans.github.com/dragonfly/file.ImageMagick.html](http://markevans.github.com/dragonfly/file.ImageMagick.html) for more resize rules.
<pre>
'400x300'            # resize, maintain aspect ratio
'400x300!'           # force resize, don't maintain aspect ratio
'400x'               # resize width, maintain aspect ratio
'x300'               # resize height, maintain aspect ratio
'400x300>'           # resize only if the image is larger than this
</pre>
</td>
</tr>
</table>