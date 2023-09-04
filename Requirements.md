## Requirements

**Top requirements**

------

**Abstracting Entities**

\- Product
  - name
  - unit price
  - thumbnail
  - sku (_**works for easy filter/search and it's unique for a given product**_)

\- Customer
  - role
  - username
  - first mame
  - last name
  - fullname (_**a method that returns the full qualified name**_)
  - tax id (_**works for easy filter/search and it's unique for a given customer**_)
  - email (_**works for easy filter/search and it's unique for a given customer**_)
  - password
  - address (_**may be ~~or not~~ split in another entity**_)

\- Order
  - order item id
  - customer id
  - order status
  - total() (_**a method that returns the total price of all items in a given order**)

\- Order Item
  - product id
  - order id
  - quantity
  - subtotal (_**a method that returns the subtotal price of a item in a given order**_)

\- Deliver
  - order id
  - follow up code
  - delivery address
  - deliver status

