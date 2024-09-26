# Attendees
- Aden Diamond
- Arja Das
- Fahim Faysal
- Razeen Asief
- Tharathep Chaiwanichkul


# Meeting Details

**Meeting Duration:**
- 1 hour 10 minutes

**Agenda:**
- Overview of current project status and development tools
- Discussion of backend and frontend tasks
- Branching strategy for feature development
- UI/UX improvements and consistency

**Key Points Discussed:**

- Project Setup and Tools
  - We'll be using Remix instead of RedwoodJS, Vite and NPM for development.
  - Aden explained why this change was made. Details can be found [here](https://github.com/arjadas/Online-Banking-Simulator/wiki/Maintenance#changed-framework-from-redwoodjs-to-remix).
  - Docker is being integrated at the moment to strealine development, however, we won't have to worry about it in future as we'll be deploying on the cloud.
  - Prisma is being used for database management, with schema changes and migrations discussed.

- Backend Development:
  - Discussed handling of environment variables for local and deployed databases.
  - Discussion about implementing recurring and default payment features.
  - Discussion about managing database schema and data consistency.

- Frontend Development:
  - Discussion about refining UI components.
  - Using cards for consistency across the pages and use splash colour technique.

- Branching Strategy:
  - Arja explained how feature-specific branches should be created and merged into the development branch.
  - Final integration into the main branch will occur after testing and review.
  - The main branch will be deployed.
  - A list of conventions that was discussed can be found [here](https://github.com/arjadas/Online-Banking-Simulator/wiki/Coding-Conventions).

**Next Steps:**
- Finalize UI components and ensure backend integrations are functional.
- Prepare for the next meeting with a fully deployed database and live app testing.
- Continue refining and testing the app to ensure readiness for deployment.