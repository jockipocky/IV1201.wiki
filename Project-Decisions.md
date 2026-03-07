# Code conventions
- Naming convention: camel-case and as descriptive a name as possible.
- Formatting/layout: tab-indentation and not space indentation. Line breaks when a row becomes difficult to read.
- Documentation: all changes are properly documented in each git merge message, and the code itself includes clear commentary within each file to explain every new function or block of code. Top of each file should declare the purpose of that file and preferably its use-cases.

# RDBMS

The project will use Heroku PostgreSQL as its relational database, and will communicate with that database exclusively through the repository layer of the back-end web-app.

## Migration

The old database contains users who do not currently have a username or password associated with them. Instead, they only have an email address and personal number. To remedy this, since the project description requires logins to use specifically a username and password as parameters, legacy users can upgrade their accounts using a recovery code associated with their person. This project will pretend and assume that this recovery code has been sent to their email-addresses in tandem with the system upgrade being implemented. The recovery code will serve as a one-time password on the account upgrade page, and will lead to all old users assigning themselves a new username and password.

## Application representation

We have decided to represent an "application" as the collective information about each applicant's person, availability and competence profile, together with an additional table person_application_status which notes down whether the applicant has been handled, rejected or accepted. 

This is not entirely final and we are still discussing wether or not to create a new separate "application" table for the sake of normalisation and readability.

## Password hashing
We have decided to hash the passwords using the bcrypt JS library, and chose to adapt the previous system to this new one by running a one-time script which iterated over all previously registered passwords, encrypting each one to the new standard and updating the person table with this new info.

# Front-end decisions

## Profile as opposed to application
We have chosen to represent each person's application as an individual profile that they can continously update and or change. This way, applicants can revisit their application and change availabilities or competencies as time goes on, while recruiters accept/decline applicants based on the latest information. In this way, applicants don't "submit an application" per say, they just register a profile and then exist in the database for recruiters to look at.

# Back-end decisions

## CORS

The team have decided to limit CORS to specifically the PUT, POST and GET functions since no other function will be necessary for the project. If in the future, a future team would like to expand upon the app and implement other methods they are welcome to change this in the server.js file in the backend project folder.

# IDE

Agreed IDE for this project will be visual studio code. Having all developers using the same IDE eliminates risk of potential conflicts when merging developed software.

# Framework

The front-end will be built using the Vue.js framework due to its ease of use and modularity, while the back-end will use Express.js since it simplifies the process of building server-side applications and APIs by providing a robust set of features for handling HTTP requests, routing and more.

# Build tools

The project will use Node.js as its primary build tool.


# GitHub version control

The project will use GitHub for its version control, and each new feature that a team member implements will be encapsulated in a single branch. The work flow will be as such that a team member picks a task from the GitHub projects page, creates a branch for it, implements the change, and merges and deletes their branch when finished. This should preferably lead to branch-merging occurring more often which might help us avoiding large merge conflicts when adding a lot of work at once.

Each github commit message should be short and informative, with a prefix added to it for added clarity. These prefixes include:

- [RFR] Code refectoring
- [WIP] Work in progress
- [FIX] Bug fix
- [FTR] New feature

# Task organisation (GitHub Projects)

The project uses a GitHub project page to organize its tasks and their statuses. This way, the team has a visual dashboard available to them which shows the progress being made in real time, and makes it clear whenever the team is falling behind on a delivery. Each week we establish which items from the task list need to be completed before the next group report, sort of like a sprint planning session in the SCRUM framework.

If a team member has picked up an item and subsequently struggles to deliver it in time, it is their responsibility to report the issues to the group such that we can work together to fix the blocker. We're all here to learn and there is no shame in struggling to implement a new library or framework.

# Social organization

The team works in a flat social hierarchy where decisions are taken democratically among all team members. We have committed to meeting at least once per week, with the goal of keeping each member's progress and work in the project as transparent to the group as possible. Each team meeting has to book the next one to make sure it actually happens. Additionally, we will be trying to break down the project into appropriately sized tasks and distribute those tasks between the members in as equal a fashion as possible. All members are free to ask for help with their tasks if necessary, and some tasks will inevitably be connected to others and require closer collaboration.

# Logging
Logging occurs for both the front-end and back-end on their respective hosting services. For the back-end web app we can browse logging events on the project dashboard, including request payloads and specific endpoints accessed, this is our primary logging source.

# Browser testing

We have implemented browser testing using Cypress in the front-end, which tests all of our pages and their basic functionalities for the browsers Firefox, Chrome and Edge. These tests can be run using npx cypress run --browser=x . For Safari-testing, we have produced a manual checklist which a macuser on the team has to check by hand for now.

# Back-end Testing

We have decided on using JEST for testing in the backend. We are going to focus most focus on unit testing to make sure that all components work as inteded and if time allows intergration and E2E testing will also be added.

# Front-end Testing

We decided on using Vitest, which is simple and developer-friendly. Main focus will be on unit testing and making sure that all components and functions work. The rendering of views and making sure that componentes renders correctly will not be the main focus since we are testing these things when we do the browser testing.  