Template variables are pieces of data we can use in your templates.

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
</tr>
<tr>
<td>Trade Name</td>
<td>{{ account.business_name }}</td>
<td></td>
</tr>
<tr>
<td>Business Name</td>
<td>{{ account.trade_name }}</td>
<td></td>
</tr>
<tr>
<td>Tax ID</td>
<td>{{ account.tax_id }}</td>
<td></td>
</tr><tr>
<td>VAT Number</td>
<td>{{ account.vat_number }}</td>
<td></td>
</tr><tr>
<td>Formatted address</td>
<td>{{ account.formatted_address }}</td>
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
<td>Phone 1</td>
<td>{{ account.phone_1 }}</td>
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
<tr>
<td>Color Scheme</td>
<td>{{ account.color_scheme }}</td>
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
<td>Subject</td>
<td>{{ document.subject }}</td>
<td></td>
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
<td>Gross Amount</td>
<td>{{ document.gross_amount }}</td>
<td>Subtotal - Discount. Output format: [amount] [currency ISO-code] (e.g. 235.00 USD)</td>
</tr><tr>
<td>Tax Id</td>
<td>{{ document.tax_id }}</td>
<td></td>
</tr><tr>
<td>Type</td>
<td>{{ document.type }}</td>
<td>Invoice, Receipt, Credit, Expense, Estimate, Recurring</td>
</tr><tr>
<td>Country</td>
<td>{{ document.country }}</td>
<td></td>
</tr><tr>
<td>Total</td>
<td>{{ document.total }}</td>
<td>Output format: [amount] [currency ISO-code] (e.g. 235.00 USD)</td>
</tr><tr>
<td>Amount Paid</td>
<td>{{ document.amount_paid }}</td>
<td>Output format: [amount] [currency ISO-code] (e.g. 235.00 USD)</td>
</tr><tr>
<td>Amount Due</td>
<td>{{ document.amount_due }}</td>
<td>Total - Amount Paid. Output format: [amount] [currency ISO-code] (e.g. 235.00 USD)</td>
</tr><tr>
<td>Exchange</td>
<td>{{ document.exchange }}</td>
<td>Output format: [amount] [currency ISO-code] (e.g. 235.00 USD)</td>
</tr><tr>
<td>Exchange rate</td>
<td>{{ document.exchange_rate }}</td>
<td></td>
</tr><tr>
<td>Currency</td>
<td>{{ document.currency }}</td>
<td></td>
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
<td>State</td>
<td>{{ document.state }}</td>
<td></td>
</tr><tr>
<td>Secure ID</td>
<td>{{ document.secure_id }}</td>
<td>Identify your document without compromising its real ID</td>
</tr>
<tr>
<td>Processor</td>
<td>{{ document.processor }}</td>
<td>Integration (from Quaderno's Settings > Integrations) used to import the document</td>
</tr>
<tr>
<td>Processor Id</td>
<td>{{ document.processor_id }}</td>
<td>Unique document identifier from the integration (from Quaderno's Settings > Integrations) used to import the document</td>
</tr>
<tr>
<td>Auto?</td>
<td>{{ document.auto? }}</td>
<td>Boolean. Checks if the document has been imported using one of the integrations in Quaderno's Settings > Integrations</td>
</tr>
<tr>
<td>Reverse Charged?</td>
<td>{{ document.reverse_charged? }}</td>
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
</tr><tr>
<td>Payments</td>
<td>{{ document.payments }}</td>
<td>Refer to Payment reference.</td>
</tr><tr>
<td>Tags</td>
<td>{{ document.tag_list }}</td>
<td>Each element is a tag.</td>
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
<td>Tax 1 rate</td>
<td>{{ document_item.tax_1_rate }}</td>
<td></td>
</tr><tr>
<td>Tax 2 rate</td>
<td>{{ document_item.tax_2_rate }}</td>
<td></td>
</tr><tr>
<td>Subtotal</td>
<td>{{ document_item.subtotal }}</td>
<td>Quantity * UnitPrice. Output format: [amount] [currency ISO-code] (e.g. 235.00 USD)</td>
</tr><tr>
<td>Gross Amount</td>
<td>{{ document_item.gross_amount }}</td>
<td>Subtotal - Discount. Output format: [amount] [currency ISO-code] (e.g. 235.00 USD)</td>
</tr>
<tr>
<td>Total Amount</td>
<td>{{ document_item.total_amount }}</td>
<td>Subtotal - Discount + TaxAmount. Output format: [amount] [currency ISO-code] (e.g. 235.00 USD)</td>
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
<td>{{ payment.payment_method_text }}</td>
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
<td>VAT Number</td>
<td>{{ contact.vat_number }}</td>
<td></td>
</tr><tr>
<td>Name of the contact person</td>
<td>{{ contact.contact_name }}</td>
<td>Only when the contact is a company.</td>
</tr><tr>
<td>Formatted address</td>
<td>{{ contact.formatted_address }}</td>
<td></td>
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
<td>Phone 1</td>
<td>{{ contact.phone_1 }}</td>
<td></td>
</tr><tr>
<td>Phone 2</td>
<td>{{ contact.phone_2 }}</td>
<td></td>
</tr><tr>
<td>E-mail address</td>
<td>{{ contact.email }}</td>
<td></td>
</tr><tr>
<td>Web address</td>
<td>{{ contact.web }}</td>
<td></td>
</tr><tr>
<td>EU member</td>
<td>{{ contact.eu_member? }}</td>
<td>Return true if the contact is based in the EU</td>
</tr>
</table>