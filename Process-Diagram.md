# System Sequence Diagram for transaction

![Transaction](https://github.com/user-attachments/assets/40628816-b7b6-4cd7-b185-5f4cb9e15a06)

To make a transaction, the user is required to be on the online banking simulator. In this example we assume that the user has logged in successfully on to their personal account. While logged in, the user can make a transaction to other users. When the user tries to make a transaction, the server will perform a test to determine whether the accounts, both the sender and the recipient, are valid (exist on the server and enough balance). If the accounts are valid, the server will carry out the transaction and update a new balance. If the accounts are invalid, the server will return an error.
