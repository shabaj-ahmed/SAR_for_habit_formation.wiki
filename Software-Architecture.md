# Microservice Architecture

The codebase is based on a microservice architecture to ensure scalability. To manage the behaviour of the robot a centralised control system that uses state machines to orchestrate behaviour was implemented, ensuring that the robot's behaviour is coherent and appropriate. The benefits of this approach are

* Centralised decision-making: The state machines process data and orchestrate the behaviour of the robot, preventing conflicts.
* Stateless: All service states and configurations are stored in a centralised SQL database, ensuring fault tolerance
* MQTT broker: Between-service communication is through MQTT allowing for modular, scalable, and low-latency communication between services.


## Stateless Services

All services are stateless, and the state is stored in the centralised database. This ensures:

* Resilience: Services can recover from failures without losing critical state.
* Consistency: The robot can resume interactions without losing context.
* Modularity: Independent services can be maintained and updated efficiently.

The database operates as a service and updates states through MQTT topic subscriptions. States are updated upon reboot and in the case of shared states if one service updates the state all services receive the update.


## Centralised Decision-Making Logic

The system follows an event-driven communication model, enabling the robot to process stimuli and state changes dynamically,

This codebase employs an event-driven architecture with a hybrid state machine with:

* Reactive layer using the subsumption architecture for handling critical events like emergency stops with priority-based arbitration.
* Deliberative layer using a Finite State Machine (FSM) to control state activation based on high-level states and a behaviour tree for structured high-level complex behaviour orchestration while maintaining reactivity to new events.

Each state transition implements setup and cleanup actions to manage transitions safely.


### Messaging Interaction Patterns

* Request-Reply: Wait for a response before proceeding.
* Fire and Follow-up: Continue processing while awaiting a response.
* Fire and Forget: Send a message without waiting for an acknowledgement.


### Between-Service Communication

MQTT facilitates service-to-service communication, ensuring:

* Selective activation: Behavior trees start/stop required services.
* Acknowledgement-based state control: Services confirm activation before proceeding.


### Within-Service Communication

To reduce MQTT load, Python queues manage intra-service communication, ensuring:

* Simplicity: Avoids MQTT overhead for internal operations.
* Responsiveness: Real-time event propagation within services.
* Synchronised: FIFO message processing leading to predictable performance


## MQTT Topics

Each topic has a defined data type and use case:

* Command Topics: FSM to service activation commands.
* Status Topics: Service state updates.
* Sensor/event Topics: Continuous peripheral monitoring.


## Messaging Patterns

* Request-Response: Used for status updates and service commands.
* Fire-and-Forget: Used for continuous data like heartbeats.
* Publish-Subscribe: Used for broadcasting state changes.


# Conclusion

This hybrid architecture ensures:

* Scalability: Microservice design supports modular expansion.
* Robustness: Stateless services recover seamlessly from failures.
* Transparency: UI and summarised interactions keep participants informed.
* Flexibility: Event-driven messaging allows dynamic, responsive behaviour.
