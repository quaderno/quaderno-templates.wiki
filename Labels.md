Template labels is the Quaderno way to output common words such as _Invoice_ or _Number_. Labels are always translated into the document language, so it is always a good practice to use labels instead of plain words to take full advantage of translations.

<table width="100%">
<tr>
<th width="30%">Field</th>
<th width="30%">Code</th>
<th width="40%">Notes</th>
</tr><tr>
<td>Title</td>
<td>{{ title }}</td>
<td>It returns '{{ labels.invoice }}' when it's an invoice or '{{ labels.estimate }}' when it's an estimate.</td>
</tr><tr>
<td>Invoice</td>
<td>{{ labels.invoice }}</td>
<td></td>
</tr><tr>
<td>Estimate</td>
<td>{{ labels.estimate }}</td>
<td></td>
</tr><tr>
<td>Number</td>
<td>{{ labels.number }}</td>
<td></td>
</tr><tr>
<td>Issue date</td>
<td>{{ labels.issue_date }}</td>
<td></td>
</tr><tr>
<td>Subject</td>
<td>{{ labels.subject }}</td>
<td></td>
</tr><tr>
<td><abbr title="Purchase order">PO</abbr> Number</td>
<td>{{ labels.po_number }}</td>
<td></td>
</tr><tr>
<td>Description</td>
<td>{{ labels.description }}</td>
<td></td>
</tr><tr>
<td>Quantity</td>
<td>{{ labels.quantity }}</td>
<td></td>
</tr><tr>
<td>Unit price</td>
<td>{{ labels.unit_price }}</td>
<td></td>
</tr><tr>
<td>Amount</td>
<td>{{ labels.amount }}</td>
<td></td>
</tr><tr>
<td>Subtotal</td>
<td>{{ labels.subtotal }}</td>
<td></td>
</tr><tr>
<td>Discount</td>
<td>{{ labels.discount }}</td>
<td></td>
</tr><tr>
<td>Total</td>
<td>{{ labels.total }}</td>
<td></td>
</tr><tr>
<td>Exchange</td>
<td>{{ labels.exchange }}</td>
<td></td>
</tr><tr>
<td>Due date</td>
<td>{{ labels.due_date }}</td>
<td></td>
</tr>
<tr>
<td>Valid until</td>
<td>{{ labels.valid_until }}</td>
<td></td>
</tr>
<tr>
<td>Payment details</td>
<td>{{ labels.payment_details }}</td>
<td></td>
</tr><tr>
<td>Notes</td>
<td>{{ labels.notes }}</td>
<td></td>
</tr><tr>
<td>VAT Number</td>
<td>{{ labels.vat_number }}</td>
<td></td>
</tr><tr>
<td>Tax ID</td>
<td>{{ labels.tax_id }}</td>
<td></td>
</tr><tr>
<td>Phone</td>
<td>{{ labels.phone }}</td>
<td></td>
</tr><tr>
<td>E-mail</td>
<td>{{ labels.email }}</td>
<td></td>
</tr>
<tr>
<td>From</td>
<td>{{ labels.from }}</td>
<td></td>
</tr>
<tr>
<td>To</td>
<td>{{ labels.to }}</td>
<td></td>
</tr>
<tr>
<td>Paid</td>
<td>{{ labels.paid }}</td>
<td></td>
</tr>
</table>