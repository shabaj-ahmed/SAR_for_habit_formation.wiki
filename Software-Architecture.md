# Libraries
All pytoh libraries that have been used in the project have beensaved in the requirments.txt file in the projects root directory.

# API's used
Google cloud speech recogmintion

## Control flow
The state machine uses a *hybrid architecture* consisting of a reactive and deliberate layer. The reactive layer should use the subsumption design architecture, and the deliberate layer should use either a behaviour tree or a finite state machine to manage complex hierarchical or stateful behaviours. Both architectures are used to provide a flexible and capable control system.

A micro service architecture was used as it allows for scalability for future socially assisitive robotic applications. With services the robotic system can be more easily managed and if a service fails or is not available a tool like Docker can be used to restart the service. Although this architecture takes considerable time and effort to get started it has the potential to have a greater impact on future projects that wish to build on top of it.

Event driven architecture was used to allow the robot to process and react to stinulus and events approbirately. There are many states that the robot can be in which influence the types of behaviours that the robot can express.

This code is built using a microservice architecture to ensure scalability. To make each service as stateless as possible, all service states and configurations are stored in a centralised database and loaded upon request. MQTT is used as the message broker to exchange messages, commands, and images between the services. To transition a service from one state to another a state machine is used.

I have used a centralised control system that uses state machines to orchestrate behaviour, ensuring that the robot's behaviour is coherent and appropriate. The robot's behaviour is divided into three layers:

1. High-level finite state machine (FSM),
2. Behaviour tree for planned actions,
3. Reactive layer for responding to environmental stimuli.
   This architecture provides a clear separation between reactive and deliberative actions while ensuring real-time responsiveness.

- Centralised Decision Making: The state machines act as central points for decision-making, ensuring that the robot's state is always considered before any action is taken.
- Simplified Debugging and Maintenance: With all decisions passing through a known point, tracking issues and understanding behaviour becomes more manageable.
- Consistency in Behaviour: Ensures that the robot's actions are always consistent with its current state, as defined by the state machines.
- Distributed data processing: Although the state machine decides which services should start and stop, the data processing occurs in each service


Since this is a long terms study it was important to be able to handle and manage errors appropriately.

### State less service
Services opperate statelessly, when they run they will collect data from the databse to inform where their current state is. In this way if a service has to shutdown or restart, it can start from close to where it was last. Variables are initialised when the service is first run and state specific variables are stored in the SQL databse and retrived when the service start up again. This is particularly useful if the robot was interacting with a participant and a connection was lost, this way the robot can reboot and start from where it left off.

The database is ran as a service and updates variables that are recived throguh subscription to specific topics and responds by publishing data to certain topics when requested. Transient data is stored in one database while permenant data used for analysis post study is stored in another database.

When each service goes on line they will request their configurations from the db to contol their behaviour.

### Event Driven Architecture Notes

I will be creating a event driven architecture for asynchronous communication.

- There are three common types of messages
  1. Command: Request work to be performed immediately. This is the message sent from the state machine
  2. Replies: Provided the result of a command message, this is sent by each service to give its status to the state machine
  3. Events: This is data sent from sensors either physical or digital to notify that a change has occurred. Criticla events are sent directly to the state machine while non-critical events are processed by services.
- Messages should have a time to live and not be processed after a certain time has elapsed…

- Messaging interaction patterns
  - Request-reply: wait for reply
  - Fire and follow up: Send message and continue with other processes while you wait for a reply
  - Fire and forget: send message but not wait for reply

- I will also be using a Event Notification Design Pattern to notify services that a state change has occurred and they should start processing their data and publishing their outcomes…
  - This pattern may not be suitable if service must operate in a synchronised manner…
- For the messages I send I can possibly do ‘Event Batching’ where subscribers can process one or more message in one message

# Centralised decision-making logic

- Robot behaviours are defined as the sequence of actions performed by the robot in order to achive a goal

The robot's services are controlled by a centralised controller, which uses a hybrid architecture that includes a reactive and deliberate layer. The reactive layer is based on the subsumption design architecture. while the deliberate layer uses a finite state machine to control highlevel behaviour and a behaviour tree to handle complex hierarchical or stateful behaviours. Both architectures work together to provide a flexible and capable control system.

1. The reactive layer responds immediately to critical conditions and influence the high-level finite state machine to manage the overall state of the robot.
2. The high-level finite state machine determines which behaviours should be active or inactive based on the robot's overarching state and signals from the reactive layer. Services will use the FSM to determine what action to take.
3. Behaviour trees execute specific behaviours and operate under the high-level state of the finite state machine. The branges of the behaviour tree are active based on the objective the robot is trying to achive. For example during an interaction the robot services that are active are the voice assistant, robot behaviour and screen while during configuration only the robot behaviour and screen are active.

This architecture ensures the ability to perform concurrent, complex behaviours while providing a clear, high-level state representation. It also ensures that safety and reactive behaviours are executed promptly. This structured approach facilitates manageability, scalability, and safety in the robot.

In this centralised approach, microservices only interact with the state machine, while edge services can interact with the sensors and actuators.

