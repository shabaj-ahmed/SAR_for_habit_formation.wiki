# Services
Each service is an independent unit of functionality that performs a specific task. This architecture was chosen for better fault management
 
## Database

This service stores the state of the program such as transient and persistent data


## Peripherals

## Reminder

This service contains time triggered behaviour


## Robot control

The service contains specific functions to control the robot's behaviour such as moving the head and generating expressions such as on the eyes, mouth or head movement


## Speech recognition

This service connects to a chatbot API and is the dialogue manager for the robot


## State management

The robot's services are activated and managed by a centralised controller. It uses a hybrid architecture that consists of a reactive and deliberate layer. The reactive layer follows the subsumption design architecture, while the deliberate layer uses a finite state machine and a behaviour tree to handle complex hierarchical or stateful behaviours. Both architectures work together to provide a flexible and capable control system.

The Reactive Layer immediately responds to critical conditions and can influence the high-level FSM to manage the overall state of the robot.
The High-Level FSM determines which behaviours should be active or inactive based on the robot's overarching state and signals from the reactive layer.
Behavior Trees execute specific behaviours and operate under the FSM's high-level state.
This architecture ensures the capability for concurrent, complex behaviours while providing a clear, high-level state representation. It also ensures that safety and reactive behaviours are promptly executed. This structured approach facilitates manageability, scalability, and safety in the robot.

In this centralised approach all the data is passed through the state machine i.e. microservices interact with the state machine only and edge services are the ones that interact with the sensors and actuators.

## User interface

In the Terminal, go to the location where this application is located.

Set the flask environment variable to $ export FLASK_APP=webapp.py This is so that Flask app knows the application entry point.

To run the app enter $ python -m flask run this will run the Flask app in the development server.

## Share libraries

## Configuration

# Errors and warnings
Errors that pause the system
1. No network
2. Loose connection to the robot

Warnings that allow the system to continue
Failure to process a request

I transition the FSM to an error state to ensure all services are paused and not accepting requests when an error is detected.

The orchestrator should pause its requests and wait until the error is resolved. If possible, all services should cancel the current execution. If the check-in has started already, then it restarts from the last question it asked.

When loading the check-in scenario, show what the system is currently checking/setting up so the user knows what background process is happening

Is there a way of checking if the robot is connected? Can I continuously ask the robot if it’s connected or not? Periodically check if the robot is connected check if the robot is connected as soon as the check-in button is pressed.