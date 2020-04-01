The current order-management process is people-intensive. The orders are collected manually and the internal requests are routed across different departments or units manually by employees. 
The order from the customer arrives as unstructured data in the form of the following:

o	An image of the order form attached to an email.

o	Paper form with free text.

The different departments involved in this process and the tasks they handle are described below:

## Sales department:

The order is received, and the order integrity is checked, i.e., completeness and validity of data. The order form contains data like name and contact details of the customer; quantity, kind and size of paper; payment details, shipping details, etc. The sales staff check for incomplete data in the order form, and if it is so, would send an email to the customer regarding the same or make a phone call. After receiving the complete order from the customer, the sales staff adds a unique order number to it. The order details are entered in the orders database. The customer details are checked in customer database. In case of new customer, customer data is added, or updated in case of existing customer in case of any change in the information. The order is then sent to the inventory department where availability of the stock is checked. 

After receiving the stock status from the inventory department, the sales department employee prepares a quote for order and sends it to the customer. In case of non-availability of stock, the order is canceled, and the customer is informed on phone or via email.
 
Customer payment is managed by the finance department. The payment confirmation is received from finance department along with the receipt, which is sent to the customer. At the same time, a message is sent to inventory department to package the order.

The shipping confirmation is received from the shipping department, which is sent to the customer. After receiving delivery confirmation message from shipping department, order is closed. 

## Inventory department:

The inventory department employee checks the stock against the customer order and informs the sales department if stock is available or not.

After receiving the message from sales department to process the order, the inventory department employee packages the order and sends the package to shipping department. At the same time, the stock status is updated.

## Finance department:

The payment is received from the customer which is either cash or cheque. In case of cash payment, a paper receipt is prepared. In case of cheque payment, verification is done, and an electronic receipt is prepared. Once payment is processed, the finance department employee sends a message to the sales department along with the receipt. A message is sent to the shipping department as well.

## Shipping department:

The shipping department employee decides the shipping partner after checking the order details and business rules, and prints the shipping label. The shipping company is informed, and pickup is arranged. Once the package is picked up for delivery, sales department is informed. Once delivery confirmation is received from the shipping company, a message is sent to the sales department.

As is evident from above, the sales order moves from one department to the other, needs approvals and there are many decisions to be taken in the process at different points. 
