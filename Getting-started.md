With this tutorial you will learn how to make your designs real using Quaderno-Templates engine from scratch. In this example, we will guide you through the creation of an Invoice template.

## Skeleton
First of all, remember that a template is an HTML file with some special tags embedded. This way, at the beginning, it will look like a standard HTML page. Let's create then a simple HTML skeleton:

```html
<html>
<head>
  <title>My invoice #00025</title>
</head>
<body>
  <div id="content">
    <table>      
      <tr>
        <td colspan="2"><img src="http://example.org/background.png" width="150" /></td>
      </tr>      
      <tr>
        <td colspan="2" class="right">
          <p>
            <strong>Sheldon Cooper</strong><br />
            2311 N. Los Robles. Apartment 4A<br />
            Pasadena. Los Angeles county, California.<br />
            United States of America, Planet Earth.
          </p>
        </td>
      </tr>
      <tr>
        <td colspan="2" class="center">
          <h1>Invoice</h1>
        </td>
      </tr>
      <tr>
        <td>
          <p><strong>Number:</strong> #00025</p>
          <p><strong>Issue date:</strong> 07/12/2012</p>
          <p><strong>PO Number:</strong> 0001</p>
        </td>
        <td>&nbsp;</td>
      </tr>
      <tr>
        <td colspan="2">
          <table id="items">
            <thead>
              <tr>
                <th>Description</th>
                <th>Quantity</th>
                <th class="right">Unit price</th>
                <th class="right">Amount</th>
              </tr>
            </thead>
            <tfoot>
              <tr>
                <td colspan="4">
                  <p>Subtotal: 1345.00 USD</p>
                  <p>Discount: 10%</p>
                  <p>Tax 1: 18%</p>
                  <p>Total: 1428.39 USD</p>
                  <p>Exchange: 1098.26 EUR</p>
                </td>
              </tr>
            </tfoot>
            <tbody>
              <tr>
                <td>Item 1</td>
                <td>2</td>
                <td class="right">25.00 USD</td>
                <td class="right">50.00 USD</td>
              </tr>
              <tr>
                <td>Item 2</td>
                <td>1</td>
                <td class="right">250.00 USD</td>
                <td class="right">250.00 USD</td>
              </tr>
              <tr>
                <td>Item 3</td>
                <td>1</td>
                <td class="right">1045.00 USD</td>
                <td class="right">1045.00 USD</td>
              </tr>
            </tbody>
          </table>
        </td>
      </tr>
      <tr>
        <td colspan="2">
            <p><strong>Due date:</strong> 30/12/2013</p>
            <p><strong>Payment details:</strong> Cash</p>
            <p><strong>Notes:</strong> Bazinga!</p>
        </td>
      </tr>
    </table>
  </div>
  <div id="footer">
    <p>
      <strong>Geek Physicians, Inc. - Tax ID: 481516</strong><br />
      42 The Answer St., New York, NY 4815 - USA.<br />
      Phone: 4-815-162342 - E-mail: thecakeisalie@geekphys.org
    </p>
  </div>
</body>
</html>
```
With this, it is time now to turn it into a template using the Quaderno-Template engine. Let's see how!

## Header
First things first. That logo it is being used is beautiful, but what if you use this template for another account? And if the logo URL changes? It is always better to refer to the *account.logo_url* variable, defined in your Quaderno account settings. So let's change it:

```html
{% if account.logo_url != "" %}
  <tr>
    <td colspan="2"><img src="{{account.logo_url}}" width="150" /></td>
  </tr>
{% endif %}
```
Why is our tag surrounded by that {% if ... %} block? Well, it is possible that a logo has not been set in the account, so it is always a good practice to check first if variables exist.

Now, it is time for the contact information:
```html
<p>
  <strong>{{contact.full_name}}</strong><br />
  <optional>{{contact.tax_id}}<br /></optional>
  {{contact.street_line_1}}<br />
  {{contact.city}} {{contact.region}} {{contact.postal_code}}<br />
  {{contact.country}}
</p>
```
Easy, isn't it? Remember you can always head to [Template variables] (https://github.com/quaderno/quaderno-templates/wiki/Variables) reference to look for more possible tags.

