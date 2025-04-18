This project adopts a microservice architecture, where each service is designed to be stateless, storing its configuration and runtime state in a centralised database. Inter-service communication is handled using the Message Queuing Telemetry Transport (MQTT) protocol, which acts as a lightweight message broker supporting event-driven data exchange.

Figure 1 presents an overview of the system architecture, including all active services and the MQTT topics used for communication. This diagram serves to illustrate how loosely coupled services interact to create a cohesive robot behaviour control system.

<figure>
  <img src="https://github.com/msahmed1/SAR_for_habit_formation/blob/master/documentation/final_setup.jpg" width="300" />
  <figcaption><em>Figure 1: Robot coach prompting a goal.</em></figcaption>
</figure>


The robot's behaviour is governed by a two-layered control system:

1. Reactive Layer – Handles immediate responses to environmental stimuli.
2. Deliberate layer - made up of a Finite State Machine (FSM) to manage primary system states and a Behaviour Tree (BT) to orchestrate complex behaviours

This event-based architecture provides a clear separation between reactive and deliberative actions while ensuring near real-time responsiveness.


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


## Communication

MQTT facilitates service-to-service communication, the messaging patterns used in this project were:

* Request-Response: Wait for a response before proceeding, e.g. service commands.
* Fire and Forget: Send a message without waiting for an acknowledgement, e.g. service heartbeat.

Python queues were used to manage intra-service communication to decouple the communication layer from the main code. Allowing the possibility to update the code in the future. For the event handler, functions were registered with an event_name. Data dispatched to an event_name are processed synchronously (FIFO message processing), leading to predictable performance.

# Conclusion

This hybrid architecture ensures:

* Scalability: Microservice design supports modular expansion.
* Robustness: Stateless services recover seamlessly from failures.
* Transparency: UI and summarised interactions keep participants informed.
* Flexibility: Event-driven messaging allows dynamic, responsive behaviour.
