# Third Year Software Design Project
### Group name: Runtime Terror
### Group Members:
* Craig Sevell
* Uwais Suliman
* Banica Manga
* Iman Ahmed
* Aaliya Makda

### Group Supervisor: Dr Ritesh Ajoodha

## The Problem
As a group, we were requested to build a system for researchers at the University of the Witwatersrand, Johannesburg. This system is intended to assist researchers with identifying research questions and topics from the given data set of student outcomes. The outcomes of students are defined as "Excluded", "Proceeded", "Qualified" and "Incomplete". 

## The Solution
The idea presented was to create a Web based application that presents the data in a fun and easy to understand manner. The solution presented involved a dashboard that would generate graphs based on queries submitted by the user, as well as pre-determined graphs based on the attributes presented in the data set. 

BID-E, Business Dashboard for Exclusion, is a dashboard built for researchers. This platform allows you to identify anomalies, trends and questions that may arise in the data you are presented with.

### Language used to build the system: C#
### Framework Used: MVC ASP.Net

# Project Backlog
* The system should have user authentication to prevent any unwanted and unauthorized access to the data set
* The system should have a sign up/register action to provide new researchers with a platform to access the data set
* The system should be designed in a professional manner that is user friendly, has intuitive navigation, provides concise content, and contains strategic use of visuals (User Interface and Experience)
* The system should be able to display the given data set on visually appealing graphs that are easy to interpret
* The system should allow the user to apply filters on the data set which will return the relevant information on a graph/s
* The system should provide a user friendly graph key for the researcher to identify the different attributes returned by a search/query
* The system should allow the user to exit/logout at any given time of use
* The software development team must document every section of the project for management and maintenance of the system
* The software development team must follow test driven development to prevent bugs in the code

# Software Architecture and Design
## Development View

### Component Diagram
This diagram illustrates the different system components. The user will be interacting with a view. An action is triggered and the relevant controller will handle the action. The model retrieves the request from the database, if data is required, and then is updated. The controller then sends an update to the view. 

![Component Diagram](https://user-images.githubusercontent.com/30703247/82793999-142a5380-9e72-11ea-9d38-25cc2f106a63.png)


## Logical View

### State Diagram 
This diagram is used to represent the behaviour of the application. It models the interactions that take place within the external entities and the system by showing the different states of the entity as well as the triggers/events that offset these states. 

![statechange](https://user-images.githubusercontent.com/61209797/84607006-c5893b80-aeaa-11ea-9143-5f511b67428f.jpg)


### Class Diagram
This diagram depicts a structural breakdown of the computational, communication and behavioural responsibilities of the system. It shows a breakdown of the different classes and related methods within the system. 

![classdiagram](https://user-images.githubusercontent.com/61209797/84606988-a094c880-aeaa-11ea-8a63-8557000cae48.jpg)


## Physical View
### Deployment Diagram
This view depicts how the application is connected to the user by showing how data is physically stored and processed, as well as how software components are interconnected on the physical layer.

![Blank Diagram](https://user-images.githubusercontent.com/61203750/80758302-c1d96980-8b35-11ea-8c31-d198a3e39537.png)


## Process View
### Activity Diagram
This diagram shows the flow of the system according to the process the system will go through during each step. In this system the user enters their login details and will be granted access if their credentials are correct. From there the user will be sent to dashboard where they can either just view the main data displayed or filter the data to their liking.

![Activity_Diagram_Final](https://user-images.githubusercontent.com/61242987/84574768-13b61600-ada9-11ea-9357-01dcc0ac53b2.jpg)

### Sequence Diagram 
This diagram shows the sequence in which the objects of the system interact with one another. The user will interact with the web page and the web page will interact with the database to retrieve the relevant data the user requires to login and to filter the data.

![Sequence Diagram](https://user-images.githubusercontent.com/61242987/80744773-7d42d380-8b1f-11ea-8198-969d35bb06c6.png)

## Use-Case Diagram

This diagram shows the functions of the system and the actors that participate in the system. We have 2 actors namely, Lecturer's and student Researcher's. The system has 5 cases(views) that both the actors can access.


![Untitled Diagram](https://user-images.githubusercontent.com/61242987/84574917-09484c00-adaa-11ea-995e-dd9f63ff009d.jpg)



