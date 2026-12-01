# Regression Suite

| ID | Title | Feature | Type | Why it is in the regression suite |
|----|-------|---------|------|-----------------------------------|
| RT-01 | Register with valid data and create an account | Registration | Positive | Registration is the first step for new customers. If account creation fails, customers cannot access account features or place orders as registered users. |
| RT-02 | Register using an invalid email address without @ | Registration | Negative | The system must reject an incorrectly formatted email address. This prevents invalid customer information from being saved and protects the registration process. |
| RT-03 | Log in using correct email and password | Login | Positive | Customers need to log in to access their accounts and order information. Changes to authentication could prevent valid customers from accessing the store. |
| RT-04 | Log in using an incorrect password | Login | Negative | The system must reject incorrect credentials and display an appropriate error message. This verifies that authentication does not allow access with an invalid password. |
| RT-05 | Search for an existing product | Search | Positive | Customers rely on search to find products. Changes to the search functionality could prevent products from appearing in search results. |
| RT-06 | Add a product to the shopping cart | Cart | Positive | Adding products to the cart is essential for purchasing. If this functionality fails, customers cannot proceed with their intended purchases. |
| RT-07 | Set product quantity to 10,000 and verify the cart total | Cart | Positive | This checks the maximum permitted quantity and whether the cart calculates the total correctly. Changes to quantity validation or price calculations could affect orders. |
| RT-08 | Enter a product quantity above 10,000 | Cart | Negative | The system must reject quantities above the allowed maximum. This prevents invalid quantities from being added and protects cart calculations. |
| RT-09 | Attempt checkout without accepting the terms of service | Checkout | Negative | Customers must accept the terms before proceeding. This test verifies that checkout validation prevents orders from continuing without acceptance. |
| RT-10 | Complete checkout as a logged-in customer | Checkout | Positive | Successful checkout is essential for completing purchases and generating sales. Changes to checkout steps, customer details or payment processing could prevent orders from being placed. |
| RT-11 | Verify that a placed order appears in My Account | Orders | Positive | Customers need to see their completed orders in their account. If order history is not updated correctly, customers may not be able to track their purchases. |
| RT-12 | Edit customer information and save the changes | Account management | Positive | Customers should be able to update their personal information. Changes to account management could prevent customer details from being saved correctly. |
| RT-13 | Add a product to the wishlist | Wishlist | Positive | Wishlist functionality allows customers to save products for later. If this feature fails, customers may lose products they intended to purchase. |
| RT-14 | Remove the only product from the shopping cart | Cart | Positive | Customers must be able to remove unwanted products. Changes to cart management could leave unwanted items in the cart or display incorrect totals. |
| RT-15 | Verify that the order status in Admin matches the customer order status | Administration / Orders | Positive | Correct order status information is important for both store administrators and customers. Changes to order management could cause inconsistent order information between the administration area and customer accounts. |
