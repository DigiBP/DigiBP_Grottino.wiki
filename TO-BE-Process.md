Digitalisation would help integrate the order-management process with systems and applications. It would lead to less or no human participation. More transactions can be handled in less time, with less chances of error, leading to more productivity. In the To-Be process, there are three main things:

* **User Interface** – A bot is being used as user interface to receive orders from the customers.

* **Business Logic** – Decision tables would be used to set up business rules and separate business logic from the process. 

* **Data Access** – Order date and customer data would be stored in Google sheets which would be accessed during process execution.

The customer places an order using website or order bot.

The customer is prompted to enter any incomplete information by the order bot.

_Assumption 1: The order form received has no missing information._

_Assumption 2: The order form also has payment and shipping preferences and details._

The stock availability is checked against available stock. 

* If stock available, process order = “yes”

* If stock not available, process order = “no”

If process order = “yes”, a unique order number is added to the order. At this point, we evaluate the customer type and a discount is applied based on the result. The customer type is evaluated based on customer monthly spending and number of years of relationship with the company. The decision table below shows the input values based on which customer type is decided and discount percentage is calculated.

Input 1: Customer Since - number of years since 1st order place by the customer.

Input 2: Monthly Spending - Total value of all of customer’s orders is taken and monthly average calculated based on that.

Output 1: Customer Type – Low value, Medium value or High value.

Discount offered: Low value (0%), Medium value (10%) or High value (15%). 

