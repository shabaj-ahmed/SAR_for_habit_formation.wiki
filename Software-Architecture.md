# Microservice Architecture

A microservice architecture ensures scalability, resilience, and modular management of robot behaviours.
I have used a centralised control system that uses state machines to orchestrate behaviour, ensuring that the robot's behaviour is coherent and appropriate.

* Decentralised data processing: Services independently process data while the FSM orchestrates service activation.
* Centralised decision-making: The FSM ensures coherence in robot behaviour, preventing conflicts.
* Distributed state management: All service states and configurations are stored in a centralized SQL database.
* MQTT for message exchange ensures modular, scalable, and low-latency communication between services.


## Control Flow

The software architecture employs a hybrid state machine with:

* A reactive layer using the subsumption architecture for immediate event handling.
* A deliberative layer using a finite state machine (FSM) and a behaviour tree for structured high-level behaviour management.Stateless Services

Services remain stateless, retrieving necessary state information from the central database upon restart. This ensures:

* Resilience: Services can recover from failures without losing critical state.
* Consistency: The robot can resume interactions without losing context.
* Modularity: Independent services can be maintained and updated efficiently.

The database operates as a service and updates variables through topic subscriptions. Transient data is stored separately from permanent study data for analysis.


## Centralised Decision-Making Logic

The FSM controls service activation while behaviour trees orchestrate tasks.

Three-Layer Architecture

1. Reactive Layer: Immediate response to critical events.
2. Finite State Machine: Determines active services based on the robot's overall state.
3. Behaviour Tree: Executes specific planned behaviours dynamically.

Each state implements setup and cleanup actions to manage transitions safely.


### Reactive Layer (Subsumption Architecture)

Handles critical events like emergency stops with priority-based arbitration.

* Behaviour Layers: Each layer processes sensor input and generates an output.
* Arbitrator: Determines which layer has control based on priority.

### Deliberative Layer (FSM & Behavior Tree)

The FSM manages high-level states, ensuring appropriate service activation.

#### Finite State Machine (FSM)

* State Management: Controls when services activate/deactivate.
* Hierarchical Control: Ensures service execution aligns with robot state.


#### Behavior Tree (BT)

* Orchestrates complex behaviours while maintaining reactivity.
* Manages task sequences dynamically.
* Pre-compiled branches ensure expected interactions.


## Event-Driven Architecture

The system follows an event-driven communication model, enabling the robot to process stimuli and state changes dynamically, with three primary message types:

1. Commands: Immediate requests sent from the FSM to services.
2. Replies: Status updates from services to the FSM.
3. Events: Sensor-generated notifications for state changes.


### Messaging Interaction Patterns

* Request-Reply: Wait for a response before proceeding.
* Fire and Follow-up: Continue processing while awaiting a response.
* Fire and Forget: Send a message without waiting for an acknowledgement.


### Event Notification Design Pattern

* Services are notified of state changes and start processing accordingly.
* Event batching allows multiple messages to be processed together for efficiency.


### Between-Service Communication

MQTT facilitates service-to-service communication, ensuring:

* Selective activation: Behavior trees start/stop required services.
* Acknowledgement-based state control: Services confirm activation before proceeding.


## Within-Service Communication

To reduce MQTT load, Python queues manage intra-service communication, ensuring:

* Simplicity: Avoids MQTT overhead for internal operations.
* Scalability: Can be extended with MQTT if needed.
* Responsiveness: Real-time event propagation within services.


## Between-Service Communication

MQTT facilitates service-to-service communication, ensuring:

* Selective activation: Behavior trees start/stop required services.
* Acknowledgement-based state control: Services confirm activation before proceeding.


## MQTT Topics

Each topic has a defined data type and use case:

* Command Topics: FSM to service activation commands.
* Status Topics: Service state updates.
* Sensor Topics: Continuous peripheral monitoring.


## Messaging Patterns

* Request-Response: Used for status updates and service commands.
* Fire-and-Forget: Used for continuous data like heartbeats.
* Publish-Subscribe: Used for broadcasting state changes.


# Conclusion

This hybrid architecture ensures:

* Scalability: Microservice design supports modular expansion.
* Robustness: Stateless services recover seamlessly from failures.
* Transparency: UI and summarized interactions keep participants informed.
* Flexibility: Event-driven messaging allows dynamic, responsive behaviour.
