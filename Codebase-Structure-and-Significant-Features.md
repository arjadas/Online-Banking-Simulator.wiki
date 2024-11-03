# Codebase structure

We took pride in making sure our codebase is well structured, using 4 different modules for different purposes. The structure of our codebase demonstrates effective software engineering principles with its clear separation of concerns and modular design. The system is divided into distinct services - the main 'learn-to-bank' core application, a utility service ('learn-to-bank-util'), an admin console ('learn-to-bank-admin-console'), and a cron job service ('learn-to-bank-cron')- each with well-defined boundaries and responsibilities. This structure enables high cohesion, as each file handles a specific set of related functionalities while maintaining low coupling through clear interfaces and minimal dependencies between services, components, routes, etc. The dependency graph shows thoughtful organization, with the utility service providing shared functionality without creating circular dependencies. The admin console is properly isolated, handling administrative functions separately from the core business logic. The structure makes the system more maintainable and testable. It also should be noted that learn-to-bank-cron's isolation ensures that scheduled tasks don't interfere with the main application flow.

![Untitled Diagram drawio](https://github.com/user-attachments/assets/73e2fcf0-6317-41eb-8870-d677f7d09cc5)
Diagram made with Madge & Draw.io (might have to view image in new tab)

# Redux and application flow

Our plan was originally to use Redux for state management client-side. When we switched frameworks to Remix, the need to use Redux was reduced. However, we found a neat way to utilize it effectively, by constructing a "TransactionFlow", demonstrated in a simplified diagram below. This special method allows us to use a global state to see the current transaction details and use buttons to navigate to the desired page and use the desired account from the AccountCard. The state of the current TransactionFlow is displayed through a loading indicator on the 'Pay' button/

![mermaid-diagram-2024-11-03-214556](https://github.com/user-attachments/assets/8d7c54db-289c-48dd-adec-266663a87b42)
Diagram made with Mermaid

# Features we are proud of
- The use of a proper relational database
- Infinite scrolling to view upcoming payments
- A worker that settles these payments
- An admin console to perform CRUD operations from our database with RBAC through the use of middleware
- A robust authentication system
- A clean user interface using Geist, with thoughtful design choices.


