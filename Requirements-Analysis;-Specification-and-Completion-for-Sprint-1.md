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

> 2.2 As a user, I should be able to log out of my account so that the device no longer has access to my user-specific data

2. Tasks:

> Backend/Testing Team:
> > 2.1 Validate user email address (US:1.1)

> > 2.2 Validate user password (should be 6 characters long) (US:1.1)

> > 2.3 If user input is valid use the database method to login (US:1.1)

> > 2.4 If user input is invalid toast an error message for the user (US:1.1)

> > 2.5 Log out users if they are logged in using the database method (US:1.2)

> > 2.1 Create the login function using email and password (US: 1.1)

> Database Team:
> > 2.1 Create login function using email and password (US: 1.1)

> > 2.2 Create a logout function that changes the AuthState (US: 1.2)

> Frontend Team:
> > 2.1

3. User Acceptance Tasks

> 3.1 Given that I am a user, when I log in, then I will have access to all my user-specific data (US: 1.1)

> 3.2 Given that I am a user, when I log out, then the device will no longer have access to the user-specific data or functionality (US: 1.2)
