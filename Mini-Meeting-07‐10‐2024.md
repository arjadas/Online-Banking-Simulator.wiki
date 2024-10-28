# Attendees
- Arja Das
- Fahim Faysal


# Meeting Details

**Meeting Duration:**
- 1 hour

**Agenda:**
- Fix issues with Transactions page UI.
- Merge the changes to dev

**Key Discussion:**

- Usernames Display in Transactions:
  - Issue: Transactions made to another user were displaying only the account name (e.g., "netsaver," "debit," or "credit account") instead of the recipient's username.
  - Action: Arja requested Fahim to modify the display logic so that, for transactions involving another user, the username should be displayed. If the transaction was within the same account, the account name could remain.
  - Resolution: Fahim initially believed it was a backend issue and sought Arja's assistance. Arja investigated and resolved the issue, ensuring the correct usernames are displayed in relevant transactions.

- Search Bar Issue:
  - Issue: Fahim was also facing challenges with implementing the search bar for the Transactions page. While it was functioning properly for searching by date, it could not detect or search by usernames or account names.
  - Resolution: Arja reviewed the problem and fixed the issue, ensuring the search functionality now works correctly for both account names and usernames, as well as dates.

- Lastly, we merged the updates to the dev branch, following the protocol and code review.