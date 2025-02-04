# Services
Following the separation of concerns (SoC), each service is stateless and passive, only executing commands it receives for tasks they are specialised for, while a central authority (the orchestrator), running in the behaviour tree, decides on the sequence of those commands to achieve complex behaviours. This modular architecture was chosen for better fault management scalability. With the clear separation of concerns, the state machine can be thought of as “what to do”, while the services can be thought of as “how to do it”.

* Services are stateless and reactive and don’t contain lengthy conditional logic or decision-making.
    * Respond to simple commands
    * Publish events or status updates when they complete their tasks
    * Communicate with other services in order to complete the task they have been asked for
  * There should be a straightforward mapping of commands to actions
* Centralise the complex logic in the orchestrator, which should contain the complex sequence of behaviours
     * The control flow should be clear; all the steps should be visible and traceable from the orchestrator code.
     * The entire code base is event-driven and non-blocking


## Database

This service stores the state of the program, such as transient and persistent data.


## Peripherals


## Reminder

This service contains time-triggered behaviour.


## Robot control

The service contains specific functions to control the robot's behaviour, such as moving the head and generating expressions, such as in the eyes, mouth, or head movements.


## Speech recognition

This service connects to a chatbot API and is the robot's dialogue manager.


## State management

The state machine uses a hybrid architecture consisting of a reactive and deliberate layer. The reactive layer uses the subsumption design architecture, and the deliberate layer uses either a behaviour tree or a finite state machine to manage complex hierarchical or stateful behaviours. Both architectures are used to provide a flexible and capable control system.

On each update, the BehaviourBranch would update its orchestrator, which in turn commands the services. The branch defines which services run together, and its orchestrator defines how they are sequenced and controlled.

The behaviour branch Initialises and tears down its services.

The robot's services are activated and managed by a centralised controller. It uses a hybrid architecture that consists of a reactive and deliberate layer. The reactive layer follows the subsumption design architecture, while the deliberate layer uses a finite state machine and a behaviour tree to handle complex hierarchical or stateful behaviours. Both architectures work together to provide a flexible and capable control system.

The Reactive Layer immediately responds to critical conditions and can influence the high-level FSM to manage the overall state of the robot.
The High-Level FSM determines which behaviours should be active or inactive based on the robot's overarching state and signals from the reactive layer.
Behavior Trees execute specific behaviours and operate under the FSM's high-level state.
This architecture ensures the capability for concurrent, complex behaviours while providing a clear, high-level state representation. It also ensures that safety and reactive behaviours are promptly executed. This structured approach facilitates manageability, scalability, and safety in the robot.

In this centralised approach, all the data is passed through the state machine, i.e. microservices interact with the state machine only, and edge services are the ones that interact with the sensors and actuators.

## User interface


## Share libraries

shared_libraries hold modules containing functions, classes, or variables used across multiple services
* MQTT config. it should include all the available topics
* custom_logging.py could establish a logging setup to be used throughout all services.


## Configuration


# Errors and warnings
Errors that pause the system
1. No network
2. Loose connection to the robot

Warnings that allow the system to continue
Failure to process a request

I transition the FSM to an error state to ensure all services are paused and that requests are not accepted when an error is detected.

The orchestrator should pause its requests and wait until the error is resolved. If possible, all services should cancel the current execution. If the check-in has started already, then it restarts from the last question it asked.

When loading the check-in scenario, show what the system is currently checking/setting up so the user knows what background process is happening.

Is there a way of checking if the robot is connected? Can I continuously ask the robot if it’s connected or not? Periodically check if the robot is connected check if the robot is connected as soon as the check-in button is pressed.