# **Requirements Analysis, Specification, and Completion for Sprint 4** #

## Requirements Analysis and Specification ##

Requirements need to be documented; traceable; actionable and testable. Due to the experience of our team members from the project in the previous semester and the tools (Trello and GitHub's continuous integration facilities) used, all four of these prerequisites were able to be met. As per the last sprint, we noted having a dedicated member for testing was sufficient as we achieved remarkably high coverage. Within the prior sprint, due to time constraints from other modules, it was difficult to assign another member to help Yoshailen with the backend integration. However, the concerns from the second sprint went unwarranted as he managed to successfully integrate all requested requirements on time.

As per instruction, as there are four members apart of this team, dour requirements were given by the customer for this sprint:
1. Implement a search for question procedure
2. Add a reset password on the home screen of the user
3. Be able to embed code onto questions; responses and comments
4. Fix the UI design for the reporting and banning page


The list of the categories and the corresponding members (in numerical order of student number) is as follows:
* Admin and Database: Duran Reddy (2353785)
* Back-end: Yoshailen Michael (2358894)
* Front-end: Nelson Okafor (2323965)
* Testing: Dylan Tjabring (2302997)

To differentiate from the previous project, the requirements were broken down into a set of user stories with most of them applicable to all the teams, and the tasks being team specific. For said user stories, the task breakdowns for each team will be placed underneath. Luckily, with this sprint, we found that there would be no user-stories that are team dependent.

### Requirement 1: Implement a search for question procedure ###

1. User stories:

> 1.1 As a user, I should be able to search for some questions so that I will be able to find questions a lot more easily

2. Tasks:

> Backend Team:
> > 2.1 Run infinite loop, when text field is not empty : query database for list of questions that contain the text (US: 1.1)

> > 2.2 Or when user clicks "Search" button, call database method to load questions matching given search criteria (US: 1.1)

> > 2.3 Capture the user input to be used to search questions (US: 1.1)

> > 2.4 Make a method to search a list of questions (US: 1.1)

> Database Team:
> > 2.1 Generate Query (US: 1.1)

> > 2.2 2.2 Make method (US: 1.1)

> Frontend Team:
> >
3. User Acceptance Tasks

> 3.1 Given that I am a user, when I search for a question using a certain phrase, then only questions that include that phrase in its title should be displayed (US: 1.1)


### Requirement 2: Add a reset password on the home screen of the user ###

1. User stories:

> 1.1 As a user, I should be able to ask for a password reset on the homepage in the scenario that I forgot my password

2. Tasks:

> Backend Team:
> > 2.1. When user clicks button to reset password, call function to send an email to their email address (US: 1.1)

> > 2.2 If user gives the code sent in the email, then allow them to change password  (US: 1.1)

> > 2.3 Call database function to change their password  (US: 1.1)

> > 2.4 If the given otp is correct, allow them to change their password  (US: 1.1)

> Database Team:
> >

> Frontend Team:
> >

3. User Acceptance Tasks

> 3.1 Given that I am a user, when ask for a password reset on the homepage then I will be sent an email that will allow me to change my password (US: 1.1)


### Requirement 3: Be able to embed code onto questions; responses and comments ###

1. User stories:

> 1.1 As a user, upon creating a question I can have code embedded into the question such that it can be answered and understood more easily

> 1.2 As a user, upon creating a response or comment I can have code embedded into it such that it makes reading the answer much easier

2. Tasks:

> Backend Team:
> > 2.1 User clicks button if they want to add code (Both U.S.)

> > 2.2 Generate a code block that captures the user input (Both U.S.)

> > 2.3 Send the captured code as part of description when submitting to database (Both U.S.)

> > 2.4 Try to allow user to add code snippet inside the same input field (Both U.S.)

> Database Team:
> >

> Frontend Team:
> >

3. User Acceptance Tasks

> 3.1 Given that I am a user, when I create a question and add code to it, then the code will be embedded into the question when the question is displayed (US: 1.1)

> 3.2 Given that I am a user, when I create a response or comment and add code to it, then the code will be embedded into the response or comment when displayed (US: 1.2)


### Requirement 4: Fix the UI design for the reporting and banning page ###

This particular requirement can only be completed by the frontend team. Due to this, the only tasks that will be present are those for the frontend team. In addition to this, as this is a non-functional requirement, it will not be accompanied by a user acceptance task)
1. User stories:

> (Non-functional. 1.1 As an admin, viewing the report and ban requests should look pleasing to the eye so that it makes the process easier to follow)

2. Tasks:

> Frontend Team:
> >



***
## Completion ##

The following is the list of all the tasks that the members of each group accomplished, including the tasks that are not related to user stories:

### Database and Admin (Duran) ###

* Duran

### Back-End (Yoshailen) ###

* Yoshailen

### Testing (Dylan) ###

* Dylan

### Front-End (Nelson) ###

* Nelson