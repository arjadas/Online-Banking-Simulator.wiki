# Attendees
- Aden Diamond
- Arja Das
- Fahim Faysal
- Razeen Asief
- Tharathep Chaiwanichkul


# Meeting Details

**Meeting Duration:**
- 1 hour 15 minutes

**Key Discussions:**

- Code Review and Merging Practices:
  - Arja pointed out issues with the current workflow, reminding the importance of holding review sessions before merging code. 
  - All members are expected to review and comment during these sessions to ensure quality before committing changes to the main branch.
  - Everyone should conduct merges during group meetings or at least with someone for better collaboration.

- Database Issues:
  - The database integration had issues, specifically regarding old configurations involving Postgres. Aden mentioned moving to Cloudflare D1, which is expected to simplify database operations.
  - Arja will help anyone who is facing issues to migrate to the new database platform after the meeting.
  - Credentials, such as wrangler.toml and .env were found in the repository that should be excluded via ".gitignore". These files were mentioned in the .gitignore, but still got uploaded to the repository. Arja will try to fix it.

- Task Delegation and Progress Updates:
  - Aden expressed concern about the UI. He asked the UI team to properly use the Geist components and cards to make the visual appealing.
  - Razeen, Fahim, and Tharathep were assigned tasks related to UI improvements.
  - Tharathep agreed to connect the cards to the database and make necessary changes to the schema.prisma.
  - The admin console requires additional help, specifically with creating and editing functions, which are currently not working.

- Feature Implementations and Fixes:
  - Fahim showed everyone his current progress with the transactions page. His implementation of the search bar, and modification of the placement positions of different components to make it look nicer.
  - Arja started working on fixing an issue where same user account was appearing several times in pay someone page. It needs to be unique. He will also start working on implementing the pdf download feature.
  - We discussed about the download feature for statements, fixing transaction display issues (decimal handling), and adjusting the UI to ensure proper scaling with text size.
  - The transactions should be displayed with the most recent transactions being displayed first.
  - There were requests to improve the experience for transferring money between accounts. Some bugs were reported with the website, such as application errors when switching pages. Arja will try to fix it while doing the route management.

- Notifications and Default Data:
  - notifications system will inform users of transactions, though not in real-time. Notifications will be displayed as a badge showing unread messages.
  - There was a discussion about creating default payment data for new users so that they could better understand transaction history features. Aden told that it isn't necessary as we will have some default users in pay someone page.

**Notes:**
- Entire Team should follow proper code review and merging practices.
- We can skip automatic account deletion because the client mentioned she wanted this feature because users with similar name couldn't use the webapp. We are making use of emails which is unique for everyone and won't raise any issue like that.