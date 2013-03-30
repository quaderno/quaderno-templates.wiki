This is the reference of the Quaderno-Templates engine. Here you will be able to find the variables defined so you can use it within your templates.

## Labels
Labels is the Quaderno-Templates way to output common words such as _Invoice_ or _Number_. Labels are always translated into the document language, so it is always a good practice to use labels instead of plain words to take full advantage of translations.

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
</table>

## Account
Information about your account.

<table width="100%">
<tr>
<th width="30%">Field</th>
<th width="30%">Code</th>
<th width="40%">Notes</th>
</tr><tr>
<td>Full name</td>
<td>{{ account.full_name }}</td>
<td></td>
</tr><tr>
<td>Tax ID</td>
<td>{{ account.tax_id }}</td>
<td></td>
</tr><tr>
<td>First line of the street address</td>
<td>{{ account.street_line_1 }}</td>
<td></td>
</tr><tr>
<td>Second line of the street address</td>
<td>{{ account.street_line_2 }}</td>
<td></td>
</tr><tr>
<td>Postal code</td>
<td>{{ account.postal_code }}</td>
<td></td>
</tr><tr>
<td>City</td>
<td>{{ account.city }}</td>
<td></td>
</tr><tr>
<td>Region</td>
<td>{{ account.region }}</td>
<td></td>
</tr><tr>
<td>Country ISO code</td>
<td>{{ account.country }}</td>
<td></td>
</tr>
<tr>
<td>Country name</td>
<td>{{ account.country_name }}</td>
<td></td>
</tr>
<tr>
<td>Phone 1</td>
<td>{{ account.phone_1 }}</td>
<td></td>
</tr><tr>
<td>Phone 2</td>
<td>{{ account.phone_2 }}</td>
<td></td>
</tr><tr>
<td>Fax</td>
<td>{{ account.fax }}</td>
<td></td>
</tr><tr>
<td>E-mail address</td>
<td>{{ account.email }}</td>
<td></td>
</tr><tr>
<td>Web address</td>
<td>{{ account.web }}</td>
<td></td>
</tr><tr>
<td>Logo URL</td>
<td>{{ account.logo_url }}</td>
<td></td>
</tr>
</table>

## Document
Information about the document.

<table width="100%">
<tr>
<th width="30%">Field</th>
<th width="30%">Code</th>
<th width="40%">Notes</th>
</tr><tr>
<td>Number</td>
<td>{{ document.number }}</td>
<td></td>
</tr><tr>
<td>Issue date</td>
<td>{{ document.issue_date }}</td>
<td>For dates, you can use filters like "date: "%d/%m/%Y". <a href="http://liquid.rubyforge.org/classes/Liquid/StandardFilters.html#M000012" target="_blank">Read more here</a>.</td>
</tr><tr>
<td><abbr title="Purchase order">PO</abbr> number</td>
<td>{{ document.po_number }}</td>
<td></td>
</tr><tr>
<td>Subtotal</td>
<td>{{ document.subtotal }}</td>
<td>Output format: [amount] [currency ISO-code] (e.g. 235.00 USD)</td>
</tr><tr>
<td>Discount</td>
<td>{{ document.discount }}</td>
<td>Output format: [amount] [currency ISO-code] (e.g. 235.00 USD)</td>
</tr><tr>
<td>Taxes</td>
<td>{{ document.taxes }}</td>
<td></td>
</tr><tr>
<td>Total</td>
<td>{{ document.total }}</td>
<td>Output format: [amount] [currency ISO-code] (e.g. 235.00 USD)</td>
</tr><tr>
<td>Exchange</td>
<td>{{ document.exchange }}</td>
<td>Output format: [amount] [currency ISO-code] (e.g. 235.00 USD)</td>
</tr><tr>
<td>Payment details</td>
<td>{{ document.payment_details }}</td>
<td></td>
</tr>
<tr>
<td>Due date</td>
<td>{{ document.due_date }}</td>
<td>For dates, you can use filters like "date: "%d/%m/%Y". <a href="http://liquid.rubyforge.org/classes/Liquid/StandardFilters.html#M000012" target="_blank">Read more here</a>.</td>
</tr>
<tr>
<td>Valid until</td>
<td>{{ document.valid_until }}</td>
<td>Only for estimates.
For dates, you can use filters like "date: "%d/%m/%Y". <a href="http://liquid.rubyforge.org/classes/Liquid/StandardFilters.html#M000012" target="_blank">Read more here</a>.</td>
</tr>
<tr>
<td>Notes</td>
<td>{{ document.notes }}</td>
<td></td>
</tr><tr>
<td>Permalink</td>
<td>{{ document.permalink }}</td>
<td></td>
</tr><tr>
<td>Items</td>
<td>{{ document.items }}</td>
<td></td>
</tr>
</table>
The document model also has collections. Collections consist of several objects which you can traverse with, for example, a for loop:
```html
{% for item in document.items %}
  Your logic here.
{% end %}
```
Document collections are:

