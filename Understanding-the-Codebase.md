To manage the complexity of this study, the codebase follows a microservice architecture, where each independent service is responsible for a specialised task. Services are stateless and only execute commands received from a central authority. This central authority follows an event-driven architecture enabled through state machines.

This modular architecture was chosen for better fault management and scalability. With this clear separation of concerns, the state machine defines "what to do", while the services handle "how to do it".

# Services

General Principles
* Stateless & Reactive: Services do not contain decision-making logic.
* Simple Command Execution:
    * Commands received → Immediate execution → Publish status updates.
* Event-Driven Communication:
    * Services communicate only when needed to complete a task.


## Database

The database service manages two databases:

### 1. Persistent Database
Stores service state data for system continuity.
|    id    | service_name | state_name | state_value |
| -------- | ------------ | ---------- | ----------- |


### 2. Study Database
Stores research-related data for later analysis.


#### Study meta

Tracks study-wide metrics.

|    id    | number_of_interactions_in_a_day | number_of_robot_crashes | number_of_network_failures | number_of_network_failures | reminder_message |
| -------- | ------------------------------- | ----------------------- | ------------------------- | -------------------------- | ---------------- |


#### Check-In meta database

|    id    | checkin_time | checkin_duration |
| -------- | ------------ | ---------------- |


#### Check-In database

|    id    | question | response |
| -------- | -------- | -------- |


## Peripherals

This service monitors and controls the devices connected to the computer. The two devices connected are the WiFi router and the LCD touchscreen. The service will monitor the network connection status and the internet speed. For the touch screen, it will turn off the backlight after ten seconds of inactivity.

## Reminder

This service contains time-triggered behaviour. One of the daily interactions is a reminder that the robot leaves its docking station to encourage the user to perform their chosen behaviour. The reminder service triggers the reminder to start only if no other behaviour is running and it's past the time the reminder should have been sent.


## Robot control

The service isolates the Anki Vector SDK and exposes specific behaviours:
* Test to speech
* Drive off the charger
* Drive back onto the charger
* Animations are for happy, sad, greeting, backchanneling, and celebration.

The robot control service also manages the connection to the robot and attempts an automatic reconnect in the event the connection to the robot is lost. It periodically checks if the robot is connected and attempts a reconnect if it is not or throws an error if the robot cant be reconnected.


## Speech recognition

This service connects to the microphone and processes the speech into text using Google Cloud Speech-to-text recognition. As soon as the first question is asked, it waits 15 seconds for the participant to start talking. Once the participants start to give their response, it will wait for 3 seconds of silence to signify the end of the participant's response. The responses collected can be for either open or closed ended questions. For closed-ended questions, the speech service can distinguish between a numeric number for responses like ret style or between a yes and no.


## State management

The state machine uses a hybrid architecture consisting of a reactive and deliberate layer. The reactive layer uses the subsumption design architecture, and the deliberate layer uses both a behaviour tree and a finite state machine to manage complex hierarchical and stateful behaviours. Both architectures are used to provide a flexible and capable control system.

The Reactive Layer immediately responds to critical conditions and can influence the high-level FSM to manage the overall state of the robot. The High-Level FSM determines which behaviours should be active based on the robot's overarching state and signals from the reactive layer. Behavior Trees execute specific behaviours and operate under the FSM's high-level state. This architecture ensures the capability for concurrent, complex behaviours while providing a clear, high-level state representation. It also ensures that safety and reactive behaviours are promptly executed. This structured approach facilitates manageability, scalability, and safety in the robot.

The state machines have been coded to be event-driven and, therefore, non-blocking. On each update, the BehaviourBranch would update its orchestrator, which in turn commands the services. The control flow within the orchestrator is defined as steps to ensure the execution of complex behaviour is traceable. Each branch in the behaviour tree is defined with the services as leaf nodes; it needs to execute its behaviour. When switching from one branch to another, the services are deconstructed before being initialised to the new branch behaviour.


## User interface

The user interface is a web app written with Flask and is designed to simulate a touch application. The UI consists of four main pages: home, check-in, history, and settings. Communication between the Python code and the HTML is done through web sockets as well as AJAX to respond to user click events, allowing the UI to respond dynamically to user and backend requests.

## Share libraries

shared_libraries hold modules containing functions, classes, or variables used across multiple services
* MQTT config. It should include all the available topics
* custom_logging.py could establish a logging setup to be used throughout all services.


## Configuration

The configuration contains the environmental value as well as personalised participant setup information.
* In the .env file, the API keys and hardware-specific and software-specific environment variables are stored.
* The initial_configurations.py is a class that stores the configurations that have been set up for a specific user, personalising the setup for a particular user.

# Errors and warnings

The only critical error that will cause a dialogue box to appear on the screen is a loss of connection to the robot error. When this occurs, the dialogue box will show up with a prompt to ask the participant to check the robot is powered on and the network is connected and allow the option to press re-connect to manually attempt to connect to the robot again after the issue has been resolved.

When an error occurs the FSM to an error state to ensure all services are paused and that requests are not accepted until the error is resolved. If possible, all services cancel the current execution. If the check-in has started already, then it restarts from the last question it asked when the error is resolved.

# Feedback 
During the first load, and before the check-in has started. There is a loading indicator showing what what checks are currently being performed, so the user knows what background process is happening.