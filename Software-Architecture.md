# Libraries

- MQTT
- ProtoBuff
  ToDo: find the version number
  Why am I using these libraries?

## Control flow

Event driven architecture

This code is built using a microservice architecture to ensure scalability. To make each service as stateless as possible, all service states and configurations are stored in a centralised database and loaded upon request. MQTT is used as the message broker to exchange messages, commands, and images between the services.

I have used a centralised control system that uses state machines to orchestrate behaviour, ensuring that the robot's behaviour is coherent and appropriate. The robot's behaviour is divided into three layers:

1. High-level finite state machine (FSM),
2. Behaviour tree for planned actions,
3. Reactive layer for responding to environmental stimuli.
   This architecture provides a clear separation between reactive and deliberative actions while ensuring real-time responsiveness.

Centralised data processing through state machines is used, meaning that all data and signals first pass through the state machines before being processed by any service. This approach has several benefits, including:

- Centralised Decision Making: The state machines act as central points for decision-making, ensuring that the robot's state is always considered before any action is taken.
- Simplified Debugging and Maintenance: With all decisions passing through a known point, tracking issues and understanding behaviour becomes more manageable.
- Consistency in Behaviour: Ensures that the robot's actions are always consistent with its current state, as defined by the state machines.

However, this approach may introduce latency since the state machines must process every piece of data before any action is taken. Nevertheless, we chose a centralised approach for decision-making over a direct-to-service innovation since this system is not time-sensitive or safety-critical, and latency can be tolerated. If timing and safety were critical, the microservices could bypass the state machine and communicate directly.

# Centralised decision-making logic

The robot's services are controlled by a centralised controller, which uses a hybrid architecture that includes a reactive and deliberate layer. The reactive layer is based on the subsumption design architecture, while the deliberate layer uses a finite state machine and a behaviour tree to handle complex hierarchical or stateful behaviours. Both architectures work in together to provide a flexible and capable control system.

1. The reactive layer responds immediately to critical conditions and can influence the high-level finite state machine to manage the overall state of the robot.
2. The high-level finite state machine determines which behaviours should be active or inactive based on the robot's overarching state and signals from the reactive layer.
3. Behaviour trees execute specific behaviours and operate under the high-level state of the finite state machine.

This architecture ensures the ability to perform concurrent, complex behaviours while providing a clear, high-level state representation. It also ensures that safety and reactive behaviours are executed promptly. This structured approach facilitates manageability, scalability, and safety in the robot.

In this centralised approach, microservices only interact with the state machine, while edge services can interact with the sensors and actuators.

![High level state machine diagram](https://github.com/msahmed1/SAR_for_habit_formation/blob/development/documentation/state_machine_architecture_diagram_V1.png)

## Reactive Layer (Subsumption Architecture)

The reactive layer uses a Subsumption Architecture how is it that can implement this?

The subsumption architecture allows for a layering of behaviors where each layer represents a level of behavioral complexity and can suppress or inhibit the layers below it.

- **Behavior**: Each behavior represents a layer in the architecture and has access to sensory input and can produce an output.
- **Arbitrator**: Decides which behavior's output is allowed to control the robot by determining which layer should have control.

The subsumption architecture is used for reactive control in robotics because it allows the robot to respond promptly to environmental stimuli. It consists of layers of behaviour, where each layer can subsume the functionality of the layers below it.

Subsumption Architecture Structure:

- Behaviour: Individual behaviour classes that define a specific action or reaction of the robot.
- Arbitrator: A class that decides which behaviour gets control of the robot at any given time.
- Controller: A class that coordinates the execution of behaviours based on the decisions of the arbitrator.

## Deliberative Layer (Finite State Machine or Behaviour Tree)

The deliberative layer is designed to manage complex, hierarchical, and stateful behaviours in a more structured manner.

### Finite State Machine

- State: Each state class represents a condition or stage in the robot's behaviour.
- Transition: Each transition class represents a shift from one state to another, typically triggered by some event or condition.
- StateMachine: The state machine class manages states and transitions, ensuring that transitions occur at the appropriate times and that the system's overall state is managed effectively.

### Behaviour Tree

- Node: A fundamental building block that performs actions or checks conditions.
- CompositeNode: Contains logic for orchestrating child nodes (Sequence, Selector, Parallel, etc.).
- DecoratorNode: Modifies the behaviour or result of its child node.
- LeafNode: Performs actual actions or checks and does not have child nodes.
- BehaviourTree: Manages the execution of the tree starting from the root node.
