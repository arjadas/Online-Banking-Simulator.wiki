- Feature Branches:
  - Develop each feature or bug fix in its own branch.
  - Before creating a pull request, test the feature thoroughly.

- Develop Branch (dev):
  - Once a feature is complete and reviewed, merge it into the `dev` branch in a team meeting.
  - The dev branch is the main integration branch where all completed features and bug fixes are merged.
  - Resolve any conflicts collectively to ensure everyone understands the changes and is satisfied with the final merge.

- Main Branch (main):
  - After some features are merged into `dev` and tested, the `dev` branch will be merged into the `main` branch for deployment.
  - The main branch is the production-ready branch. Only stable and tested code should be merged into this branch.

**Note**

Always communicate any significant changes to the team, and ensure all members are on the same page before merging into main to maintain a stable and reliable deployment process.