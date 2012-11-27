This is the reference of the Quaderno-Templates engine. Here you will be able to find the variables and defined so you can use it within your templates.

## Account
Information about the account.

<table width="100%">
<tr>
<th>Field</th>
<th>Example</th>
</tr><tr>
<td>Full name</td>
<td>{{ account.full_name }}</td>
</tr><tr>
<td>Tax ID</td>
<td>{{ account.tax_id }}</td>
</tr><tr>
<td>First line of the street address</td>
<td>{{ account.street_line_1 }}</td>
</tr><tr>
<td>Second line of the street address</td>
<td>{{ account.street_line_2 }}</td>
</tr><tr>
<td>Postal code</td>
<td>{{ account.postal_code }}</td>
</tr><tr>
<td>City</td>
<td>{{ account.city }}</td>
</tr><tr>
<td>Region</td>
<td>{{ account.region }}</td>
</tr><tr>
<td>Country</td>
<td>{{ account.country }}</td>
</tr><tr>
<td>Phone 1</td>
<td>{{ account.phone_1 }}</td>
</tr><tr>
<td>Phone 2</td>
<td>{{ account.phone_2 }}</td>
</tr><tr>
<td>Fax</td>
<td>{{ account.fax }}</td>
</tr><tr>
<td>E-mail address</td>
<td>{{ account.email }}</td>
</tr><tr>
<td>Web address</td>
<td>{{ account.web }}</td>
</tr><tr>
<td>Logo URL</td>
<td>{{ account.logo_url }}</td>
</tr>
</table>

## Document
Information about the document.

<table width="100%">
<tr>
<th>Field</th>
<th>Example</th>
</tr><tr>
<td>Number</td>
<td>{{ document.number }}</td>
</tr><tr>
<td>Issue date</td>
<td>{{ document.issue_date }}</td>
</tr><tr>
<td><abbr title="Purchase order">PO</abbr> number</td>
<td>{{ document.po_number }}</td>
</tr><tr>
<td>Subtotal</td>
<td>{{ document.subtotal }}</td>
</tr><tr>
<td>Discount</td>
<td>{{ document.discount }}</td>
</tr><tr>
<td>Taxes</td>
<td>{{ document.taxes }}</td>
</tr><tr>
<td>Total</td>
<td>{{ document.total }}</td>
</tr><tr>
<td>Exchange</td>
<td>{{ document.exchange }}</td>
</tr><tr>
<td>Payment details</td>
<td>{{ document.payment_details }}</td>
</tr><tr>
<td>Due date</td>
<td>{{ document.due_date }}</td>
</tr><tr>
<td>Notes</td>
<td>{{ document.notes }}</td>
</tr><tr>
<td>Permalink</td>
<td>{{ document.permalink }}</td>
</tr><tr>
<td>Items</td>
<td>{{ document.items }}</td>
</tr>
</table>

## Document item
Information about the item within the document

<table width="100%">
<tr>
<th>Field</th>
<th>Example</th>
</tr><tr>
<td>Description</td>
<td>{{ document_item.description }}</td>
</tr><tr>
<td>Unit price</td>
<td>{{ document_item.unit_price }}</td>
</tr><tr>
<td>Quantity</td>
<td>{{ document_item.quantity }}</td>
</tr><tr>
<td>Discount rate</td>
<td>{{ document_item.discount_rate }}</td>
</tr><tr>
<td>Subtotal</td>
<td>{{ document_item.subtotal }}</td>
</tr>
</table>

## Document tax
Information about the tax within the document

<table width="100%">
<tr>
<th>Field</th>
<th>Example</th>
</tr><tr>
<td>Label</td>
<td>{{ document_tax.label }}</td>
</tr><tr>
<td>Taxable base</td>
<td>{{ document_tax.taxable_base }}</td>
</tr><tr>
<td>Rate</td>
<td>{{ document_tax.rate }}</td>
</tr><tr>
<td>Amount</td>
<td>{{ document_tax.amount }}</td>
</tr>
</table>

## Payment
Information about the document payment

<table width="100%">
<tr>
<th>Field</th>
<th>Example</th>
</tr><tr>
<td>Date</td>
<td>{{ payment.date }}</td>
</tr><tr>
<td>Amount</td>
<td>{{ payment.amount }}</td>
</tr><tr>
<td>Payment method</td>
<td>{{ payment.payment_method }}</td>
</tr>
</table>

## Contact
Information about the contact

<table width="100%">
<tr>
<th>Field</th>
<th>Example</th>
</tr><tr>
<td>First name</td>
<td>{{ contact.first_name }}</td>
</tr><tr>
<td>Last name</td>
<td>{{ contact.last_name }}</td>
</tr><tr>
<td>Full name</td>
<td>{{ contact.full_name }}</td>
</tr><tr>
<td>Tax ID</td>
<td>{{ contact.tax_id }}</td>
</tr><tr>
<td>Name of the contact</td>
<td>{{ contact.contact_name }}</td>
</tr><tr>
<td>First line of the street address</td>
<td>{{ contact.street_line_1 }}</td>
</tr><tr>
<td>Second line of the street address</td>
<td>{{ contact.street_line_2 }}</td>
</tr><tr>
<td>Postal code</td>
<td>{{ contact.postal_code }}</td>
</tr><tr>
<td>City</td>
<td>{{ contact.city }}</td>
</tr><tr>
<td>Region</td>
<td>{{ contact.region }}</td>
</tr><tr>
<td>Country</td>
<td>{{ contact.country }}</td>
</tr><tr>
<td>First line of the secondary street address</td>
<td>{{ contact.secondary_street_line_1 }}</td>
</tr><tr>
<td>Second line of the secondary street address</td>
<td>{{ contact.secondary_street_line_2 }}</td>
</tr><tr>
<td>Secondary postal code</td>
<td>{{ contact.postal_code }}</td>
</tr><tr>
<td>Secondary city</td>
<td>{{ contact.secondary_city }}</td>
</tr><tr>
<td>Secondary region</td>
<td>{{ contact.secondary_region }}</td>
</tr><tr>
<td>Secondary country</td>
<td>{{ contact.secondary_country }}</td>
</tr>
</table>