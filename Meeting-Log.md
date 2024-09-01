# Client Meetings

## 09-08-2024

Meeting Duration - 15 minutes

Attendees:
- Client:
  - Cheryl Ewin
- Team:
  - Arja Das
  - Aden Diamond
  - Fahim Faysal
  - Tharathep Chaiwanichkul
  - Razeen Asief

**Agenda:**
- Project Introduction by the Client
- Overview of the Current Application and Its Limitations
- Team Introduction

**Key Points Discussed:**

- Project Introduction:
  - Client introduced the project and provided an overview of the existing web application.
  - She highlighted several key limitations of the current version, including:
    - User dissatisfaction due to the outdated user interface.
    - Lack of modern features such as payment scheduling.
  - Client wants a modern version with more features but very simple and easy to use as the students are mostly elderly people.

- Team Introduction:
  - Each team member introduced themselves to the client, briefly mentioning their roles in the project.
  - Our product owner shared the team's inspiration for choosing this project. Everyone had a common interest in improving learning experience for the elderly people.

## 16-08-2024

Meeting Duration - 20 minutes

Attendees:
- Client:
  - Cheryl Ewin
- Team:
  - Arja Das
  - Razeen Asief

**Agenda:**
- Discussion of Key Features for the Web App
- User Account Management and Security
- Transaction and Bill Management Features
- Visual Design
- Additional Functionality and Complexity Considerations

**Key Points Discussed:**

- Key Features for the Web App:
  - Client emphasised on the account creation and login process to be very simple and user-friendly, with minimal credentials possible, as our targeted users are elderly people.
  - We agreed upon:
    - Account Creation - Users will only need to provide an email, name and password. Email is chosen because for all users, it will be unique while names may not be.
    - Login - Users will login using their email and password.
  - Transaction History: Users should be able to view their transaction history for up to 2 months. Transactions older than 2 months can be removed from the database.
  - Responsive Design: The web app should be resizable so that it can be used on a variety of devices.

- User Account Management and Security:
  - Account Deletion: User accounts, if not logged in for 10 weeks, should be automatically deleted.
    - We proposed a notification system to alert users via email or in-app notification one week prior to their account deletion.
    - The client was very happy with the proposal and approved this addition.
  - Security Measure: We proposed implementing OTP (One-Time Password) as an additional security measure as real banking apps make use of it. The elderly people can learn this through our app.
    - The client appreciated the suggestion, however, expressed concerns about the complexity of the process for logging in, especially for elderly people.
    - The client prefers to avoid the potential costs associated with sending OTPs via mobile networks.

- Transaction and Bill Management Features:
  - Transaction Capabilities: Users should be able to make transactions and transfer money using BPay, PayID, or traditional methods via BSB and account number.
  - Payment Scheduling: Users should have the ability to schedule bills and make recurring payments.

- Theme and Visual Design: 
  - The client prefers a simple and visually comfortable theme.

- Additional Functionality and Complexity Considerations:
  - The client indicated to include any other features like a normal banking application, but to ensure they are not complex. The focus should be on simplicity and ease of use.

**Notes:**

Regular updates will be provided to the client as the project progresses to ensure alignment with their expectations.

## 30-08-2024

Meeting Duration - 20 minutes

Attendees:
- Client:
  - Cheryl Ewin
- Team:
  - Arja Das
  - Aden Diamond
  - Fahim Faysal
  - Tharathep Chaiwanichkul

**Agenda:**
- Review of Figma design for the web app
- Client Feedback on Transaction History Presentation
- Confirmation of Theme, Colors, and UI Elements
- Discussion on Netbank Savings Account Features
- PayID Payment Option Clarifications
- Consideration of Additional Features

**Key Points Discussed:**

- Figma Design Presentation:
  - Client was impressed with the overall design and simplicity presented in the Figma prototype.

- Transaction History preference:
  - Client requested that the transaction history be displayed as a simple list, and details only to be shown when clicked on it.
  - We confirmed with the client that the details will be shown as a drop-down, rather than a pop-up window.

- Theme and Visual Design: 
  - The client liked the theme and the background colour as it was simple and easy on the eyes.
  - The client was pleased with the positioning of the logo and buttons and other elements, expressing satisfaction with the concept.

- Netbank Savings account feature:
  - We inquired whether the client wanted a monthly interest feature for the netbank savings account. She expressed interest in including this feature if possible.

