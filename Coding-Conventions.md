To maintain standard of code quality and consistency throughout the project, we have decided to adhere to the following coding conventions and processes:

# General Coding Style

- Naming Conventions:

  - Use camelCase for variables, functions, and object properties.
    - `let userName = "JohnDoe";`
    - `function calculateTotalAmount() { ... }`

  - File names should be in camelCase for routes.
    - `paySomeone.tsx`

  - File names should be in PascalCase for components.
    - `AcountCard.tsx`

- Comments and Documentation:
  - Use `//` for single-line comments and `/* ... */` for multi-line comments.

- Code Formatting:
  - Use 2 spaces for indentation.
  - Always include a space after keywords like `if`, `for`, `while`.
  - Use single quotes for strings, unless a string contains a single quote that would need escaping.

# Git Commit and Branching Conventions

- Commit Message Guidelines:
  - Use present tense and be concise.
  - Commit messages should include the feature or bug being addressed. Structure: `[Type]: [Brief Description]`
  - Examples:
    - `feat: Add login functionality`
    - `fix: Correct button alignment on homepage`
    - `refactor: Simplify user validation logic`

- Branching Strategy:
  - Use separate branches for each feature or bug fix:
  - Examples:
    - `feature/user-authentication`
    - `bugfix/fix-login-button`

- Pull Requests and Merging:
  - Feature Branches:
    - Develop each feature or bug fix in its own branch.
    - Before creating a pull request, test the feature thoroughly.
  - Develop Branch (dev):
    - Once a feature is complete and reviewed, merge it into the `dev` branch in a team meeting.
    - Resolve any conflicts collectively to ensure everyone understands the changes and is satisfied with the final merge.
  - Main Branch (main):
    - After some features are merged into `dev` and tested, the `dev` branch will be merged into the `main` branch for deployment.

# Code Review Process

- Peer Review:
  - All features must go through a peer review before merging into the dev branch.
  - At least one other team member must review the code and provide feedback.

- Code Quality Check:
  - Ensure adherence to coding conventions, proper documentation, and code readability.

- Approval:
  - After addressing review comments, the reviewer will approve the merge.