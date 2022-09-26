# **Requirements Analysis, Specification, and Completion for Sprint 3** #

## Requirements Analysis and Specification ##

Requirements need to be documented; traceable; actionable and testable. Due to the experience of our team members from the project in the previous semester and the tools (Trello and GitHub's continuous integration facilities) used, all four of these prerequisites were able to be met. As per the last sprint, we noted having a dedicated member for testing was sufficient as we achieved remarkably high coverage. But this came at the detriment of not having enough members to work in the backend which resulted in a lack of time to incorporate all the features. Due to this, it was decided that any time a person was not actively working on a task, then they should be helping Yosh in the backend.

As per instruction, as there are 4 members apart of this team, five requirements were given by the customer for this sprint:
1. The person who asked the question (or admin) can change the mark of the response to indicate that it is correct
2. Users can post an image when they ask a question
3. Admins can remove responses/questions
4. Admins can ban a user
5. Users can report questions/responses for the system admins to delete


The list of the categories and the corresponding members (in numerical order of student number) is as follows:
* Admin and Database: Duran Reddy (2353785)
* Back-end: Yoshailen Michael (2338894)
* Front-end: Nelson Okafor (2323965)
* Testing: Dylan Tjabring (2302997)

To differentiate from the previous project, the requirements were broken down into a set of user stories with most of them applicable to all the teams, and the tasks being team specific. For said user stories, the task breakdowns for each team will be placed underneath. Luckily, with this sprint, we found that there would be no user-stories that are team dependent.

### Requirement 1: The person who asked the question (or admin) can change the mark of the response to indicate that it is correct ###

1. User stories:

> 1.1 As a questioner/admin, I should be able to mark a response as the correct answer, so that all future 'viewers' know that that was the correct answer

2. Tasks:

> Backend Team:
> > 2.1 Get ID of the response that is to be marked (US: 1.1)

> > 2.2 Call database method (US: 1.1)

> > 2.3 Refresh page/ locally update response (US: 1.1)

> Database Team:
> > 2.1 Add a function to change the boolean of isCorrect (US: 1.1)

> Frontend Team:
> > 2.1 build a component for that allows the admin/ questions to mark answer as correct (US: 1.1)

3. User Acceptance Tasks

> 3.1 Given that I am the questioner/admin, when I mark a response as correct, then there will be an indicator showing that that was the correct response (US: 1.1)


### Requirement 2: Users can post an image when they ask a question ###

1. User stories:

> 1.1 As a registered user, I can post an image when posting a question such that the people who view the question can have a better understanding of it

2. Tasks:

> Backend Team:
> > 

> Database Team:
> > 2.1 Add an extra option in the add question function that allows the user to upload an image (US: 1.1)

> > 2.2 Add another field in the get question info function to get the images related to that question (US: 1.1)

> Frontend Team:
> >

3. User Acceptance Tasks

> 3.1 Given that I am a registered user, when I post a question then I will be presented with the option of uploading an image to be presented with the question (US: 1.1)


### Requirement 3: Admins can remove responses/questions ###

1. User stories:

> 1.1 As an admin, I should be able to remove responses such that the responses that go against our terms of use are not displayed

> 1.2 As an admin, I should be able to remove questions such that the questions that go against our terms of use are not displayed

> (Non-functional -> As a user, when my response/question is deleted then I will get a strike)

2. Tasks:

> Backend Team:
> >

> Database Team:
> > 2.1 Edit the existing responses as well as createResponse_or_Comment to have a field *_reported which will be used to determine whether the response/comment has been 'deleted' by an admin (US: 1.1)

> > 2.2 Create a function that will allow only admin users to change the value of the above field (US: 1.1)

> > 2.3 Edit the existing questions as well as askQuestions method to have a field question_reported which will be used to determine whether the question has been 'deleted' by an admin (US: 1.2)

> > 2.4 Create a function that will allow only admin users to change the value of the above field (US: 1.2)

> > 2.5 Add a field to all users that will represent how many strikes they have gotten (NF)

> > 2.6 Update above functions such that it will add a strike to the user (NF)

> Frontend Team:
> >

3. User Acceptance Tasks

> 3.1 Given that I am an admin, when I remove a response, then the response will be deleted from the question's related responses (US: 1.1)

> 3.2 Given that I am an admin, when I remove a question, then the question and all its related responses will be deleted as well (US: 1.2)


### Requirement 4: Admins can ban a user ###

1. User stories:

> 1.1 As an admin, I should be able to ban a user in the case of them going against the terms of service

> 1.2 As an admin, I should be able to see the user's previous offences such that I can guage whether they should be banned or not

> (Non-functional. As a user when I get three strikes, then my account will be under review for banning)

2. Tasks:

> Backend Team:
> >

> Database Team:
> > 2.1 Implement a 'ban' method that will allow admins to ban users (US: 1.1)

> > 2.2 Edit get all questions  and ask questions function such that banned users do not have those functionalities (US: 1.1)

> > 2.3 Edit the users account such that they have an array of their strikes (US: 1.2)

> > 2.4 Edit the 'deleting' method such that the admins give a note to why they 'deleted' that post (US: 1.2)

> > 2.5 After a user's third strike, change their user_role to -2 to indicate that they are under review to be banned (NF)

> > 2.6 Add another table that will store all the user's that are currently in a stage of checking whether they will be banned (US: All)

> Frontend Team:
> >

3. User Acceptance Tasks

> 3.1 Given that I am an admin, when I ban a user then all of their relevant questions and responses will no longer appear on the website (US: 1.1)

> 3.2 Given that I am an admin, when banning a user, then I should be able to see what their offenses were in order to decide whether the user should be banned or not (US: 1.2)


### Requirement 5: Users can report questions/responses for the system admins to delete ###

Similar to requirement 2, there is a user story that is specific to the database team, thus their tasks will respect this as well.

1. User Stories
> 1.1 As a user, when viewing a question/reponses I should be able to report it, such that the admins can check whether it should be deleted or not

> 1.2 As an admin, I will have a screen with all the recent reports and ban requests, such that I have easier access to check whether a response/question should be deleted or a user should be banned

2. Tasks:

> Backend Team:
> >

> Database Team:
> > 2.1 Add a table where all reports will go to (US: 1.1)

> > 2.2 Add a function that will allow a user to create a report (US: 1.1)

> > 2.3 Add a function that will show all reports (US: 1.2)

> > 2.4 Add a function that will allow an admin to delete a report once it has been dealt with (US: 1.2)

> Frontend Team:
> >

3. User Acceptance Tasks
> 3.1 Given that I am a user, when I report a question/response then the button for the question/response will be displayed as reported for that particular session (US: 1.1)

> 3.2 Given that I am an admin when I access the reports/banned screen then all the reports and ban requests will be displayed (US: 1.2)


***
## Completion ##

The following is the list of all the tasks that the members of each group accomplished, including the tasks that are not related to user stories:

### Database and Admin (Duran) ###

* Duran


### Back-End (Yoshailen) ###

* Yoshailen


### Testing (Dylan) ###

*Dylan


### Front-End (Nelson) ###

* Nelson