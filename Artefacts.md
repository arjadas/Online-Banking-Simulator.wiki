# Requirements

## User Story

This user story document tries to capture some of the key tasks and goals of students and admins/teachers in using the online banking app. It focuses on making everyday banking easy and secure for students, while giving admins the access to manage accounts effectively and support students' financial experiences.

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


## Motivational Model

The Motivational model tries to demonstrate aspects of user experience while using the software. The software aims to create a safe and easy to use environment for users and a manageable system for the admins.


https://drive.google.com/file/d/1Tn8BEpP5GipH1tVf2ZdkOghzZ2CCXeJu/view?usp=drive_link

![motivational](https://github.com/user-attachments/assets/02531fba-fb1d-435e-abc8-2973fd8d4f08)



## Personas

Example client persona:

![](images/GladysDsouza.png)


Example student personas:

![](images/JohnnyMarlow.png)

![](images/ArthurJohnson.png)


Justification for the personas:
We decided to make three personas of the most common kinds of customer base that will likely be using our website. First one is a hypothetical person named Amy - who would be taking the role of an admin and will be teaching the students how to operate the website. Second one is another hypothetical general client named Arthur, an elderly gentleman, who wants to learn how to make and receive payments through the use of the internet. We then have Johnny as our last hypothetical client - who, although afraid of the digital world, however eager to learn to setup recurring bills for his rent/utilities without having the hassle to do everything manually.

# Design

## System Architecture

We are utilising **RedwoodJS**, an opinionated (best-practices built-in) full-stack web app framework. Using this will speed up the development of our app since RedwoodJS includes many tools and paradigms out of the box, including **React** for the front end, **NodeJS** for the back end, **GraphQL** for API requests between the front and back ends, **Prisma** for an object-relational mapping tool (with major **SQL** flavours supported), security and authentication patterns (with external authentication provider support, for which we will use **Firebase Auth**, instead of building our own authentication, for security and time-saving purposes), and **Jest** and **Storybook** testing frameworks (that we will be able to connect to our **GitHub** Version Control repository, through GitHub Actions), which can all be created with a single script. Using RedwoodJS will also help our team to write more cohesively and coherently, by using a single standard.

On the React front-end, we will utilise **Redux** for a state management pattern. This will help us maintain a consistent state management solution, with Redux's central state management strategy, as opposed to haphazard state patterns that may arise if vanilla React were used. **Redux DevTools** will also help greatly with component debugging, adding to the time saved by using this library. Additionally, on the front-end, we will use the **Geist** UI component library, for its minimal and pleasing UI components that will not need much custom CSS. This will also appeal to our client's target audience, since a minimal UI will be easy to read, grasp and understand for elderly users, including the **Inter** typeface that is included with Geist.

On the back-end, we will connect the RedwoodJS Prisma ORM to a local **SQLite** database for development, which will be useful for its simplicity and portability. However, for production, this likely would not be a suitable solution, depending on the hosting service. We would likely set up a remote SQL server with MySQL or PostgreSQL etc, depending on the needs of our App's framework at the time and the platforms feasible to use.

We will also create an Admin Console/Dashboard using **NocoDB**, an open-source "no-code" database UI platform that will allow any administrators to modify the data in the database, secured using Firebase Auth and role-based authentication, through the NocoDB ExpressJs middleware. This will for example, allow the client/class instructors to delete/create/modify simulated bank accounts and transactions manually by connecting to the same database as the Prisma ORM is connected to if the need to do so arises, or to help during development. We may also create and integrate a custom UI to use Firebase Auth API to allow the deletion/creation/modification of user accounts, or just redirect to the Firebase console for this workflow.

We will also use **Docker** and GitHub to streamline our development, testing, and deployment processes through a robust CI/CD pipeline. Docker will play a crucial role by allowing us to package our entire application, including the RedwoodJS React front-end, the RedwoodJS back-end with the SQL database being used, and the Admin Console, into portable containers, ensuring that it runs consistently across different environments, whether on a developer’s local machine, a testing environment, or a production server, and to maintain consistency for collaborating and version controlling.

See below for a system architecture diagram:

![Architecural Design drawio (1)](https://github.com/user-attachments/assets/c7c73c28-d4cc-4908-a8df-da9cc818df58)

## Database Models

See below for a domain model:

![domain drawio](https://github.com/user-attachments/assets/8128e154-51cb-4456-b2be-fb5d2c3a8f8d)

See below for a database entity relationship model:

![erd drawio](https://github.com/user-attachments/assets/a3701994-99d5-485f-8249-e23a07095651)

Note:
- The 'amount' key of Transaction will store the amount in cents.
- The 'recipient_address' key of Transaction will either store a {"BSB": 633000, "ACC": 123123123}, {"biller_code": 1234, "CRN": 5678901234} or a {"payID": "0412323123"} object.
- The 'frequency' key of ReccuringTransaction will store a {"unit": "days", "amount" 1}, {"unit": "weeks", "count": 2, "mon": true, "tue": false, "wed": false, "thu": false, "fri": false, "sat": true, "sun": false}, {"unit": "months", "count": 2, "occurence1": false, "occurence2": false, "occurence3": true, "occurence4": false, "mon": true, "tue": false, "wed": false, "thu": false, "fri": false, "sat": true, "sun": false}, or a {"unit": "years", "count" 1, "date" "02-03"} object.
- If a 'mock' transaction is made, so that the transaction is settled no matter the recipient address, if the account is not found from an address then a MockUser will be created on the fly. There will be pre-stored MockUsers to emulate example senders and recipients, like a landlord, tenant, nephew, or electric company.


## Process Diagram

System Sequence Diagram for transaction

![System Sequence](https://github.com/user-attachments/assets/d59e412c-779e-47ff-98b6-e57cebe7850c)

To make a transaction, the user is required to be on the online banking simulator. In this example we assume that the user has logged in successfully on to their personal account. While logged in, the user can make a transaction to other users. When the user tries to make a transaction, the server will perform a test to determine whether the accounts, both the sender and the recipient, are valid (exist on the server and enough balance). If the accounts are valid, the server will carry out the transaction and update a new balance. If the accounts are invalid, the server will return an error.

## Web Interface / UI

![Home](https://github.com/user-attachments/assets/8ffc0562-352b-40e3-ae9d-da7da9ccff9a)

![PayMenu](https://github.com/user-attachments/assets/285057ef-ab59-4b80-91f4-bfefd64edf90)

![RecurringPayment](https://github.com/user-attachments/assets/9ef510f1-d9bc-474e-a0e7-c523f2870769)

![TransactionHistory](https://github.com/user-attachments/assets/7639263e-34d2-4fd5-bde0-b808ba625ec8)

![image](https://github.com/user-attachments/assets/394c9eec-e8e2-4e03-9aef-023c395e0820)
Figma link: https://www.figma.com/design/d5msRmpVo8s1rLDC15AfUc/OnlineBanking?node-id=0-1&t=cC9z80Lko8wOediI-1

Design Goal:
- Clear, simple, and easy to navigate without having information overload. Only show necessary information while still allowing actions for more information such as drop down details on transaction history.
- Make use of icons to assist in navigation.
- Non-white and not distracting light background color to soothe the eyes.
- Use design patterns and simple buttons clustering for ease of use.