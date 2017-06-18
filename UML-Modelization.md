# UML Modelization
Here you will find the UML modeling of our project.
##### **You will find :**
* A package diagram
* Class diagrams
* Sequence diagrams

***

# Package Diagram
![Package Diagram](https://exia-aix-a1.github.io/Boulder-Dash/Wiki/img/diagramPackage.png)

* The DAO package is used to connect and interact with database (CRUD) it It encapsulates the data access.
* The Model is the set of elements that make up the game, but also the different types of data formats useful to the program.
* The view will allow interaction with the use but also to display the elements on the screen (HMI).
* The controller takes care of the communication between different modules of the project but also to animate the elements like the players, the monsters, etc ...
It will make the link between the DAO and the model.

* Between the view and the Model it is the observer interface that will take care of the communication Model to view (when a Model is edited the view will update)

* With the interface IMove the controller can animate the models, with IOrderPerform it will be able to execute orders to the models or to the view to for example to delete an elements, create an explosions, etc.
***

# Class Diagrams
## DAO (Data Access Object)
![DAO Class Diagram](https://exia-aix-a1.github.io/Boulder-Dash/Wiki/img/ClassDiagrammeDAO.png)
![DiagramClass DAO](https://exia-aix-a1.github.io/Boulder-Dash/Wiki/img/ClassDiagramDAO2.png)


***
## Model
***

## View
***

## Controller
***

## Main

***