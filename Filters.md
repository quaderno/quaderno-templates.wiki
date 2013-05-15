Filters manipulate the output of variables. Filters look like this <nowiki>{{ variablename | filtername }}. For example:

<pre>{{ document.total | money }}</pre>
<pre class="output">$100.00</pre>

<table width="100%">
<tr>
<th width="30%">Filter</th>
<th width="30%">Code</th>
<th width="40%">Notes</th>
</tr><tr>
<td>money</td>
<td>{{ document.total | money }}</td>
<td>Converts a number into a string based on amount's currency</td>
</tr><tr>
<td>precision</td>
<td>{{ item.quantity | precision }}</td>
<td>Format a number with two decimals</td>
</tr><tr>
<td>resize</td>
<td>{{ account.logo_url | resize: '100x100#' }}</td>
<td>
Resize the image
<pre>
# See http://markevans.github.com/dragonfly/file.ImageMagick.html
'400x300'            # resize, maintain aspect ratio
'400x300!'           # force resize, don't maintain aspect ratio
'400x'               # resize width, maintain aspect ratio
'x300'               # resize height, maintain aspect ratio
'400x300>'           # resize only if the image is larger than this
'400x300<'           # resize only if the image is smaller than this
'50x50%'             # resize width and height to 50%
'400x300^'           # resize width, height to minimum 400,300, maintain aspect ratio
'2000@'              # resize so max area in pixels is 2000
'400x300#'           # resize, crop if necessary to maintain aspect ratio (centre gravity)
'400x300#ne'         # as above, north-east gravity
'400x300se'          # crop, with south-east gravity
'400x300+50+100'     # crop from the point 50,100 with width, height 400,300
</pre>
</td>
</tr>
</table>