## Core
Let's focus on the main body of our invoice: the invoice itself. We will start with the document information which is above the items list:
```html
<td>
  <p><strong>{{labels.number}}: </strong>{{document.number}}</p>
  <p><strong>{{labels.issue_date}}: </strong>{{document.issue_date | date: "%d/%m/%Y"}}</p>
  {% if document.po_number != "" %}<p><strong>{{labels.po_number}}: </strong>{{document.po_number}}</p>{% endif %}
</td>
```
There are a couple of interesting things here:
* The *issue_date* is a date and, as such, its output can be formatted using the _date_ filter (more info in the [Liquid Syntax] (https://github.com/quaderno/quaderno-templates/wiki/Liquid-syntax) page).
* As we did with the logo, here _PO Number_ is an optional field, so we first check if it exists.
* Note the use of labels in this snippet of code. These labels are used for immediate translation into other languages, so you should use it as much as possible. Remember you can always head to [Template labels] (https://github.com/quaderno/quaderno-templates/wiki/Labels) reference to look for more possible labels.

Now, it is time to start with the list items. The code in our skeleton is completely _hardcoded_, there should be a way to code it in a more generic way. Indeed, there is, and thanks to Liquid it is possible in Quaderno-Templates. This is the way it can be coded:
```html
<table id="items">
  <thead>
    <tr>
      <th>{{labels.description}}</th>
      <th>{{labels.quantity}}</th>
      <th class="right">{{labels.unit_price}}</th>
      <th class="right">{{labels.amount}}</th>
    </tr>
  </thead>
  <tfoot>
    <tr>
      <td colspan="4">
        <p>{{labels.subtotal}}: {{document.subtotal}}</p>
        {% if document.discount != 0 %}
        <p>{{labels.discount}}: {{document.discount}}</p>
        {% endif %}
        {% for tax in document.taxes %}
        <p>{{tax.label}}: {{tax.amount}}</p>
        {% endfor %}
        <p>{{labels.total}}: {{document.total}}</p>
        {% if document.exchange != document.total %}<p>{{labels.exchange}}: {{document.exchange}}</p>{% endif %}
      </td>
    </tr>
  </tfoot>
  <tbody>
    {% for item in document.items %}
    <tr>
      <td>{{item.description}}</td>
      <td>{{item.quantity}}</td>
      <td class="right">{{item.unit_price}}</td>
      <td class="right">{{item.subtotal}}</td>
    </tr>
    {% endfor %} 
  </tbody>
</table>
```
Again, labels are used to ensure correct display in different languages. But the most important point here is how we traverse the list of items there is in the document.

This is done with a _for_ loop. We use _document.items_, which is a collection of objects, and we traverse through each object in the collection. This way, it is possible to print as many rows as items there are in the collection. No more, no less. If you need more information on how to use the _for_ blocks, please refer to the [Liquid syntax] (https://github.com/quaderno/quaderno-templates/wiki/Liquid-syntax) page.

Finally, every invoice needs the last counts with stuff such as total, discount or taxes applied:
```html
<td colspan="2">
    {% if document.due_date > 0 %}
    <p><strong>{{labels.due_date}}: </strong>{{document.due_date}}</p>
    {% endif %}
    {% if document.payment_details != "" %}
    <p><strong>{{labels.payment_details}}: </strong>{{document.payment_details | textilize}}</p>
    {% endif %}
    {% if document.notes != "" %}
    <p><strong>{{labels.notes}}: </strong>{{document.notes | textilize}}</p>
    {% endif %}
</td>
```
This snippet should not present any difficulty at all. There is only one new thing, which is the _textilize_ filter. This filter takes the input (_document.payment_details_ or _document.notes_) and outputs its content with HTML (if any) processed.

## Footer
We are on our way to the end of this tutorial, and now we should focus on our footer. Fair enough:
```html
<div id="footer">
  <p>
    <strong>
      {{account.full_name}} - {{labels.tax_id}}: {{account.tax_id}}
    </strong> <br />
    {{account.street_line_1}} - {{account.city}} {{account.region}} {{account.postal_code}} - {{account.country}}.
    <br />{{labels.phone}}: {{account.phone_1}} - {{labels.email}}: {{account.email}}
  </p>
</div>
```
It's the same way we have done in the rest of the tutorial. Using labels as much as possible and changing hardcoded values for Quaderno-Templates variables.

## Final tune-ups
Even though our template is now fully working, we could still enhance a couple of things:
* The word _Invoice_ in the middle of the document may be _labeled_:
```html
<td colspan="2" class="center">
  <h1>{{labels.invoice}}</h1>
</td>
```
* The title of the HTML page can also be _labeled_:
```html
<title>{{labels.invoice}}: {{document.number}}</title>
```
* And because we all need not only data but also graphics, why don't you take some time to apply CSS? ;)

## Summing up
We hope this tutorial made things clearer from you. You can download the full example [here] (https://raw.githubusercontent.com/quaderno/quaderno-templates/master/professional.html) (with CSS included).

Remember you have more information on the [Liquid syntax] (https://github.com/quaderno/quaderno-templates/wiki/Liquid-syntax) page and in the [Template variables] (https://github.com/quaderno/quaderno-templates/wiki/Variables) reference, [Template labels] (https://github.com/quaderno/quaderno-templates/wiki/Labels) reference and [Template filters] (https://github.com/quaderno/quaderno-templates/wiki/Filters) reference.