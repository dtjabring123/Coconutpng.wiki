Welcome to the Coconut.png wiki!

The goal of this project is to successfully develop a forum application akin to StackOverflow and Reddit, that will be used by students and employees at the University of Witwatersrand.

This wiki page will give a current description of the software product at the time as well as a high-level outline of the software architecture. The architecture will be updated alongside the project should a change in the software architecture become necessary.

***
# **Software Architecture** #

## High-level Outline ##

After the initial sprint planning with the client, where we heard his vision for the project, the architecture for the system was decided as it would ease the integration and development process a great deal. We decided upon a hybrid of the Model-View-Controller and the 3-tiered Client-Server architecture where the tiers each corresponded to each component. Some of the reasons that we picked this style include:

1. The client wanted there to be different roles, each of which had additional permissions. Thus by using the MVC architecture, we can make use of its property to use multiple views (where each one will depend on the type of user) instead of dynamically adding functionality to the view/presentation layer which might induce some lag and can be very error-prone. (Why we need the MVC model)

2. By forming a hybrid between the two models, we can have the application layer, which is the most important interface, be a part of both the model and the controller as the client-server architecture allows for distributed development and thus elevates the need to have one application handle all the business rules. (Why we need the Client-Server model)

3. Due to the separation of concerns into three layers, we could allocate members to primarily focus on separate aspects of the software solution. This reduces the number of people assigned to a more significant overall task and thus reduces confusion and communication problems between members. This makes scalability; security and maintenance a lot simpler.

4. Due to the components/tiers being separated, simultaneous development may occur with stubs acting in the place where input from another component/tier is necessary.

5. There is a low coupling as the layers/components are not dependent on each other's implementation, but rather on the functionality that they provide.

6. Due to the few closed layers/components, the overall complexity is reduced, as there needs to be a distinct significant amount of processing done at each layer which then prevents the formation of an architectural sinkhole or the possibility of the system drifting into a monolithic system.

Our Hybrid-Architectural style can be described as follows:

1. Presentation Layer or View: This will be used to display the relevant properties of the model to the user. It is comprised of 3 separate views, 1 for each role, with them being: Banned; User, and Moderator. The languages that will be used to accomplish this will be CSS; HTML and React

2. Application Layer: As was noted above, in terms of the MVC model the application layer will be a part of both the model and the controller. This is due to the fact that the model is very heavily based upon data that is fetched from the database (more on that shortly). However, to format the data correctly for said database, a significant amount of preprocessing/postprocessing needs to be done on the data. Due to this the application layer will be responsible for getting the user's input and data from the database and performing the necessary functions on them as needed. The language that was chosen to do so was JavaScript which would extensively use the Node.js package as it would enable communication with the database.

3. Database Layer: This would be responsible for the storage and retrieval of the data from a database and would be found only in the model part of the MVC architecture. In addition to this, some preprocessing will be done in the application layer to add some security to the data. The Database Management System that was chosen to handle these requests was Firebase's Firestore Database.


The reasons for our choice of making use of these languages can be simplified to the actions below:

> The reasonings behind HTML; CSS; JavasScript and Node.js are:

1. They are the given standard for software that will provide services that the client requires. The client requires service-providing software, thus it was necessary to use software that would be able to run on the majority of the customer’s target audiences’ devices and should be legacy-compatible with future versions of said languages such that it would not be necessary to constantly refactor the code to keep up with current standards.

2. There are enough resources online that are available for free which will allow us to learn the necessary skills at a fast pace.

3. The combination of the choice of the languages and the DBMS enable all future requirements of the client to be met, or at least for extensions to be easily added which can enable said support.

4. CSS will allow us to use the same style throughout the product thus reducing workload and will make the site more aesthetically pleasing. In addition, there are a bunch of boiler templates that are available to use that will allow us to play around with the UI design of the website.

5. JavaScript will allow us to make static web pages dynamic by being able to incorporate user interaction.

