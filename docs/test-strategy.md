# Test Strategy
## 1. Functional scope
This project focuses on testing the main customer-facing and administrative functionalities of the nopCommerce online store.

The functional scope includes:

- Customer registration and login.
- Product search and browsing.
- Shopping cart management and quantity validation.
- Checkout process and order placement.
- Customer account information management.
- Wishlist functionality.
- Order status verification by customers and administrators.

The testing aims to verify that these features work correctly under normal conditions and that the system handles invalid inputs and unexpected user actions appropriately.
## 2. Test levels and tools
The project uses different levels of testing to verify the quality and reliability of the nopCommerce application.

Manual testing: Test cases are executed manually to verify registration, login, product search, shopping cart, checkout, wishlist and order management.

UI testing: Playwright is used to automate important user journeys through the browser.

API testing: API requests are tested to verify that endpoints return the expected responses and handle invalid requests correctly.

Unit testing: Unit tests are used to verify individual parts of the application where source code is available.

Tools used in the project include:

Manual test cases and test execution documentation.

Playwright for browser automation.

Postman or an equivalent tool for API testing.

Git and GitHub for version control and project management.
## 3. Test data and environment
Testing is performed using the nopCommerce application in a test environment.

The test data includes:

Valid and invalid email addresses.

Test customer accounts and passwords.

Existing and non-existing product names.

Products with different prices and quantities.

Valid and invalid checkout information.

Test orders and wishlist items.

Test data should be prepared before execution. Test accounts and orders should be used only for testing purposes.
## 4. Entry and exit criteria
Entry criteria:

The application is available and accessible.

The required features are ready for testing.

Test cases have been prepared and reviewed.

Test data is available.

The testing environment is working correctly.

Exit criteria:

All planned test cases have been executed.

Test results have been documented.

Failed tests and identified defects have been recorded.

Critical defects have been reported.

The test execution summary has been prepared.


## 5. Risks
The following risks may affect testing:

Environment availability: The application or test environment may become unavailable during testing.

Test data issues: Incorrect or incomplete test data may affect test results.

Time limitations: Limited time may prevent execution of all planned tests.

Application changes: Updates to the application may affect existing test cases.

Automation issues: Changes in the user interface may cause automated Playwright tests to fail.

To reduce these risks, test data should be prepared in advance, important test cases should be prioritised, and automated tests should be reviewed when the application changes.