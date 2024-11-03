Here are the summary of tests we have concluded.

# Functional Testing

- User Authentication:
  - Verified that login and signup functionalities work correctly, including validations for incorrect account credentials.
  - Pages with specific URLs cannot be accessed if the user is not logged in.
  - Ensured secure handling of sessions. 
  - Auto logout after 4 hours of login.

- Account Management:
  - Verified that users can view only their account details and not anyone else's.
  - Tested CRUD operations (Create, Read, Update, Delete) for user accounts using POSTMAN.

- Transaction Management:
  - Validate fund transfers between accounts, ensuring correct debits and credits, with accurate balance updates.
  - Verified error handling for scenarios like insufficient funds or invalid account numbers.
  - Test adding, viewing, editing, and deleting transactions.


# UI Testing

- Responsive Design:
  - Tested the web app on various devices and screen sizes to ensure a consistent and user-friendly experience.
  - **Ongoing** - Checking the appearance and functionality of all elements when resizing the browser window.

- UI Consistency:
  - Verified that fonts, colors, and button styles are consistent across all pages and elements.
  - Ensured that navigation flows logically and users can easily find and use features.


# Security Testing

- Session Management:
  - Validated session expiration after 1 week of inactivity. **Needs to be done** change it to 20 minutes.
  - Secure cookie attributes.

- Data Protection:
  - Ensured sensitive information, such as passwords and personal details, is encrypted using Firebase authentication.
  - **Needs to be done** - Test for vulnerabilities like SQL injection.

# Performance Testing

- Load and Stress Testing:
  - Currently, some queries are not cached, which affects the loading time of pages and routing after data is sent to the server through an Action function. We plan to stress test our web app after implementing query caching and invalidation, managed through Prisma Accelerate.

# Testing Frameworks

We will utilize Jest to test our business logic and Storybook to test our components. Jest will enable us to write unit and integration tests, ensuring that each piece of functionality works as expected in isolation. We plan to create comprehensive test cases for all critical functions, covering edge cases and expected failures to bolster our code reliability. Additionally, we will use Jest's mocking capabilities to simulate various scenarios, allowing us to test components and services without relying on external dependencies.

For UI component testing, Storybook will provide a dedicated environment to develop and showcase individual components in isolation. This will not only facilitate visual testing but also allow us to verify the behaviour of components under different states and properties. By integrating Storybook with accessibility testing tools, we can ensure our UI is usable by all individuals, adhering to web content accessibility guidelines. This is especially important considering our target audience, seniors.

In addition to Jest and Storybook, time-permitting we may explore using Cypress for end-to-end testing. This will help us simulate user interactions in the browser and verify the overall application flow, ensuring all parts of the app work together seamlessly.

Moving forward, we'll commence automating these tests in our CI/CD pipeline, by setting up appropriate GitHub Actions, to catch issues early in each feature's development cycle.

______

Update 28/10/2024:
We have found that Vitest, not Jest, is the best approach for all-round testing for our framework, Remix + Cloudflare pages. We successfully implemented it for unit testing and found that our appropriately written tests have passed. We have also done rigorous UI testing to make sure all components render properly, are continuing to implement Storybook for more thorough UI testing. If this is not successful we will look into UI testing with Vitest or Cypress.

# User Interaction Testing
With Cypress, we created a comprehensive simulation of user interactions within our Banking Simulator App to ensure each feature behaves as expected under various user conditions.

Example test on login page:
https://github.com/user-attachments/assets/3de700c5-46fa-458c-b865-4cf359544cd2

- Login and authentication testing
  - Simulate users signing in with valid, invalid, and empty credentials.
  - Verify displayed error messages where applicable.
  - Ensure users who wants to create an account and those who forgot their passwords are able to do so in their respective pages.

- Sign up and forgot password
  - Simulate user sign up with valid, invalid, and empty inputs.
  - Verify displayed error messages success alerts where applicable.
  - Ensure users can return to sign in page.

- Home
  - Ensure all the details of the user accounts and credit amounts are displayed.
  - Ensure users are able to navigate to all available tabs from the current page.

- Transaction History
  - Ensure all the details are present, including transaction summary and individual transaction details.
  - Verify filter, search, and download PDF statement.
  - Ensure users are able to navigate to all available tabs from the current page.

- Upcoming payments
  - Ensure all elements are present, including recurring payments, upcoming payments, and future one-off payments.
  - Simulate users using the edit recurring transaction function.
  - Ensure users are able to navigate to all available tabs from the current page.

- Cards
  - Ensure all details on each card is present for both credit and debit cards.
  - Simulate users using the card carousel and hide/show button.
  - Ensure users are able to navigate to all available tabs from the current page.

- Settings
  - Ensure all settings details are included, such as name, password, and text size change.
  - Simulate users changing the settings and whether they are saved.
  - Ensure users are able to navigate to all available tabs from the current page.

- Pay: transfer between accounts
  - Ensure all the required details and functions are present like payment scheduling, account selection, amount, and description.
  - Simulate user creating valid and invalid internal transactions.
  - Verify displayed errors where applicable.
  - Ensure users are able to navigate to all available tabs from the current page.

- Pay: external payments
  - Ensure all the features and required functions are included, such as payment methods.
  - Simulate user making valid and invalid external transactions.
  - Verify displayed errors where applicable.
  - Verify transaction on both sender's and recipient's account of the transaction.
  - Ensure users are able to navigate to all available tabs from the current page. 


https://github.com/user-attachments/assets/3de700c5-46fa-458c-b865-4cf359544cd2

