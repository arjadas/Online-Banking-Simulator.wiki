See below for a domain model:

![domain drawio](https://github.com/user-attachments/assets/8128e154-51cb-4456-b2be-fb5d2c3a8f8d)

See below for a database entity relationship model:

![erd drawio](https://github.com/user-attachments/assets/a3701994-99d5-485f-8249-e23a07095651)

Note:
- The 'amount' key of Transaction will store the amount in cents.
- The 'recipient_address' key of Transaction will either store a {"BSB": 633000, "ACC": 123123123}, {"biller_code": 1234, "CRN": 5678901234} or a {"payID": "0412323123"} object.
- The 'frequency' key of ReccuringTransaction will store a {"unit": "days", "amount" 1}, {"unit": "weeks", "count": 2, "mon": true, "tue": false, "wed": false, "thu": false, "fri": false, "sat": true, "sun": false}, {"unit": "months", "count": 2, "occurence1": false, "occurence2": false, "occurence3": true, "occurence4": false, "mon": true, "tue": false, "wed": false, "thu": false, "fri": false, "sat": true, "sun": false}, or a {"unit": "years", "count" 1, "date" "02-03"} object.
- If a 'mock' transaction is made, so that the transaction is settled no matter the recipient address, if the account is not found from an address then a MockUser will be created on the fly. There will be pre-stored MockUsers to emulate example senders and recipients, like a landlord, tenant, nephew, or electric company.