<table width="100%">
<tr>
<th width="30%">Field</th>
<th width="30%">Code</th>
<th width="40%">Notes</th>
</tr><tr>
<td>Items</td>
<td>{{ document.items}}</td>
<td>Refer to Document Item reference.</td>
</tr><tr>
<td>Taxes</td>
<td>{{ document.taxes }}</td>
<td>Refer to Document Tax reference.</td>
</tr>
</table>

## Document item
Information about a item within the document

<table width="100%">
<tr>
<th width="30%">Field</th>
<th width="30%">Code</th>
<th width="40%">Notes</th>
</tr><tr>
<td>Description</td>
<td>{{ document_item.description }}</td>
<td></td>
</tr><tr>
<td>Unit price</td>
<td>{{ document_item.unit_price }}</td>
<td>Output format: [amount] [currency ISO-code] (e.g. 235.00 USD)</td>
</tr><tr>
<td>Quantity</td>
<td>{{ document_item.quantity }}</td>
<td></td>
</tr><tr>
<td>Discount rate</td>
<td>{{ document_item.discount_rate }}</td>
<td></td>
</tr><tr>
<td>Subtotal</td>
<td>{{ document_item.subtotal }}</td>
<td>Output format: [amount] [currency ISO-code] (e.g. 235.00 USD)</td>
</tr>
</table>

## Document tax
Information about a tax within the document

<table width="100%">
<tr>
<th width="30%">Field</th>
<th width="30%">Code</th>
<th width="40%">Notes</th>
</tr><tr>
<td>Label</td>
<td>{{ document_tax.label }}</td>
<td></td>
</tr><tr>
<td>Taxable base</td>
<td>{{ document_tax.taxable_base }}</td>
<td>Output format: [amount] [currency ISO-code] (e.g. 235.00 USD)</td>
</tr><tr>
<td>Rate</td>
<td>{{ document_tax.rate }}</td>
<td>Output format: [quantity]% (e.g. 21%)</td>
</tr><tr>
<td>Amount</td>
<td>{{ document_tax.amount }}</td>
<td>Output format: [amount] [currency ISO-code] (e.g. 235.00 USD)</td>
</tr>
</table>

## Payment
Information about the document payment

<table width="100%">
<tr>
<th width="30%">Field</th>
<th width="30%">Code</th>
<th width="40%">Notes</th>
</tr><tr>
<td>Date</td>
<td>{{ payment.date }}</td>
<td>For dates, you can use filters like "date: "%d/%m/%Y". <a href="http://liquid.rubyforge.org/classes/Liquid/StandardFilters.html#M000012" target="_blank">Read more here</a>.</td>
</tr><tr>
<td>Amount</td>
<td>{{ payment.amount }}</td>
<td>Output format: [amount] [currency ISO-code] (e.g. 235.00 USD)</td>
</tr><tr>
<td>Payment method</td>
<td>{{ payment.payment_method }}</td>
<td></td>
</tr>
</table>

## Contact
Information about the contact, client or provider.

<table width="100%">
<tr>
<th width="30%">Field</th>
<th width="30%">Code</th>
<th width="40%">Notes</th>
</tr><tr>
<td>First name</td>
<td>{{ contact.first_name }}</td>
<td></td>
</tr><tr>
<td>Last name</td>
<td>{{ contact.last_name }}</td>
<td>Only when the contact is a person.</td>
</tr><tr>
<td>Full name</td>
<td>{{ contact.full_name }}</td>
<td></td>
</tr><tr>
<td>Tax ID</td>
<td>{{ contact.tax_id }}</td>
<td></td>
</tr><tr>
<td>Name of the contact person</td>
<td>{{ contact.contact_name }}</td>
<td>Only when the contact is a company.</td>
</tr><tr>
<td>First line of the street address</td>
<td>{{ contact.street_line_1 }}</td>
<td></td>
</tr><tr>
<td>Second line of the street address</td>
<td>{{ contact.street_line_2 }}</td>
<td></td>
</tr><tr>
<td>Postal code</td>
<td>{{ contact.postal_code }}</td>
<td></td>
</tr><tr>
<td>City</td>
<td>{{ contact.city }}</td>
<td></td>
</tr><tr>
<td>Region</td>
<td>{{ contact.region }}</td>
<td></td>
</tr><tr>
<td>Country ISO code</td>
<td>{{ contact.country }}</td>
<td></td>
</tr>
<tr>
<td>Country name</td>
<td>{{ contact.country_name }}</td>
<td></td>
</tr>
<tr>
<td>First line of the secondary street address</td>
<td>{{ contact.secondary_street_line_1 }}</td>
<td></td>
</tr><tr>
<td>Second line of the secondary street address</td>
<td>{{ contact.secondary_street_line_2 }}</td>
<td></td>
</tr><tr>
<td>Secondary postal code</td>
<td>{{ contact.postal_code }}</td>
<td></td>
</tr><tr>
<td>Secondary city</td>
<td>{{ contact.secondary_city }}</td>
<td></td>
</tr><tr>
<td>Secondary region</td>
<td>{{ contact.secondary_region }}</td>
<td></td>
</tr><tr>
<td>Secondary country</td>
<td>{{ contact.secondary_country }}</td>
<td></td>
</tr>
</table>