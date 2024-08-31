# Requirements

### User Story

**ID** | **Epic** | **As a** | **I want to** | **So that** | **Size estimation** | **Priority** | **Justification**
-- | -- | -- | -- | -- | -- | -- | --
1.01 | Account Management | Student | create an account with name, email, and password | I can start using the online banking application | Medium | High | Essential for user onboarding
1.02 | | Student | login and logout with simple steps | I can securely access and exit my account | Small | High | Fundamental for account security
1.03 | | Student | view my account details including BSB, account number, PayID, current balance, upcoming bills, incoming and outgoing transaction details, bank statement, and proof of account | I can manage and track my financial activities | Large | High | Crucial for personal financial management
1.04 | | Student | customize the font in my personal account | I can enhance readability and ease of use | Small | Low | Personalises user experience
1.05 | | Admin/Teacher | manage students' accounts including correcting transactions, adjusting bank balance, account details, and interest rates | I can ensure student accounts are accurate and up-to-date | Large | High | Critical for administrative accuracy
1.06 | | Admin/Teacher | create, edit, and view default transactions for students | I can ensure students have appropriate transaction setups | Medium | Medium | Ensures consistency in default transactions
1.07 | | Admin/Teacher | edit student account’s name | I can correct any mistakes in student records | Medium | Medium | Important for maintaining accurate records
1.08 | | Admin/Teacher | reset student account’s password | Students can regain access if they forget their password | Medium | High | Essential for account recovery
1.09 | | Admin/Teacher | delete student’s account | I can remove inactive or incorrect accounts | Medium | Medium | Necessary for account management
1.10 | | Admin/Teacher | view all currently active accounts | I can oversee and manage all student accounts | Large | High | Important for administrative oversight
1.11 | | Admin/Teacher | operate as a student account | I can understand the student experience | Medium | Medium | Provides insight into user experience
2.01 | Transactions | Student | make and schedule transactions | I can efficiently manage my financial transfers | Large | High | Key for managing personal finances
2.02 | | Student | create and edit recurring payments | I can automate regular payments | Medium | Medium | Useful for managing regular expenses
2.03 | | Student | save others' account information for future transactions | I don’t have to re-enter details each time | Medium | Medium | Increases convenience for future transactions
2.04 | | Student | create, edit, and view default transactions | I can manage and track standard transactions | Medium | Medium | Facilitates regular transaction management
3.01 | Notifications | Student | get notifications for transactions and upcoming bills | I stay informed about my account activities | Medium | Medium | Keeps users updated on financial status
3.02 | | Student | receive important updates in a separate notification window | I can easily find critical information | Medium | Medium | Helps in highlighting important updates
4.01 | Multi-Device Access | Student | access the app via multiple devices (mobile, tablet, or computer) | I can manage my account from any device | Large | High | Increases accessibility and flexibility
5.01 | Communication | Admin/Teacher | send messages/announcements to students’ accounts | I can communicate important information directly | Medium | Medium | Enhances communication with students


### Motivational Model

### Personas

![](images/GladysDsouza.png)
![](images/JohnnyMarlow.png)
![](images/ArthurJohnson.png)

# Design

### System Architecture
![Untitled Diagram (1)](https://github.com/user-attachments/assets/46e48c1b-75e9-4eb3-abe8-52300617589c)

We are utilising RedwoodJS, an opinionated (best-practices built-in) full-stack web app framework. Using this will speed up the development of our app since RedwoodJS includes many tools and paradigms out of the box, including React for the front end, NodeJS for the back end, GraphQL for API requests between the front and back ends, Prisma for an object-relational mapping tool (with major SQL flavours supported), security and authentication patterns (with external authentication provider support, for which we will use Firebase Auth, instead of building our own authentication, for security and time-saving purposes), and Jest and Storybook testing frameworks, which can all be created with a single script. Using RedwoodJS will also help our team to write more cohesively and coherently, by using a single standard.

### Process Diagram

System Sequence Diagram for transaction
![System Sequence](https://github.com/user-attachments/assets/d59e412c-779e-47ff-98b6-e57cebe7850c)

### Web Interface / UI

![Home](https://github.com/user-attachments/assets/8ffc0562-352b-40e3-ae9d-da7da9ccff9a)

![PayMenu](https://github.com/user-attachments/assets/285057ef-ab59-4b80-91f4-bfefd64edf90)

![RecurringPayment](https://github.com/user-attachments/assets/9ef510f1-d9bc-474e-a0e7-c523f2870769)

![TransactionHistory](https://github.com/user-attachments/assets/7639263e-34d2-4fd5-bde0-b808ba625ec8)

![image](https://github.com/user-attachments/assets/394c9eec-e8e2-4e03-9aef-023c395e0820)
Figma link: https://www.figma.com/design/d5msRmpVo8s1rLDC15AfUc/OnlineBanking?node-id=0-1&t=cC9z80Lko8wOediI-1

Design Goal: Clear, simple, and easy to navigate without having information overload. Make use of icons to assist in navigation.