- PayID Payment Option:
  - We discussed that payID will involve users signing in with a number. The client agreed to include PayID but suggested that users could send money using a dummy phone number for simplicity, just so that they get familiar with the feature.

- Additional Features:
  - The client requested an additional section to display the user’s credit card, showing both the front and back sides along with card details.

**Notes:**

The client was happy with the concept and design as is looking forward to the completion of the project.
The team will continue working on the project, following the feedback and ensuring regular updates are provided to the client.

# Team Meetings

## 07-08-2024

Meeting Duration - 1 hour 40 minutes

Attendees - Aden Diamond, Arja Das, Tharathep Chaiwanichkul, Fahim Faysal, Razeen Asief.

**Agenda:**

- Discussion on Preferred Tech Stack
- Task Assignments
- Planning for Client Meeting
- Security Considerations
- Scheduling In-Person Meetings

**Key Points Discussed:**

- Preferred Tech Stack:

  - We discussed potential technologies for both the front-end and back-end development of the project.
  - Front-End: HTML, CSS, JavaScript, React were proposed.
  - Back-End: NodeJS, MySQL, and Python Django REST were considered.
  - We will ask tutor about the preferred tech stack for the project.

- Task Assignments:

  - Fahim: Focus on front-end development, working with HTML, CSS, JavaScript, and React. May act as Product Owner.
  - Aden: Serve as a mediator between the front-end and back-end teams while also contributing to front-end development.
  - Tharathep: Responsible for back-end development.
  - Razeen: Assist with back-end development; is also willing to work in the front-end.
  - Arja: Taking responsibility as the scrum master. Organising everything in the team. Act as the Product Owner. Also contribute in the backend.

- Planning for client meeting:
  Brainstormed questions to ask the client regarding the product's requirements. Below are some of the quesions:

  - what do you want the product to be like? web-app?
  - what components/features do you want in the web app?
  - how do you want the web-app to look like? ask for colour scheme? like position of the components.
  - need any graphics for the product? Any visual preference?
  - same name or need a new name?
  - what do you prioritise in this application? visual aesthetics or features?
  - what kind of security measure do you want in the app? just email and pass should be enough.
  - thoughts - 2FA is not related to banking and we want to focus on teaching banking instead of security measures, also this might be confusing to elderly people?

- Scheduling In-Person Meetings:

  - We agreed that Thursday at 6 PM would be the preferred time for in-person meetings.

**Next Steps:**
- Consult with the tutor on the preferred tech stack and emotional requirements for the project (what is emotional requirement?).
- Prepare questions for the upcoming client meeting to gather detailed requirements.
- Begin learning the necessary tech stack for the front-end and back-end tasks.

**Helpful links:**

