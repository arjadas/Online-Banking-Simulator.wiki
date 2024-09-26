# Attendees
- Aden Diamond
- Arja Das
- Fahim Faysal
- Razeen Asief
- Tharathep Chaiwanichkul


# Meeting Details

**Meeting Duration:**
- 1 hour

**Agenda**
- Addressing the database capacity issue and finding a solution.
- Demonstrating the steps to reconfigure the database.
- Resolving environment setup issues for team members.

**Key Discussion**

- We faced a major disruption due to exceeding the 5 GB computation limit on the current database platform, Neon. As a result, development was halted since no data could be retrieved from the database. We didn't anticipate that we'd use 5 GB of traffic this soon. The issue occurred on 21st late at night, preventing everyone from working since then.

- Aden has been exploring alternative platforms that offer more flexibility and higher storage capacity to prevent similar disruptions in the future. More details about the new platform can be found [here](https://github.com/arjadas/Online-Banking-Simulator/wiki/Maintenance#changed-database-from-neon-to-xata).

- Aden demonstrated how to update the configuration to resume development:
  - Change the database source in the prisma.schema file.
  - Update the database access keys in the .env file.
  - Refresh the browser settings and VSCode memory to ensure all changes are applied.

- Environment Fixes for Team Members:
  - Arja and Tharathep were able to resume work smoothly after applying the fix.
  - Razeen encountered issues even after the fix. Arja looked through his VSCode and assisted by reinstalling all node modules components and clearing the previous database cache memory in the browser.
  - Fahim faced a similar issue but required an additional step: running the command 'npx prisma generate' to regenerate the client code necessary for interacting with the new database configuration.

- Due to the database issue, no major progress was made before the fix. All members are now able to resume their respective tasks.


**Next Steps:**

- **Aden**: Work on query invalidation.
- **Arja**: Monitor team members' environments to ensure smooth functionality.
- **Tharathep**: Continue working on UI components and Cards section as planned.
- **Razeen & Fahim**: Continue working on fixing the UI for their respective allocated pages.