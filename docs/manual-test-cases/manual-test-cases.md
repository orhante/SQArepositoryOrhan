# Manual Test Cases – nopCommerce

## Test Environment
- System under test: nopCommerce
- Test type: Manual testing
- Browser: Google Chrome
- Environment: Web application

## Test Cases

| ID | Test Scenario | Test Steps | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| TC-01 | Valid customer registration | Open Register, enter valid details and submit | Account is successfully created | Actual Result: Customer account was successfully created| Pass |
| TC-02 | Invalid email registration | Enter an invalid email address and submit | Validation message is displayed | Please enter a valid email address | Pass |
| TC-03 | Valid customer login | Enter registered email and correct password | Customer successfully logs in | PCustomer successfully logged in | Pass |
| TC-04 | Login with incorrect password | Enter registered email and incorrect password | Login is rejected and an error message is displayed | The credentials provided are incorrect | Pass |
| TC-05 | Search for an existing product | Enter an existing product name in the search field | Matching product is displayed | The search displayed the Apple MacBook Pro product priced at $1800 | Pass|
| TC-06 | Add product to shopping cart | Open a product and click Add to cart | Product is added to the shopping cart | The Apple MacBook Pro was successfully added to the shopping cart with a quantity of 2| Pass|
| TC-07 | Maximum allowed quantity | Set product quantity to 10000 and update cart | System accepts the maximum allowed quantity and calculates the total correctly | The maximum quantity of 10000 was accepted by the system. | Pass|
| TC-08 | Quantity above maximum limit | Enter quantity greater than 10000 | System rejects the quantity and displays a validation message | The maximum quantity allowed for purchase is 10000 | Pass |
| TC-09 | Checkout without accepting terms | Proceed to checkout without accepting terms | Checkout is blocked and a validation message is displayed | Please accept the terms of service before the next step | Pass |
| TC-10 | Complete checkout as logged-in customer | Log in, add a product to cart and complete checkout | Order is successfully placed | The order was successfully placed. Billing address was displayed and payment method was Check / Money Order with Pending status. | Pass |
| TC-11 | Verify order in customer account | Place an order and open My Account > Orders | The placed order is displayed | The newly placed order was successfully displayed in the customer account. Shipping method was Ground and shipping status was Not yet shipped | Pass |
| TC-12 | Edit customer information | Open customer account, edit personal information and save | Updated information is saved | The customer info has been updated successfully. | Pass |
| TC-13 | Add product to wishlist | Open a product and click Add to wishlist | Product appears in the wishlist | The selected product was succe ssfully added and displayed in the wishlist| Pass |
| TC-14 | Remove product from shopping cart | Add one product and remove it from the cart | Shopping cart becomes empty | The product was successfully removed from the shopping cart and the cart became empty.| Pass |
| TC-15 | Verify order status | Compare order status in customer account with admin order details | Order status is consistent in both views | The order status was Pending in both the customer account and the administrator order view | Pass |

## Test Execution Summary

- Total test cases: 15
- Passed: 4
- Failed: 0
- Not Run: 11

Note: Test cases marked as Not Run must be executed before the final test report. Actual results and statuses must reflect observed application behaviour.