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
          <strong>Number:</strong> #00025<br />
          <strong>Issue date:</strong> 07/12/2012<br/>
          <strong>PO Number:</strong> 0001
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
                  Subtotal: 1345.00 USD<br />
                  Discount: 10%<br />                  
                  Tax 1: 18%<br />
                  Total: 1428.39 USD<br />
                  Exchange: 1098.26 EUR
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
          <p>
            <strong>Due date:</strong> 30/12/2013<br />
            <strong>Payment details:</strong> Cash<br />
            <strong>Notes:</strong> Bazinga!
          </p>
        </td>
      </tr>
    </table>
  </div>
  <div id="footer">
    <p>
      <strong>
        Geek Physicians, Inc. - Tax ID: 481516
      </strong> <br />
      42 The Answer St., New York, NY 4815 - USA.<br />
      Phone: 4-815-162342 - E-mail: allyourbasesbelongtous@geekphys.org
    </p>
  </div>
</body>
</html>
```

## Header
First things first. That logo it is being used is beautiful, but what if you use this template for another account? And if the logo URL changes? It is always better to refer to the _account.logo_url_ variable, defined in your Quaderno account settings. So let's change it:

```html
{% if account.logo_url != "" %}
  <tr>
    <td colspan="2"><img src="{{account.logo_url}}" width="150" /></td>
  </tr>
{% endif %}
```
Why is our tag surrounded by that {% if ... %} block? Well, it is possible that a logo has not been set in the account, so it is always a good practice to check first if variables exist.