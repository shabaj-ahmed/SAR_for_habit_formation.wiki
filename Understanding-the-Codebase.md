# Services
Each service is an independent unit of functionality that performs a specific task. This architecture was chosen for better fault managment 
## Database

This service stores the state of the program such as transient and persistent data


## Peripherals

## Reminder

This service contains time triggered behaviour


## Robot control

The service contains the specific functions to control the robots behaviour such as moving the head and generating expressions such as on the eyes, mouth or head movement


## Speech recognition

This service connects to a chatbot API and and is the dialog manager for the robot


## State management

The robot's services are activated and managed by a centralised controller. It uses a hybrid architecture that consists of a reactive and deliberate layer. The reactive layer follows the subsumption design architecture, while the deliberate layer uses a finite state machine and a behavior tree to handle complex hierarchical or stateful behaviours. Both architectures work together to provide a flexible and capable control system.

The Reactive Layer immediately responds to critical conditions and can influence the high-level FSM to manage the overall state of the robot.
The High-Level FSM determines which behaviours should be active or inactive based on the robot's overarching state and signals from the reactive layer.
Behavior Trees execute specific behaviours and operate under the FSM's high-level state.
This architecture ensures the capability for concurrent, complex behaviours while providing a clear, high-level state representation. It also ensures that safety and reactive behaviours are promptly executed. This structured approach facilitates manageability, scalability, and safety in the robot.

In this centralised approach all the data is passed through the state machine i.e. micro services interact with the state machine only and edge services are the ones that interact with the sensors and actuators.

## User interface

In the Terminal, go to the location where this application is located.

Set flask enviroment vairable to $ export FLASK_APP=webapp.py This is so that flask knows which application to run.

To run the app enter $ python -m flask run this will run the Flask app in the development server.

## Share libararies

## Configuration