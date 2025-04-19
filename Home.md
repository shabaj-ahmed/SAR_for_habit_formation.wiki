This repository contains the codebase for a study investigating how a Socially Assistive Robot (SAR) can foster long-term healthy behaviours. The primary focus is to explore how SARs can promote healthy lifestyle choices that improve both lifespan and healthspan. This research examines the psychological and behavioural effects of interacting with a SAR for three weeks and how SARs can encourage positive behaviour changes through habit formation.

This is the first attempt at an ecologically valid long-term interaction with a robot for behaviour change. The codebase has been developed as part of a PhD research project, with a focus on designing a reliable and scalable system that enables coaching through decision-tree-driven dialogues.


## Project Overview

This project aims to contribute to the development of robot coaches that can coexist with humans and actively support their health and well-being. The study is structured around:
- A daily check-in that is based on motivational interviewing principles and uses decision tree driven dialogue.
- A microservice architecture that ensures scalability and modularity.
- A state-driven control system using finite state machines (FSM) and behaviour trees.


## Interaction design

During the three-week study, participants interact with the SAR twice daily:
- Morning Reminder: The robot provides a brief motivational prompt based on the participant’s implementation intention.
- Evening Check-In: A 3–5 minute structured dialogue based on motivational interviewing principles to track progress, address challenges, and encourage reflection. A decision tree controls the conversational flow, adapting questions based on responses.


## Branches

- **Development** branch – Active development takes place here.
- **Master** branch – Stable releases and beta versions are published here.

For the final implementation, a Bash script automates code updates by pulling the latest version from the repository, enabling a continuous deployment setup.

# Table of Contents

### [Requirements and Design Decisions](https://github.com/msahmed1/SAR_for_habit_formation/wiki/Requirements-and-Design-Decisions)


### [Installation and Setup](https://github.com/msahmed1/SAR_for_habit_formation/wiki/Installation-and-Setup)


### [User Manuel](https://github.com/msahmed1/SAR_for_habit_formation/wiki/User-Manual-‐-given-to-participants)


### [User Interface](https://github.com/msahmed1/SAR_for_habit_formation/wiki/User-interface)


### [Software Architecture](https://github.com/msahmed1/SAR_for_habit_formation/wiki/Software-Architecture)


### [Understanding the Codebase](https://github.com/msahmed1/SAR_for_habit_formation/wiki/Understanding-the-Codebase)


### [Future Work](https://github.com/msahmed1/SAR_for_habit_formation/wiki/Future-Work)


# License

This project is licensed under the MIT License.


# Contact

If you have questions or need assistance, feel free to reach out.