Here are some of the tests we have thought of so far. In future, we aim to do more tests.

# Functional Testing

- User Authentication:
  - Verified that login and signup functionalities work correctly, including validations for incorrect account credentials.
  - Pages with specific URLs cannot be accessed if the user is not logged in.
  - Ensured secure handling of sessions. 
  - **Needs to be done** - Implement auto logout after a period of inactivity.

- Account Management:
  - Verified that users can view only their account details and not anyone else's.
  - Tested CRUD operations (Create, Read, Update, Delete) for user accounts using POSTMAN.

- Transaction Management:
  - Validate fund transfers between accounts, ensuring correct debits and credits, with accurate balance updates.
  - Verified error handling for scenarios like insufficient funds or invalid account numbers.
  - **Needs to be done** - Test adding, viewing, editing, and deleting transactions.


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
  - **Needs to be done** - secure cookie attributes.
  - **Needs to be done** - Test for session fixation and hijacking vulnerabilities.

- Data Protection:
  - Ensured sensitive information, such as passwords and personal details, is encrypted using Firebase authentication.
  - **Needs to be done** - Test for vulnerabilities like SQL injection.

# Performance Testing

- Load and Stress Testing:
  - Currently, the webapp loads a bit slowly due to a limitation from the database we are using. We are planning to migrate to a new database which will have faster response time.