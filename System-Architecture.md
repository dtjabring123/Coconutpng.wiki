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


***
## 4+1 Architectural View Style ##

This section will be constantly updated along with each sprint in order to display the current state of the architecture. As such, for now, the views will be very barebones as there have not been a large number of requirements from the client.

### Logical View ###
This view concerns what a user will be able to experience when dealing with the software product. Currently, the main URL of the website directs the user to the login page. On this page, the user will be presented with the option to log in via their email and password. After logging in, they will be redirected to their homepage which will display their details. Should the user not have an account with the application, they will be able to click a button/link that will take them to the registration page. Upon entering this page, they will need to enter the following details in order to make an account:

1. First name
2. Last name
3. Date of birth
4. ID number
5. Phone number
6. Email address
7. Password
8. Confirm password (for redundancy checking)

Upon entering the home page, the user can change their details if necessary. The only details that the user will be able to change are restricted to their names; password and phone number. In order to change these details, they would need to enter their id number (which will not be displayed on their home page) as a form of confirmation.

To log out, there will be a hyperlink/button which the user can click to do so. After which, they will be redirected to the login page where they will need to log in once again.

### Development View ###

### Process View ###

### Physical View ###

### Scenarios ###