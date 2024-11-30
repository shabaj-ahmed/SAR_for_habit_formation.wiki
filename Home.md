Welcome to the SAR_for_habit_formation wiki!

This code is for developing a study in which a Socially Assistive Robot (SAR) is used to aid in fostering long-term healthy behaviours. The main focus of this study is to understand how SARs can promote healthy lifestyle choices that can improve both lifespan and health span. My research explores the psychological and behavioural effects of prolonged robot interaction and how SARs can be used to encourage positive behavioural changes. Unlike traditional methods that rely on reflective behavioural change, my research focuses on habitual behaviour modification. The aim is to empower individuals to adopt healthier routines naturally. Through my work, I want to contribute to the development of robots that can coexist with humans and actively support their health and success.

- A modular behaviour system instead of a monolithic - What is this meant to mean

- Aim for behaviour change
  - Form a new habit
- Ecologically appropriate setting
  - Naturalistic environment (In the user's home)
- Each robot might need users to be set up for each user
  - Allow users to customise their robots to their preference
- The user is in charge of identifying how the habit should fit into their routine
- A GUI is designed to facilitate the user's interaction with the robot

This code has been developed to be a modular behaviour control system...

- Software architecture
  - Microservices
  - Reactive
  - Deliberate
  - Hybrid

File structure - Controller - Subsumption architecture - States - States can be made up of multiple behaviours. - Models - How data from API will be stored and used - Services - APIs - Behaviours - An atomic unit of action

# How To use

Current development will be done in the _development branch_ and published on the _main branch_ when it is ready for production.

# Prerequities
This code is written in Python3

# Set up

Create a python enviroment and install the dependencies.

Create environment variable file with azure speech recognition key

## Raspberry pi

Run bash script that has all the set up instructions already in it. If you want to run this project on another device follow the instructions below:

## System Dependencies

RAM - no specific requirments have been identified
Memory - enought to store the SQL files
OS version - anything that supports the libraries, SDK and APIs used.

## Activate python environment
Once you cloned the project in the root directory you will need to create you python virtual environment using:

$ python3 -m venv .venv

You will then need to activate the Python virtual environment from the root directory:
$ source .venv/bin/activate

## Install libraries and dependencies

Runnint the following command may install most of the requird libraries. However, this may not install correctly if there are some dependencies missing.
$ pip3 install -r requirements.txt

Be aware that depending on the operating system being used you may need to install specfic versions of these libraries and their system specific dependencies manually, this may be a tedious process for you.

## Install and activate Mosquitto MQTT broker

Set up the MQTT client so that messages are propagated properly
Start Mosquitto server using the following
Run the MQTT server on local host machine on port 1883.

### Raspberry pi

$ sudo apt install mosquitto mosquitto-clients
$ sudo systemctl enable mosquitto

### MacOS

$ brew install mosquitto
$ brew services start mosquitto

## Load environment variables
