# **Requirements Analysis, Specification, and Completion for Sprint 1** #

## Requirements Analysis and Specification ##

Requirements need to be documented; traceable; actionable and testable. Due to the past experience of our team members from the project in the previous semester as well as the tools (Trello and GitHub'sinuous integration facilities) used, all four of these prerequisites were able to be met. It should be noted, that for this sprint, as the teams were split up and the back-end and testing teams were tasked with the tedious job of setting up the repository, the number of tests that were made was sub-optimal. In the future, we plan on integrating all members into the testing team in order to have an accurate Test-Driven Development Cycle.

As per instruction, as there are 4 members apart of this team, four requirements were given by the customer for this sprint:
1. The user should be able to log in and log out
2. A new user must be able to register and can choose a role, which if they have the rights to, can grant them unique priveledges
3. The user should be able to change their account details
4. There should be a homepage that the user is taken to once they log in

In the sprint planning, we decided to split the project into several categories, with each member of the team choosing which category they would like to be a part of. The list of the categories and the corresponding members (in numerical order of student number) is as follows:
* Admin and Database: Duran Reddy (2353785)
* Back-end and Testing: Dylan Tjabring (2302997); Yoshailen Michael (2338894)
* Front-end: Nelson Okafor (2323965)

To differentiate from the previous project, the requirements were broken down into a set of user stories with most of them applicable to all the teams, and the tasks being team specific. For said user stories, the task breakdowns for each team will be placed underneath. The user stories that are team specific will be discussed further below:

### Requirement 1: The user should be able to log in and log out ###

1. User stories:

> 1.1 As a user, I should be able to log into my account so that I have access to my user-specific data and functionalities

> 1.2 As a user, I should be able to log out of my account so that the device no longer has access to my user-specific data

2. Tasks:

> Backend/Testing Team:
> > 2.1 Validate user email address (US:1.1)

> > 2.2 Validate user password (should be 6 characters long) (US:1.1)

> > 2.3 If user input is valid use the database method to login (US:1.1)

> > 2.4 If user input is invalid toast an error message for the user (US:1.1)

> > 2.5 Log out users if they are logged in using the database method (US:1.2)

> Database Team:
> > 2.1 Create login function using email and password (US: 1.1)

> > 2.2 Create a logout function that changes the AuthState (US: 1.2)

> Frontend Team:
> > 2.1 Make the login page (US: 1.1)

> > 2.2 Add the logout button (USL 1.2)

3. User Acceptance Tasks

> 3.1 Given that I am a user, when I log in, then I will have access to all my user-specific data (US: 1.1)

> 3.2 Given that I am a user, when I log out, then the device will no longer have access to the user-specific data or functionality (US: 1.2)

### Requirement 2: A new user must be able to register and can choose a role, which if they have the rights to, can grant them unique priveledges ###

1. User stories:

> 1.1 As a user, I should be able to register an account on the application so that I could make full use of its functionality

> 1.2 As a user, I should be able to apply to be given a certain role so that I can have access to more features of the application

2. Tasks:

> Backend/Testing Team:
> > 2.1 Validate all user details before attempting to register (US: 1.1)

> > 2.2 If user input is valid call the database method to register the user (US: 1.1)

> > 2.3 If user input is invalid display a toast message about the error (US: 1.1)

> > 2.4 If the user successfully registers then display a toast message that they are successful (US: 1.1)

> > 2.5 Validate Email, FirstName,LastName,PhoneNum,IDNum,Dob (US: 1.1)

> > 2.6 Add field for admin code (US: 1.2)

> > 2.7 If admin code is correct, allow user to be an admin (US: 1.2)

> Database Team:
> > 2.1 Create a registration function with: f_name; l_name; id_num; id; role; dob; email; password; phone_number; likes; role; titles; questions; responses (US: 1.1)

> > 2.2 Allocate the role position with values of -1 (banned); 0 (user) and 1 (moderator) when creating an account (US: 1.2)

> Frontend Team:
> > 2.1 Make registration page (US: 1.1)

> > 2.2 Add Role tab on the main page (US: 1.2)

3. User Acceptance Tasks

> 3.1 Given that I am a user when I register then I will be able to make full use of the functionality of the application(US: 1.1)

> 3.2 3.2 Given that I am a user, when I register as a requested role, then I will be able to make use of the role-specific features assigned to that role (US: 1.2)

### Requirement 3: The user should be able to change their account details ###

1. User stories:

> 1.1 As a user, I should be able to change my account details so that if any of the details changed, the change would be reflected in my account

> 1.2 As a user, I should be able to request a password change so that if I forgot my password, then I will be able to still have access to my account

2. Tasks:

> Backend/Testing Team:
> > 2.1 Validate ID number (correct format/length) (US: 1.1)

> > 2.2 Call database method to change password (US: 1.2)

> Database Team:
> > 2.1 Create a function that will change account details (US 1.1)

> > 2.2 Create a function that will check if the id inputted is the correct one (US 1.2)

> > 2.3 Create a function that allows for a password change (US 1.2)

> Frontend Team:
> > 2.1 Make a page to change the account details (US 1.1)

> > 2.2 Make a reset details page (US: 1.2)

3. User Acceptance Tasks

> 3.1 Given that I am a user when I register then I will be able to make full use of the functionality of the application(US: 1.1)

> 3.2 3.2 Given that I am a user, when I register as a requested role, then I will be able to make use of the role-specific features assigned to that role (US: 1.2)

### Requirement 4: There should be a homepage that the user is taken to once they log in ###

This is one of the requirements that is specific to the front-end team, thus all the tasks will be directed to them alone.

1. User stories:

> 1.1 As a user, when I log in then I will be presented with my homepage so that I know that I have successfully logged in

> 1.2 As a user, I should be able to open the change details page from the homepage so that I could change my details in the event that I would want to

2. Tasks:

> Frontend Team:
> > 2.1 Make user specific homepage (US: 1.1)

> > 2.2 Add option to change page details on the homepage (US: 1.2)

3. User Acceptance Tasks

> 3.1 Given that I am a user, when I successfully log in/register then I will be presented to the homepage (US: 1.1)

> 3.2 Given that I am a user when I select the change details page link, then I will be able to change my account details (US: 1.2)


***
## Completion ##

The following is the list of all the tasks that the members of each group accomplished, including the tasks that are not related to user stories:

### Database and Admin (Duran) ###

* Duran
1. Created Wiki
2. Wrote System Architecture and Requirements Analysis; Specification and Completion for Sprint 1
3. Created and formatted the database
4. Wrote the database functions

### Back-End and Testing (Dylan and Yoshailen) ###

* Dylan
1. Wrote tests for validation.js
2. Setup circleci and codecov

* Yoshailen
1. Worked on validation.js,login.js,registration.js back end files
2. Worked on integrating the front end pages with the back end files


### Front-End (Nelson) ###

* Nelson
1. Created the login page
2. Created Registration Page
3. Created Profile Page
4. Created Welcome Page
