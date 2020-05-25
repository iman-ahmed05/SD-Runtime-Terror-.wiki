## Development View

### Component Diagram
This diagram illustrates the different system components. The user will be interacting with a view. An action is triggered and the relevant controller will handle the action. The model retrieves the request from the database, if data is required, and then is updated. The controller then sends an update to the view. 

![Component Diagram](https://user-images.githubusercontent.com/30703247/82793999-142a5380-9e72-11ea-9d38-25cc2f106a63.png)


## Logical View

### State Diagram 

### Class Diagram
This diagram depicts a structural breakdown of the computational, communication and behavioural responsibilities of the system. It shows a breakdown of the different classes and related methods within the system. 
![ClassDiagram](https://user-images.githubusercontent.com/61209797/80963501-592d0e00-8e0f-11ea-8060-1cb3bf130076.jpg)


## Physical View
### Deployment Diagram
This view depicts how the application is connected to the user by showing how data is physically stored and processed, as well as how software components are interconnected on the physical layer.

![Blank Diagram](https://user-images.githubusercontent.com/61203750/80758302-c1d96980-8b35-11ea-8c31-d198a3e39537.png)


## Process View
### Activity Diagram
This diagram shows the flow of the system according to the process the system will go through during each step. In this system the user enters their login details and will be granted access if their credentials are correct. From there the user will be sent to dashboard where they can either just view the main data displayed or filter the data to their liking.

![Acticity Diagram without Admin](https://user-images.githubusercontent.com/61242987/80744003-47e9b600-8b1e-11ea-8bd2-d6b059165e36.png)

### Sequence Diagram 
This diagram shows the sequence in which the objects of the system interact with one another. The user will interact with the web page and the web page will interact with the database to retrieve the relevant data the user requires to login and to filter the data.

![Sequence Diagram](https://user-images.githubusercontent.com/61242987/80744773-7d42d380-8b1f-11ea-8198-969d35bb06c6.png)

## Use-Case Diagram

This diagram shows the functions of the system and the actors that participate in the system. We have 2 actors namely, Lecturer's and student Researcher's. The system has 3 cases(views) that both the actors can access.


![Use-Case Diagram](https://user-images.githubusercontent.com/61242987/82738518-7121ee80-9d38-11ea-976e-7370a5520e88.jpg)
