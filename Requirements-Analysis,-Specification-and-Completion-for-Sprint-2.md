# **Requirements Analysis, Specification, and Completion for Sprint 2** #

## Requirements Analysis and Specification ##

Requirements need to be documented; traceable; actionable and testable. Due to the past experience of our team members from the project in the previous semester as well as the tools (Trello and GitHub's continuous integration facilities) used, all four of these prerequisites were able to be met. It should be noted, that for this sprint, as the teams were split up and the back-end and testing teams were tasked with the tedious job of setting up the repository, the number of tests that were made was sub-optimal. As per the last sprint, we decided that we would have a dedicated member for just testing all the test cases. This person would be in contact with the other members of the database and the back-end team frequently in order to understand what unit and regression tests should be created.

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
> >

3. User Acceptance Tasks

> 3.1 Given that I am a user, when I register successfully, then I will be taken to the homepage (US: 1.1)


### Requirement 2: The home page must have the questions ###

This requirement has a user story (and acceptance task) that is only applicable to the front and backend teams, thus their tasks for these teams will be included for these will be included.

1. User stories:

> 1.1 As a user, when I log in, the questions should be displayed on the homepage with all the functionality* of the app enabled, so that the user can make use of the app

> 1.2 As a user, when I click on a question, I should be able to view the details of the question, so that I can interact with the responses around it

> 1.3 As a user, when I click on a question, I should be able to do view the questions details, so that I can interact with the responses around it (Front and Back end specific)

2. Tasks:

> Backend Team:
> >

> Database Team:
> >

> Frontend Team:
> > 

3. User Acceptance Tasks

> 3.1 Given that I am a user when I navigate to the homepage then all* the questions should be displayed (US: 1.1)

> 3.2 Given that I am a user that is not registered/logged-in, when I navigate to the homepage, then I should be able to view all the questions and the responses (US 1.2)

> 3.3 Given that I am a user, when I click on a question then I will be redirected to a page that contains all information related to that question (US: 1.3)

### Requirement 3: People can post and answer questions ###

1. User stories:

> 1.1 As a user, I should be able to post a question so that my question can be answered

> 1.2 As a user, I should be able to answer a question so provide help to other users

> 1.3 As a user, I should be able to comment on a response/answer so that I can provide feedback about the answer

2. Tasks:

> Backend Team:
> >

> Database Team:
> > 

> Frontend Team:
> >

3. User Acceptance Tasks

> 3.1 Given that I am a logged-in user, when I post a question then it should be displayed on the homepage such that all users can answer it (US: 1.1)

> 3.2 Given that I am a logged-in user when answering a question then it should be displayed with the question such that the questioner can view the answer (US: 1.2)

> 3.3 Given that I am a logged-in user, when I comment on a response then it should be displayed with the response such that the responder can view the feedback (US: 1.3)


### Requirement 4: The questioner can verify the answer, the correct answer must have a tick ###

1. User stories:

> 1.1 As a questioner/admin, I should be able to mark a response as the correct answer, so that all future 'viewers' know that that was the correct answer

2. Tasks:

> Backend Team:
> > 

> Database Team:
> >

> Frontend Team:
> >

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
> > 

> Database Team:
> >

> Frontend Team:
> >

3. User Acceptance Tasks
> 3.1 Given that I am a logged-in user when I vote for a response then the vote number change should be recorded (US: 1.1)

> 3.2 Given that I am a user when I sort the responses then the new ordering of the responses should be displayed (US: 1.2)

> 3.3 Given that I am a user, when I view a question and there is a reponse that is marked correct then it should be displayed as the first response, no matter the ordering (US: 1.3)

***
## Completion ##

The following is the list of all the tasks that the members of each group accomplished, including the tasks that are not related to user stories:

### Database and Admin (Duran) ###

* Duran


### Back-End and Testing (Yoshailen and Testing) ###

* Dylan


* Yoshailen



### Front-End (Nelson) ###

* Nelson