Each state will implement setup and cleanup actions that are executed when entering or exiting that state.
- State transition only occurs when the service has completed its shutdown or termination sequence...

The state machine only starts the service they don't process the data in the service. This is the job of the business logic that is contained in the servie.
- The state machines only start and stop behaviours they should not do any processing!
    - If the behaviour tree does not do any processing then it should not need to have all the data pass through it before going to a service as that just increases the transit time and the complexity of the state machine.

![High level state machine diagram](https://github.com/msahmed1/SAR_for_habit_formation/blob/development/documentation/state_machine_architecture_diagram_V1.png)

In theory the state machines should run in parallel, however in practice this has be implemented as running in sequence. The aim of the state machines are to control the robots behaviour. The parallel execution allows for state machines to finish fulfiling their commands before moving on to another task that has been requestd. This is to ensrue the safe termination of robot behaviour.

## Reactive Layer (Subsumption Architecture)
The reactive layer should handle critical events that can’t be delayed
- These are things like emergency stops or errors

The reactive layer uses a Subsumption Architecture. Critical data is processed based on it level of priority, for example the power off button should shut down all services immidiatly while a error should pause the system and display a message.

- **Behavior**: Each behavior represents a layer in the architecture and has access to sensory input and can produce an output.
- **Arbitrator**: Decides which behavior's output is allowed to control the robot by determining which layer should have control.

The subsumption architecture is used for reactive control in robotics because it allows the robot to respond promptly to environmental stimuli. It consists of layers of behaviour, where each layer can subsume the functionality of the layers below it.

Subsumption Architecture Structure:

- Behaviour: Individual behaviour classes that define a specific action or reaction of the robot.
- Arbitrator: A class that decides which behaviour gets control of the robot at any given time.
- Controller: A class that coordinates the execution of behaviours based on the decisions of the arbitrator.


## Deliberative Layer (Finite State Machine or Behaviour Tree)

The deliberative layer is designed to manage complex, hierarchical, and stateful behaviours in a more structured manner.

The shutdown/termination sequence is there to safely close any running programs and save the data instead of killing everything in one go

The user interface service is allways running. It is never turned off. It only reacts to the messages sent but the other services.

### Finite State Machine
The finite state machine controls the highlevel state. So that services that come online can confirm if they can opperate and under which conditions.

- State: Each state class represents a condition or stage in the robot's behaviour.
- Transition: Each transition class represents a shift from one state to another, typically triggered by some event or condition.
- State machine: The state machine class manages states and transitions, ensuring that transitions occur at the appropriate times and that the system's overall state is managed effectively.

Subsumption behaviour-based architecture mediation between which action to take based on a hierarchy. So a new activity with higher priority will take precedence over the current action.
Priority level:

- High priority
  1.  Emotion Reaction
  2.  Mood
  3.  Idle animation
- Low priority

The FSM is useful multiple behaviours use the same servies as it would let the services know which onces can be active and what behaviours it can output.

### Behaviour Tree
The behaviour tree orchestrates complex behaviours. Only one behaviour is able to run at a time in the current setup.

1. Reactive and Parallel Execution: Multiple tasks (nodes) can be activated in parallel.
2. State Awareness: The behavior tree is aware of the current FSM state and determines the tasks to be executed accordingly.
3. Task Orchestration: The behavior tree decides which tasks are activated or deactivated, depending on the FSM state.

- Node: A fundamental building block that performs actions or checks conditions.
- CompositeNode: Contains logic for orchestrating child nodes (Sequence, Selector, Parallel, etc.).
- DecoratorNode: Modifies the behaviour or result of its child node.
- LeafNode: Performs actual actions or checks and does not have child nodes.
- BehaviourTree: Manages the execution of the tree starting from the root node.

The behavior branches are created before compiling. In the future this could happen dynamically. The reason for creating the branges before compling the code was that we already know what the epected interaction would be and that users would only have alimited number of options for interacting with the robot. In the future if the some users wanted to disable the camera but still be able to talk to the robot then the behaviour tree should be able to do this dynamically.

For each behaviour in the behaviour tree the behaviour will not run unitll all the services that are required for the service to run responds with the active/running status before continuing.

# Within service communication
To reduce the number of publishers and subscribers in the MQTT borker we decided to have within service communication being managed by python queues. This reduced the complexity of the MQTT client and allows for better maintanability, scalability and testability.

The system is not safety critical and the main focus is on reliability and simplicity. Therefore in-memory event queues are used, this is a python standard library. It was chosen as it make testing easier while also providing room for expanding into MQTT messages if the system scalability becomes a priority. Queues are also reliable for use with non-distributed systesm.

Each layer adds updates to the event_queue whenever a relevant state or event change occurs.
Other layers continuously monitor this queue, listening for changes and updating their state if the change is relevant.

allow each layer to inform others of changes reliably and maintain responsiveness, running each layer in its own thread with a shared event queue is a robust and scalable solution. This setup:

- Keeps each layer independent and modular.
- Allows communication and updates in near real-time.
- Avoids the complexity of managing shared variables directly.

This design also makes the system easier to maintain and extend, as each layer’s logic is isolated yet interconnected via the queue.

# Between service communication
To relay information between services such as from the state machine to the other services to turn on or off a messaging boker is used. The broker chosen was MQTT.

The behaviour treen needs to selectively start and stop secific srevices and then notify the finite state machine of the overall behaviour tree status. 
The behaviour treeselectively sends commands to each service to start and top their activity and awaits acknowledgement from the service to confirm their status. Once all requested services are confirmed as running or terminated the behaviour tree publishes a message to inform the fsm.

# State machine control flow
When the system is first turned on all services will be started and stay in the standby state untill they recive a activation command by the behaviour tree.

On first start up all services are in standby state except for the Peripherals service which controls the on/off switch.

1. The on/off switch is always monitored
2. When the FSM switches to active turn on the screen and the task schedule
3. When the FSM switches to sleep turn the screen off but keep the task scheduler running
4. When the FSM switches to off then turn everything off but keep the on/off swtich being monitored

In sleep state the peripheral service (on/off switch) and the task scheduler service should stay active. They can transition the FSM state from sleep to active.

At present only one branch in the behaviour tree is allowed to run at a time. As it the additional complexity of running multiple branches was outside of the scope of this study.

## MQTT Topics
For inter service communication a MQTT broker was used.
List all topics

Add a diagram followed by the list with its data type and use...

List all publishers and subscriber including the message type i.e. comman, fire and follow up, or fire and forget.

This way I can ensure that the topics are complely define

On start up all MQTT service send a message to the behaviour tree notifying it that they are in standby. Services only start when the behaviour tree sends a activation request.

### Messaging Patterns:
1. Request-Response: For direct queries and actions requiring immediate responses.
    - Status updates
    - service commands to turn on different behaviour
2. Fire-and-Forget: For simple, one-way signals with no expected response.
    - Continuous data such as
        - Heartbeat
        - Peripheral signals such as internet connection, internet speed, button presses or sensor updates, camera active, microphone status
        - silence detected
        - Robot configurations
        - Screen settings
        - Messages outgoing/received
        - User events such as button presses
3. Publish-Subscribe: For broadcasting state changes and enabling event-driven behavior.
    - State changes


### Fire and follow up
- State machine start/stop command

### Fire and forget
- System start (on/off switch)
- Service status
- State machine request acknowledgment
- Service priority (Is the service critical or optional, this is used incase a behaviour branch wants to turn of the service)

# User interface
The UI will always turn on in the active state as it triggers the different behaviorus.

The user intermace was built using PyQT 6. This was chosen over a web interface as PyQT allows for development of desktop applications that can be run on windows, linux and Mac OS. The User interface is ran as its own service. This was done to allow for multiple experimental conditions, as we have a condition where there is no robot present and as a result only text is displayed on the screen with tts outputed through a microphe with no robot service enabled.

The application consists of multiple screens that can be toggled throguh by clicking the buttons on the left of the navigation bar. There are 4 screens in total

1. Home - displays dashboard related content and is the default screen
2. Check-in - This screen has a check in button that when clicked startes the check in process. Some testers suggested that they didn't want the robot to constantly be listening and for us we didn't want false positives to start an interaction when none was requested. Due to time constraints the text displayed on the check-in page was in a chat-room format rather than a text messaging format. When check in is started the screen will go into full screen mode to eliminate all distractions and to focus the particiapnt on the check-in process.
3. History - This screen displays all the previous data that was collected of the user, this is present for transparency. In the histroy pate particpants can flag any interaction they that they where conserned about.
4. Profile - This is where the user can choose to customise the robot

The decision to use a screen was used for transparency of the data collect, to provide an additional method of interacting with the robot that extends beond voice dialoge. Additionally, contact information and further information relating to the study can be found on the scree.

Dialoge boxes where used to prompt user to make a decision when one was necessary.

In the deliberate layer I can deal with the button clicks to change page in the UI

# Task scheduler
Unless the system is turned off the Task scheduler will always be on as it is used to trigger a reminder for the particiapnts to perform the behaviour.

The task scheduler is a service that is always running in the background that sends requests to execute timed events to the state machine. i.e. it triggers behaviorus at specific times of the day. This was mainly used for waking the robot up in the morning so that it can provide a reminder to the participant to perform the behaviour. Additionally it can also be used to wake up in the evening to remind the participant to check in.

# Voice assistant
The voice assistant is started when an interaction is initiated. During the interaction the voice assistant follows a dialoge tree and asks questions in a sequence. In some instance the responses to one question will determine the next questions to be asked. The dialoge tree adapts day to day and week to week so that the questions asked are varied and that the participant thinks that the robot is evolving.

Experience sampling questiosn where asked during the study to collect long form responses.

The reponses generated by the robot use pauses and backchanneling and are overlayed with emotional expression.

At the end of the interaction the robot will send the data to ChatGPT to generate a summary of what the particpant said and provides some encouragement to let the participant know that they sould keep going. In this way the particiapnt is aware of what was discussed. 