6. React will allow us to compile multiple JavaScript files into one, thus allowing us to use methods from different scripts without having to redefine those methods. In addition, React makes it easy to go from development to design by enabling the creation of components that can be used in UI design.

> Some of the reasons why we chose Firebase's Firestore Database as our DBMS include:

1. It is a NoSQL database thus it is designed to store high volumes of unstructured data and is scalable in terms of the number of requests that it can take at a given time.

2. The documentation related to its development is informative and always up to date.

3. It has a modular parallel design such that multiple different types of requests can be made simultaneously where multiple scattered entries need to be retrieved at the same time.

4. We can specify the location of the server (Europe-East) which can help reduce the amount of time the user has to wait for a request to be handled.

5. It has the functionality to host the website, thus we can be sure that no requests can be made in the case that the site is down.

6. Provides additional functionalities that remove a lot of work on the application layer (i.e., user authentication and tracking).

7. Run by Google, thus we can incorporate a common platform into the app and can use their implemented analysis system.
###  High-level Architecture Diagram ###
![High_Level_Deployment_Diagram](https://user-images.githubusercontent.com/92608156/188315820-62b8e83d-d1c4-4553-a711-af6de53a5bd9.PNG)
***

## 4+1 Architectural View Style ##

This section will be constantly updated along with each sprint in order to display the current state of the architecture. With the current sprint, the software solution is at a stage to be applicable to be a minimum viable product, and as such, there is a lot more that can be done to improve on it.

### Logical View ###
This view concerns what a user will be able to experience when dealing with the software product. Currently, the main URL of the website directs the user to the login page. On this page, the user will be presented with the option to log in via their email and password. After logging in, they will be redirected to their homepage which will display a brief overview of all the questions. Should the user not have an account with the application, they will be able to click a button/link that will take them to the registration page. Upon entering this page, they will need to enter the following details in order to make an account:

1. First name
2. Last name
3. Date of birth
4. ID number
5. Phone number
6. Email address
7. Password
8. Confirm password (for redundancy checking)

Upon entering the home page, the user can change their details if necessary by navigating to their profile page via the nav bar. The only details that the user will be able to change are restricted to their names; password and phone number. In order to change these details, they would need to enter their id number (which will not be displayed on their home page) as a form of confirmation.

To log out, there will be a hyperlink/button which the user can click to do so. After which, they will be redirected to the login page where they will need to log in once again.

A user will then also be able to ask a question that will appear on the home page. To ask such a question they would have to enter a title and a description representing a question. Once a question has been asked, people can provide feedback by providing a response to the question by entering an answer to the question. Both questions and answers can be liked (liked/disliked or dis/like taken away) in order to provide feedback about the said piece of text. Users will also be able to sort the responses to questions in ascending and descending order based on date and number of likes. Finally, admin members and the author of a question will be able to mark a response as correct to indicate to the others that this is a valid solution.

### Development View ###
This view is concerning the administrative side of the product from the programmer's point of view and is used to see the decomposition of the system into separate components. The presentation layer will be composed of multiple views, however, for the current state of the product, all views beside the question view will be identical (this one allows admins and authors additional functionalities) as the rest of the role-specific functionality has not been integrated as of yet. The current sub-components included are:
1. Logging into the user's account
2. Registering as a user
3. Logging out of the user's account
4. Changing the user's details
5. Viewing question/s
6. Liking questions/responses
7. Creating questions/responses/comments
8. Getting responses/comments from the specific parent collection
9. Marking responses that are correct (role specific)

In order to accomplish this, the application layer will provide an interface with each of the subcomponents that allow those functions to be resolved. Each subcomponent in the user interface is connected to an applicable subcomponent within the application layer (controller and model) which will be responsible for implementing the functionality of what is presented to the user. These subcomponents will be the code itself. To keep track of all the changes in the data, a database was needed. The database itself will be split into multiple sub-components that will provide interfaces to all the subcomponents within the application layer component. It is important to see that the user interface has no direct path to the database through a single API. This is a strict rule to follow as we have closed layers in our architecture to ensure the database's security and this is a reason why the hybrid architecture was chosen as the MVC model allows for direct communication between the view and the model.

### Process View ###
This view is mainly(and is designed to be) used by system integrators for them to understand the workflow and the interactions present within the system to be. Some things that the integrators can expect to occur are the following: The database is in a state of always-listening, this means that it will always be listening to changes, even in the event that the website is not responsive (to manage this, any functions with calls to the database were designed with the purpose of not making unnecessary calls). The database will then get requests from the backend when it is prompted to retrieve/create/update a file from the database based on user input in the view/presentation layer. Some examples of these inputs are:

1. User logging in
2. User registering
3. User logging out
4. User updating their details
5. User viewing a specific question
6. User adding a question/response/comment
7. User sorting the responses
8. User liking a question/response
9. User marking a response as correct

In these scenarios we can expect the following requests to be made from the back-end and their relevant responses to be received from the database:

1. User auth token is returned if they signed in with a viable account
2. User auth token is returned if their registration is successful
3. A null auth token is returned by the database to let the back-end know that the user has signed out.
4. All queries made to the database will return with a "success/failed" indicator to show the backend if the query was successful or not
5. All successful queries to the database will return either a JSON or an array of JSONs of the requested entry/ies. This will then be used for post-production before being set to the view.

Due to the separation of the tiers and using an MVC model, the workflow can be designed with the intent of being relatively simple. This would make debugging easier, and the code a lot more readable in terms of third or second-party individuals. Each of these subsystems that have its own workflow work asynchronously without the need to call upon or rely upon other systems. This makes the system quite self-explanatory and modularised resulting in a decrease in complexity and dependencies.

### Physical View ###
This view is to be used by the system manager and is used to describe the physical distribution and connection of components of the product. For the current sprint and all future sprints, the website itself will be hosted by Firebase's hosting functionality and the users will be able to access the website through their compatible devices. The clients' device will have a browser in which the application will be run. This browser serves as an Execution Environment Node as the CSS; JavaScript; HTML and React files will be run on this browser. The clients' browser will then generate artifacts which it will send to the Firebase Firestore Database that we have set up to be located in Eastern Europe as it is the closest server to the majority of the client's target audience and thus will reduce any form of communication delays should we have chosen another location. The Firestore Database itself is a distributed database and thus the files are stored at multiple locations to preserve data security. However, when interfacing with the database, all the servers act as a single server which helps with a layer of abstraction. The database will then receive artifacts from the clients' browsers and return artifacts to the client back if it is necessary. 

### Scenarios ###
The scenarios for this sprint are identical to the logical view, but just to summarise; in the current sprint, the user can accomplish the following tasks:

1. Login
2. Register
3. Log out
4. Update User Details
5. View question/s
6. Like questions/responses
7. Create questions/responses/comments
8. Get responses/comments from the specific parent collection
9. Mark response (role specific)

## UML Diagrams ##

***

### Logical View ###

Class Diagrams:

database_functions:

![database_functions_class_diagram](https://user-images.githubusercontent.com/92608156/189871034-04a49bea-e998-4aa5-bd32-3f0074435177.PNG)

login:

![login_class_diagram](https://user-images.githubusercontent.com/92608156/189871059-f8961fdb-b793-451a-ab9b-c980923c6448.PNG)

register:

![registration_class_diagram](https://user-images.githubusercontent.com/92608156/189871086-4f37deaf-8356-419a-b6b3-9b9e78dd6f93.PNG)

validation:

![validation_class_diagram](https://user-images.githubusercontent.com/92608156/189871147-2773cb58-ebf1-47fd-a599-a1d8322b0b5e.PNG)

create_question:

![create_question_class_diagram](https://user-images.githubusercontent.com/92608156/191354335-dab4b41b-2fbc-43a1-8eca-6c02b7773dd2.PNG)


State Diagrams:

database_functions:

![database_functions_state_diagram1](https://user-images.githubusercontent.com/92608156/190010059-a7e8e8bd-847a-43d6-a548-262729e19343.PNG)


![database_functions_state_diagram2](https://user-images.githubusercontent.com/92608156/190010065-bc6c3b4e-2e18-4ed5-bc45-32963d519a49.PNG)


![database_functions_state_diagram3](https://user-images.githubusercontent.com/92608156/190010067-3925f03e-947f-465c-a0d5-0cac69137124.PNG)


![database_functions_state_diagram4](https://user-images.githubusercontent.com/92608156/190010069-6a9cc107-3fad-4349-a63d-87258692f53d.PNG)


![database_functions_state_diagram5](https://user-images.githubusercontent.com/92608156/190010072-fc1f8222-c527-422d-813b-4bd48f7fe4fe.PNG)


![database_functions_state_diagram6](https://user-images.githubusercontent.com/92608156/190010888-dfc809a8-f867-4c34-9b64-28d1168bc2ee.PNG)


![database_functions_state_diagram7](https://user-images.githubusercontent.com/92608156/190010077-b32f2d52-668a-4af1-8925-2a3cb1abe025.PNG)


![database_functions_state_diagram8](https://user-images.githubusercontent.com/92608156/190010078-6e8c112c-2575-4614-b80c-0ffb3186ab3e.PNG)


![database_functions_state_diagram9](https://user-images.githubusercontent.com/92608156/190010080-e7bc4942-446f-48e4-b979-5f065205f3d5.PNG)


login:

![login_state_diagram](https://user-images.githubusercontent.com/92608156/190085791-631417c1-8499-410a-ae99-2586cad05d11.PNG)

registration:

![registration_state_diagram](https://user-images.githubusercontent.com/92608156/190085841-af4e5962-645b-4cd8-b5ce-3bfdb1cc3048.PNG)

validation:

![validation_state_diagram1](https://user-images.githubusercontent.com/92608156/190085879-dfe461c9-0ff1-4253-b248-98ef0eea4930.PNG)

![validation_state_diagram2](https://user-images.githubusercontent.com/92608156/190085885-bf103db1-8d32-4769-b4cd-8545d2db794e.PNG)

![validation_state_diagram3](https://user-images.githubusercontent.com/92608156/190085889-8b49cca2-9199-4fb1-b7f3-c28a8e84f34b.PNG)

![validation_state_diagram4](https://user-images.githubusercontent.com/92608156/190085891-1dc801d4-b3b5-4c14-917f-a0db5a2edf16.PNG)

create_question:

![create_question_state_diagram](https://user-images.githubusercontent.com/92608156/191354447-c6be3b88-fb82-4c27-830f-421f6d61654c.PNG)


***

### Development View ###

Component Diagram

![component_diagram](https://user-images.githubusercontent.com/92608156/190256291-c29d9f66-0683-4654-a457-29a3b46f06ab.PNG)

***

### Physical View ###

Deployment Diagram

![Deployment_Diagram](https://user-images.githubusercontent.com/92608156/190111237-02e75a99-174a-4044-9b05-f318ded3aed1.PNG)

***

### Process View ###

Activity Diagram

![activity_diagram](https://user-images.githubusercontent.com/92608156/190357093-82c70248-6c12-4323-ada7-0335e0d6b525.PNG)


Sequence Diagram

![sequence_diagram](https://user-images.githubusercontent.com/92608156/190372978-18aeae2a-8055-42dc-8e66-6398e954929d.PNG)


***
### Scenarios ###

Use Case Diagram

![Scenario_Diagram](https://user-images.githubusercontent.com/92608156/190109195-ee4e9e0a-c868-4cce-9bd5-74819e1883ef.PNG)



