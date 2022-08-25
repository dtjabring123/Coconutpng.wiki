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