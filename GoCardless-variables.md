This page shows the mapping between GoCardless fields and Quaderno templates variables.

## Customers

| GoCardless Field | Template Code |
| --- | --- |
| `given_name` | {{ contact.first_name }} |
| `family_name` | {{ contact.last_name }} |
| `company_name` | {{ contact.full_name }} |
| `address_line1` | {{ contact.street_line_1 }} |
| `address_line2` | {{ contact.street_line_2 }} |
| `city` | {{ contact.city }} |
| `postal_code` | {{ contact.postal_code }} |
| `region` | {{ contact.region }} |
| `country_code` | {{ contact.country }} |
| `email` | {{ contact.email }} |

## Payments

| GoCardless Field | Template Code |
| --- | --- |
| `charge_date`| {{ document.issue_date }} |
| `amount` | {{ document_item.total_amount }} |
| `description` | {{ document_item.description }} |