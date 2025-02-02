This project follows a microservice architecture where each service operates statelessly by storing configurations and states in a centralised database. MQTT is used as a message broker to handle inter-service communication.

The robot's behaviour is governed by a three-layered control system:
1. High-Level Finite State Machine (FSM) – Manages primary system states.
2. Behavior Tree (BT) – Orchestrates complex behaviours.
3. Reactive Layer – Handles immediate responses to environmental stimuli.

This architecture provides a clear separation between reactive and deliberative actions while ensuring near real-time responsiveness.


## Advantages of This Approach

- Centralised Decision Making: The state machines act as central points for decision-making, ensuring that the robot's state is always considered before any action is taken, preventing conflicts.
- Simplified Debugging and Maintenance: With all decisions passing through a known point, tracking issues and understanding behaviour becomes more manageable.
- Consistency in Behaviour: Ensures predictable and logical interactions.
- Stateless: All service states and configurations are stored in a centralised SQL database, ensuring fault tolerance


Note: This approach introduces some latency due to centralised processing. However, since this study is not time-sensitive or safety-critical, minor latency is acceptable.


## Stateless Services

All services are stateless, and the state is stored in the centralised database. This ensures:

* Resilience: Services can recover from failures without losing critical state.
* Consistency: The robot can resume interactions without losing context.
* Modularity: Independent services can be maintained and updated efficiently.

The database operates as a service and updates states through MQTT topic subscriptions. States are updated upon reboot and in the case of shared states if one service updates the state all services receive the update.


## Centralised Decision-Making Logic

The system follows an event-driven communication model, enabling the robot to process stimuli and state changes dynamically, To manage the behaviour of the robot a centralised control system that uses a hybrid state machine to orchestrate behaviour was implemented, ensuring that the robot's behaviour is coherent and appropriate. The two layers of the hybrid state machine are:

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
