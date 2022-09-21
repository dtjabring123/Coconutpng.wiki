# **Requirements Analysis, Specification, and Completion for Sprint 2** #

## Requirements Analysis and Specification ##

Requirements need to be documented; traceable; actionable and testable. Due to the experience of our team members from the project in the previous semester as well as the tools (Trello and GitHub's continuous integration facilities) used, all four of these prerequisites were able to be met. It should be noted, that for this sprint, as the teams were split up and the back-end and testing teams were tasked with the tedious job of setting up the repository, the number of tests made was sub-optimal. As per the last sprint, we decided that we would have a dedicated member for just testing all the test cases. This person would be in contact with the other database members and the back-end team frequently to understand what unit and regression tests should be created.

As per instruction, as there are 4 members apart of this team, five requirements were given by the customer for this sprint:
1. Register takes you to the homepage
2. Home page must have the questions
3. People can post and answer questions
4. Questioner can verify the answer, the correct answer must have a tick
5. People can vote on the answers (not necessarily the best ones) and that is shown up after the correct answer


In the sprint planning, we decided to split the project into several categories, with each member of the team choosing which category they would like to be a part of. The list of the categories and the corresponding members (in numerical order of student number) is as follows:
* Admin and Database: Duran Reddy (2353785)
* Back-end: Yoshailen Michael (2338894)
* Front-end: Nelson Okafor (2323965)
* Testing: Dylan Tjabring (2302997)

To differentiate from the previous project, the requirements were broken down into a set of user stories with most of them applicable to all the teams, and the tasks being team specific. For said user stories, the task breakdowns for each team will be placed underneath. The user stories that are team specific will be discussed further below:

### Requirement 1: Register takes you to the homepage ###

This requirement is specific to the backend team, so all the tasks will be directed to this team.

1. User stories:

> 1.1 As a user, upon registration, I should be taken to the homepage so that I do not have to log in manually registration and utilize the functionality of the app immediately

2. Tasks:

> Backend Team:
> > 2.1  Make function to transition page (US 1.1)

> > 2.2 Call function when registration is success (US 1.1)

> > 2.3 Make sure page transitions after the toast message is displayed long enough for the user to read (US 1.1)

3. User Acceptance Tasks

> 3.1 Given that I am a user, when I register successfully, then I will be taken to the homepage (US: 1.1)


### Requirement 2: The home page must have the questions ###

This requirement has a user story (and acceptance task) that is only applicable to the front and backend teams, thus their tasks for these teams will be included for these will be included.

1. User stories:

> 1.1 As a user, when I log in, the questions should be displayed on the homepage with all the functionality* of the app enabled, so that the user can make use of the app

> 1.2 As a user, when I click on a question, I should be able to view the details of the question, so that I can interact with the responses around it

> 1.3 As a user, when I click on a question, I should be able to view the details of the question, so that I can interact with the responses around it (Front and Back end specific)

2. Tasks:

> Backend Team:
> > 2.1 On page load, call the database method to fetch questions (All user stories)

> > 2.2 Dynamically create question components that display fetched questions (All user stories)

> Database Team:
> > 2.1 Add a function that gets all the questions, but only their: Title, #Likes, Author, QuestionID (US: 1.2)

> > 2.2 Add a function that will get the data of a question based on its id (US 1.2)

> > 2.3 Add a getResponses and getComments function that will be called in getQuestion (US 1.2)

> > 2.4 Add a getComments function that will get all the comments associated with a response (US: 1.2)

> > 2.5 Find a way to get a question, its responses, and comments all together (US: 1.2)

> Frontend Team:
> > 2.1 Build the homepage such that it displays questions asked by the users (all user stories)

3. User Acceptance Tasks

> 3.1 Given that I am a user when I navigate to the homepage then all* the questions should be displayed (US: 1.1)

> 3.2 Given that I am a user that is not registered/logged in when I navigate to the homepage, then I should be able to view all the questions and the responses (US 1.2)

> 3.3 Given that I am a user, when I click on a question then I will be redirected to a page that contains all information related to that question (US: 1.3)

### Requirement 3: People can post and answer questions ###

1. User stories:

> 1.1 As a user, I should be able to post a question so that my question can be answered

> 1.2 As a user, I should be able to answer a question so provide help to other users

> 1.3 As a user, I should be able to comment on a response/answer so that I can provide feedback about the answer

2. Tasks:

> Backend Team:
> > 2.1 Validate post details - none empty fields (All user stories)

> > 2.2 Use database method to create question (US: 1.1)

> > 2.3 Transition page back to main screen (All user stories)

> > 2.4 Capture message from user input field (All user stories)

> > 2.5 Call database method to add response (US: 1.2)

> > 2.6 Refresh/ add response so user can see the change (US: 1.3)

> Database Team:
> > 2.1 Add a function to post a question (US 1.1)

> > 2.2 Add a function to add a response (US 1.2)

> > 2.3 Add a function to add a comment (US 1.3)

> Frontend Team:
> > 2.1 Build page that allows user to ask question (all user stories)

3. User Acceptance Tasks

> 3.1 Given that I am a logged-in user, when I post a question then it should be displayed on the homepage such that all users can answer it (US: 1.1)

> 3.2 Given that I am a logged-in user when answering a question then it should be displayed with the question such that the questioner can view the answer (US: 1.2)

> 3.3 Given that I am a logged-in user, when I comment on a response then it should be displayed with the response such that the responder can view the feedback (US: 1.3)


### Requirement 4: The questioner can verify the answer, the correct answer must have a tick ###

1. User stories:

> 1.1 As a questioner/admin, I should be able to mark a response as the correct answer, so that all future 'viewers' know that that was the correct answer

2. Tasks:

> Backend Team:
> > 2.1 Get the ID of the response that is to be marked (US: 1.1)

> > 2.2 Call database method (US: 1.1)

> > 2.3 Refresh page/ locally update response (US: 1.1)

> Database Team:
> > 2.1 Add a function to change the boolean of isCorrect (US: 1.1)

> Frontend Team:
> > 2.1 build a component for that allows the admin/ questions to mark answer as correct (US 1.1)

3. User Acceptance Tasks

> 3.1 Given that I am the questioner/admin, when I mark a response as correct, then there will be an indicator showing that that was the correct response (US: 1.1)

### Requirement 5: People can vote on the answers (not necessarily the best ones) and that is shown up after the correct answer ###

Similar to requirement 2, there is a user story that is specific to the database team, thus their tasks will respect this as well.

1. User Stories
> 1.1 As a logged-in user, I should be able to vote for a response (positive/negative) so that it could provide feedback to the responder and future viewers

> 1.2 As a user, I should be able to sort the responses by time and votes (asc and desc) so that I can get the responses in the format that I would like

> 1.3 As a user, if there is an answer marked right, it should always be the first response displayed so that I do not have to search to find the right answer (database-specific)

2. Tasks:

> Backend Team:
> > 2.1 Determine if the user has already voted for a response (US: 1.1)

> > 2.2 Display appropriate sign (US: 1.1)

> > 2.3 Check status of vote user wants to vote for/remove vote for (US: 1.1)

> > 2.4 Call the appropriate database method (Both user stories)

> > 2.5 Refresh page/ update upvote count for specific response (US: 1.2)

> > 2.6 Call appropriate database function whenever sort is used (US: 1.2)

> > 2.7 Display given list of responses (US: 1.2)

> Database Team:
> > 2.1 Add a liked function for responses (US: 1.1)

> > 2.2 Add a function that sorts the order of the responses (US: 1.2)

> > 2.3 For the above function, always search for the correct answer before returning the responses (US: 1.3)

> Frontend Team:
> > 2.1 build a voting system (US: 1.1)

3. User Acceptance Tasks
> 3.1 Given that I am a logged-in user when I vote for a response then the vote number change should be recorded (US: 1.1)

> 3.2 Given that I am a user when I sort the responses then the new ordering of the responses should be displayed (US: 1.2)

> 3.3 Given that I am a user, when I view a question and there is a response that is marked correct then it should be displayed as the first response, no matter the ordering (US: 1.3)

***
## Completion ##

The following is the list of all the tasks that the members of each group accomplished, including the tasks that are not related to user stories:

### Database and Admin (Duran) ###

* Duran
1) Created database functions to incorporate the voting system, the marking system, the ordering system as well as the creation system
2) Created the 'Requirements Analysis, Specification and Completion for Sprint 2' document
3) Created the proof of scrum document
4) Updated the System Architecture such that it included all the diagrams that were specified by Tamlin (emailed him for clarification)


### Back-End (Yoshailen) ###

* Yoshailen
1) made the registration page transfer to the homepage if registration is successful
2) made the homepage dynamically load questions 
3) made createQuestion.js that validates if a user's question is in the correct format
4) made createQuestion.jsx page where the user can ask a question
5) made question_block.js component that contains the basic details of a question for display in the homepage
6) made question_block.js page load questionInfo.js page and pass that particular question_block's question_id to questionInfo.js
7) made questionInfo.js page that receives a question_id from the homepage and loads that question's details
8) made questionInfo.js page dynamically load responses for a specific question
9) made response_block.js component that contains the details about a response for a particular question, this is displayed in questionInfo.js
10) implemented the user being able to give a response for a particular question
11) implemented the user being able to like a response or question

### Testing (Dylan) ###

*Dylan
1) wrote tests for database_functions.js
2) wrote tests for createQuestion.js
3) wrote tests for login.js
4) wrote tests for registration.js

### Front-End (Nelson) ###

* Nelson
1) Make the homepage dynamically display questions
2) Designed the Ask Question Page that allows the user to ask question
3) Designed Question Details Page that has the full details of an asked question