- [React Tutorial: Tic-Tac-Toe](https://react.dev/learn/tutorial-tic-tac-toe)

- [React Hooks Reference](https://react.dev/reference/react/hooks)

- [NodeJs YouTube Playlist](https://www.youtube.com/watch?v=zb3Qk8SG5Ms&list=PL4cUxeGkcC9jsz4LDYc6kv3ymONOKxwBU)

- [MySQL NPM Package](npmjs.com/package/mysql)

## 18-08-2024

Meeting Duration - 50 minutes
Attendees - Aden Diamond, Arja Das, Tharathep Chaiwanichkul

**Agenda:**
- Task Distribution
- Brainstorming Session

**Key Points Discussed:**

Distributed tasks among members to ensure all aspects of the project are covered and to maintain progress.

- User Stories:
  - Tharathep is assigned the task of developing the user stories aligning with the project objectives.
- Personas:
  - Aden and Fahim are tasked with creating and detailing the personas to represent different user types effectively.
- GitWiki:
  - Arja is assigned the responsibility of updating and maintaining the Git Wiki to ensure that all project documentation is organized and accessible. He should make sure the Git Wiki is comprehensive and user-friendly.
- Figma:
  - Razeen, Fahim and Tharathep wants to learn figma and should watch youtube tutorials.

**Brainstorming Session:**

- We conducted a brainstorming session to generate ideas and clarify approaches for the tasks assigned.
- Arja proposed ideas for user stories and personas, asking further opinion from teammates to accurately reflect the needs of the project. 

**Next Steps:**

- Each team member will work on their assigned tasks and prepare for the next meeting.
- Progress will be reviewed in the next meeting, and updates will be made to the Git Wiki as necessary.

**Notes:**

We emphasised the importance of timely completion of tasks to maintain the project timeline.

## 21-08-2024

Meeting Duration - 2 hours 10 minutes

Attendees - Aden Diamond, Arja Das, Tharathep Chaiwanichkul, Fahim Faysal, Razeen Asief.

**Agenda:**
- Review of User Stories and Personas
- Brainstorming for UI and Motivational Models
- Task Assignments and Deadlines

**Key Points Discussed:**

- Review of User Stories and Personas:
  - We reviewed the user stories written by Tharathep and personas by Fahim to ensure they align with the project goals and requirements.
  - Some adjustments were discussed to better capture user needs and motivations.

- Brainstorming for UI and Motivational Models:
  - Brainstormed ideas for the motivational model.
  - Arja, Razeen and Fahim proposed several ideas for improving the user interface, with a focus on creating a clean and user-friendly experience.
  - Aden and Arja discussed about the architecture design.

**Task Assignments:**

- UI Design:
  - Razeen and Fahim are assigned to further sketch and develop UI ideas based on the brainstorming session.
  - Motivational Model: Arja is tasked with drafting the motivational model. Razeen will create the model using online tool (draw.io).
  - Use Cases: Tharathep will be responsible for creating detailed use cases that cover the core functionalities of the project.
  - Architecture Design: Aden will begin working on the architecture design, laying the foundation for the technical structure of the project.
  - User stories: Arja will work on revamping the user stories. The format needs to be changed.

**Final Deliverables and Timeline:**

- We agreed that all assigned tasks should be completed by Saturday to stay on track with the project timeline.
- All deliverables should be uploaded to the Git Wiki for review before the next meeting.

**Next Steps:**
- Arja will consolidate feedback and update the Git Wiki with the latest progress.
- We will review the updated designs, models, and use cases in the next meeting.

**Notes:**

We decided to maintain consistency in meeting logs for project documentation purposes.


## 29-08-2024

Meeting Duration - 1 hour

Attendees - Aden Diamond, Arja Das, Tharathep Chaiwanichkul, Fahim Faysal, Razeen Asief

**Agenda:**
- Review of UI Design, Architecture Design and Motivational Model
- Discussion on Process Diagrams
- Database Model Requirements
- Changes in packages to be used
- Final Deliverables and Timeline

**Key Points Discussed:**

- UI Design:
  - Tharathep shared the progress on the UI design, created in Figma. The design is clean, simple, and user-friendly, particularly suited for elderly users. Feedback was provided to adjust the spacing, increase font sizes, and ensure consistency across elements like transaction history and scheduled payments. We discussed the colour scheme, agreeing on a light blue theme for consistency and ease on the eyes.
  - Tharathep will make the necessary adjustments and finalize the design for review.

- Architecture Design:
  - Aden has shown his draft to us and explained all the intricacies of the tools and packages. He will finalise the model and upload to git wiki as soon as possible after the meeting.

- Motivational Model:
  - Razeen has made a great progress on the draft prepared by Arja. He aims to finish it as soon as possible and upload to gitwiki after the meeting.

- System Sequence Diagrams:
  - We discussed the creation of process diagrams, focusing on processes like making transactions and logging in.
  - It was noted that creating diagrams for every process might be too time-consuming, so we'll prioritize key processes.

**Arja will consult with Eldon to confirm how many sequence diagrams are necessary.**

- Database Model:
  - The need for a database model was confirmed, with a focus on keeping it simple and functional.
  - Arja and Aden will work on the database model, ensuring it’s ready for review.

- Changes in packages:
  - Aden introduced a few updates. He provided some resources and asked us to learn about Redwood, GraphQL and Prisma. These packages are well suited to our project's needs.

**Final Deliverables and Timeline:**
- We discussed the submission timeline, with a target to complete all models and diagrams by the end of the week.
- Arja emphasized the importance of having all deliverables in the Git Wiki before the next meeting to ensure Eldon can review them.

**All team members to finalize their respective tasks and upload them to the Git Wiki.**

**Next Steps:**
- Arja will consolidate feedback and update the Git Wiki.
- Razeen will finish the motivational model. Fahim and Tharathep will finish the UI in figma.
- The team will present the updated designs and models to Eldon for final feedback.

**Notes:**
We decided to be present consistently in meetings to meet project rubric requirements.

**Helpful Links:**
- [Redwood](https://www.youtube.com/watch?v=o5Mwa_TJ3HM)
- [GraphQL](https://www.youtube.com/watch?v=eIQh02xuVw4)
- [Prisma](https://www.youtube.com/watch?v=rLRIB6AF2Dg)


# Stand-Ups

## 10-08-2024

| Name | What have you done since the last meeting| What do you plan to do by the next stand-up | Is there anything blocking you? |
|------------|------------|---------------|---------------|
| Aden | Investigated best suited frameworks and technology solutions for the project. | Work with group to look into frameworks we will probably use | Other demands from university and personal life |
| Arja | Find youtube tutorials about the possible tech stack we'll use | Organise a scrum meeting. Push an initial commit to GitHub | other subject's assignments |
| Fahim | Learn HTML by watching youtube crash course | Work with teammates to decide on what frameworks we are going to use and learn CSS | Assignments from different subjects |
| Razeen | Started Learning JavaScript and tried to understand the pros and Cons of different frameworks   | Try to finish learning JS and start working on creating artefacts | need to catch up with a subject that I lately enrolled  |
| Tharathep | Learn basic HTML and CSS on Grok and Youtube | Learn about Node.js and javascript | Assignments from different subjects and personal commitments |

## 17-08-2024

| Name | What have you completed since the last stand-up| What do you plan to do until the next stand-up | Is there anything blocking you? |
|------------|------------|---------------|---------------|
| Aden | Watched tutorials on React and NodeJS  | Personas on Xtensio | Other demands from university and personal life |
| Arja | Organised a scrum meeting to discuss about the project. Browsed through some other frameworks to see and compare which one suits best to our project. Pushed an initial commit to GitHub with the infrastructure, where everybody can start working on | Get started with the project management tool and all the other tools for documentation. Start allocating tasks to the team and make a start on the design planning | workload from the university, and some other personal incidents |
| Fahim | Learn CSS by watching youtube crash course | Personas in Xtensio and learn React | Assignments from different subjects |
| Razeen | Finished JS and Started learning node.js  | Finish Tutorials on node.js | other assignments |
| Tharathep | Learn javascript, general web development process, and a little on node.js from tutorials online | Learn more on Node.js | Assignments from different subjects and personal commitments |

## 23-08-2024

| Name | What have you completed since the last stand-up| What do you plan to do until the next stand-up | Is there anything blocking you? |
|------------|------------|---------------|---------------|
| Aden | Completed personas of example client and client customers | Complete architectural diagram | Other demands from university and personal life |
| Arja | Organised Team meetings for brainstorming and reviewing, assigned tasks to everyone, updated gitwiki, started working on the motivational model, | finish the motivational model and update gitwiki; and according to our sprint, we should be finishing all the artefacts by week 6. Organise team meeting to review the work everyonne has done so far. | workload from other subjects, and mainly three assignments being released for my other subjects. |
| Fahim | Finished personas and learning React using YouTube crash course | Complete UI sketches and diagram | Assignments and MST from different subjects |
| Razeen | Learned Figma for UI Design  | Design the UI on Figma | Multiple assignments due in the next week |
| Tharathep | Learn about Node.js and some application on Express.js and MongoDb. Completed user stories and Use Case diagram | Learn Figma and UI designing | Assignments from different subjects and personal commitments |

## 30-08-2024

| Name | What have you completed since the last stand-up| What do you plan to do until the next stand-up | Is there anything blocking you? |
|------------|------------|---------------|---------------|
| Aden | Finished system architecture diagram | Complete domain diagram and database model | Other demands from university and personal life
| Arja | Reconstructed the user stories with more information in it. Organised team meetings and a sprint retrospective session to discuss about our progress. | Finish reviewing all the models and finalise the gitwiki before the project review deadline. Get started on implementing our models into code | My laptop malfunctioned which took a huge chunk of time from me. Other consecutive assignments and quizzes. |
| Fahim | Finished designing the UI in Figma for the online banking simulator | Start writing the HTML and CSS code for the front end of the website | Assignments and MST from different subjects |
| Razeen | Finished designing the UI and Created some of the required artefacts  |Learn HTML and CSS | Multiple assignments due on this week and was not well for the past few days |
| Tharathep | Designed and made the prototype UI on Figma and finished system sequence diagram | Update the prototype on Figma based on the meeting with the client | Assignments from different subjects and personal commitments |
