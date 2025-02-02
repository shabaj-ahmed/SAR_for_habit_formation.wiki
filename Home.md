# SAR for Habit Formation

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


# System Architecture

This project follows a microservice architecture where each service operates statelessly by storing configurations and states in a centralised database. MQTT is used as a message broker to handle inter-service communication.

The robot's behavior is governed by a three-layered control system:
1. High-Level Finite State Machine (FSM) – Manages primary system states.
2. Behavior Tree (BT) – Orchestrates complex behaviours.
3. Reactive Layer – Handles immediate responses to environmental stimuli.

This architecture provides a clear separation between reactive and deliberative actions while ensuring near real-time responsiveness.


## Advantages of This Approach

- Centralised Decision Making: The state machines act as central points for decision-making, ensuring that the robot's state is always considered before any action is taken.
- Simplified Debugging and Maintenance: With all decisions passing through a known point, tracking issues and understanding behaviour becomes more manageable.
- Consistency in Behaviour: Ensures predictable and logical interactions.

Note: This approach introduces some latency due to centralised processing. However, since this study is not time-sensitive or safety-critical, minor latency is acceptable.


# Installation and set up

The following are instructions on how to replicate our study. If you would like to collaborate or need help setting up your own system please get in contact with me.


## Hardware used

- Digital Dream Labs Vector 2.0,
- Raspberry Pi 5 8 GB,
- Micro SD card with Debian Bookworm installed,
- USB microphone,
- Raspberry Pi touch display 2,
- 5V power supplies,
- TP-Link M7350 4G LTE Mobile Wi-Fi Router with pre-paid data only SIM

All devices were powered by the Raspberry Pi's USB ports


## Prerequisites

Before running the project, ensure you have:
- Debian Bookworm installed on your Raspberry Pi 5.
- Ensure that the [Vector robot authentication](#authenticate-the-vector-robot) certificate is located in the ~/.anki_vector directory and the sdk_config.ini is configured correctly.
- Create a .env file in the /configuration directory using the example.env as a template
- This project uses Google Cloud for Speech-to-Text (STT) recognition. We found its accuracy to be much better than local STT. To use this project as it is you will need to sign up for Google Cloud and create a project with speech-to-text. Retrieve the JSON API key and create the directory ~/.google-cloud to store it in. Add the file path to the Google API key to .env file.
- Add the remaining hardware configuration properties to the .env file


## Run Installation Script

The setup process is automated using a Bash script.
1. Ensure Correct File Path
set up the project in the following location:

```
~/Documents/hri_study
```

Or you will have to modify the bash script

2. clone the repository here using
Open a terminal and navigate to the hri_study directory and clone this repository

```
$ cd ~/Documents/hri_study
$ git clone https://github.com/msahmed1/SAR_for_habit_formation.git
```

3. Run the setup script
Before running the bash.sh ensure that the [prerequisites](#prerequisites) have are satisfied. Following this, navigate to the project root directory and make bash.sh executable before running it:

```
$ cd ~/Documents/hri_study/SAR_for_habit_formation
$ chmod +x bash.sh
$ ./bash.sh
```

This script will:
- Pull the latest code from the repository (continuous deployment).
- Install and start the Mosquitto MQTT broker
- Create a Python virtual environment
- Install the required packages and dependencies
- Update the Vector SDK Library by updating the Protobuf files and parching broken code
- Launch all services

If successful a chromium window should open in full-screen


# Authenticate the vector robot

To connect a Vector robot using the Python SDK you need to have the same authentication certificate as the Vecot for it to accept your request. If this program is being run in the same computer Wire Pod has been installed then no other changes need to be made. Otherwise, you will need to copy the configuration file that was generated into the /home/.anki_vector/ file.

The following steps have been used to authenticate a vector robot on a Raspberry Pi 5 running Debian version: 12 (bookworm). Ensure you have a WiFi network with internet access that allows devices on the same network to communicate with each other. A university Eduroam network will not work for this. You will then need to install and set up [Wire Pod](https://github.com/kercre123/wire-pod?tab=readme-ov-file), an open-source server for activating the vector robot. For ease of setup here are the distilled instructions:

1. Install and start WirePod
Open the terminal on the Pi and run the following:

```
cd ~
git clone https://github.com/kercre123/wire-pod --depth=1
cd ~/wire-pod
sudo STT=vosk ./setup.sh
sudo ./chipper/start.sh
```

Once it has completed installing, in the terminal you should see something similar to:

```
Initializing variables
SDK info path: /home/kerigan/.anki_vector/
API config JSON created
Initiating vosk voice processor with language 
Loading plugins
Wire-pod is not setup. Use the webserver at port 8080 to set up wire-pod.
Starting webserver at port 8080 (http://localhost:8080)
Starting SDK app
Starting server at port 80 for connCheck
Configuration page: http://192.168.1.221:8080
```

Open a browser and head to the **Configuration page**. In the example above this is http://192.168.1.221:8080.

2. Update the Vector firmware and Activate it

Press and hold the Vecrots power button for 15 seconds until you see a white LED and then release. Now open an incognito browser and head to https://wpsetup.keriganc.com/

Follow the instructions on the webpage to connect to the vector, you may have to attempt the connection a few times before it works.

Once the vector has updated you will be presented with an **Activate** button, ensure that WirePod is still running before clicking it.

Once the vector is activated you can close WirePod.

3. Update the .env file

Copy the serial number, located underneath the Vector Robot into the .evn file.


# Authenticate the vector robot

To connect a Vector robot using the Python SDK you need to have the same authentication certificate as the Vecot for it to accept your request. If this program is being run in the same computer Wire Pod has been installed then no other changes need to be made. Otherwise, you will need to copy the configuration file that was generated into the /home/.anki_vector/ file.

The following steps have been used to authenticate a vector robot on a Raspberry Pi 5 running Debian version: 12 (bookworm). Ensure you have a WiFi network with internet access that allows devices on the same network to communicate with each other. A university Eduroam network will not work for this. You will then need to install and set up [Wire Pod](https://github.com/kercre123/wire-pod?tab=readme-ov-file), an open-source server for activating the vector robot. For ease of setup here are the distilled instructions:

1. Install and start WirePod
Open the terminal on the Pi and run the following:

```
cd ~
git clone https://github.com/kercre123/wire-pod --depth=1
cd ~/wire-pod
sudo STT=vosk ./setup.sh
sudo ./chipper/start.sh
```

Once it has completed installing, in the terminal you should see something similar to:

```
Initializing variables
SDK info path: /home/kerigan/.anki_vector/
API config JSON created
Initiating vosk voice processor with language 
Loading plugins
Wire-pod is not setup. Use the webserver at port 8080 to set up wire-pod.
Starting webserver at port 8080 (http://localhost:8080)
Starting SDK app
Starting server at port 80 for connCheck
Configuration page: http://192.168.1.221:8080
```

Open a browser and head to the **Configuration page**. In the example above this is http://192.168.1.221:8080.

2. Update the Vector firmware and Activate it

Press and hold the Vecrots power button for 15 seconds until you see a white LED and then release. Now open an incognito browser and head to https://wpsetup.keriganc.com/

Follow the instructions on the webpage to connect to the vector, you may have to attempt the connection a few times before it works.

Once the vector has updated you will be presented with an **Activate** button, ensure that WirePod is still running before clicking it.

Once the vector is activated you can close WirePod.

3. Update the .env file

Copy the serial number, located underneath the Vector Robot into the .evn file.


## Install libraries and dependencies

Runnint the following command may install most of the requird libraries. However, this may not install correctly if there are some dependencies missing.
$ pip3 install -r requirements.txt

Be aware that depending on the operating system being used you may need to install specfic versions of these libraries and their system specific dependencies manually, this may be a tedious process for you.

## Install google cloud speech
Careate a google cloud account and in your project add the speech to text service. In the service generate a JSON credentials file and export the path GOOGLE_APPLICATION_CREDENTIALS.

## Updating proto buff for vector library
Unfortunately the installation of the vector SDK is not strate forward. The vactor library user on proto buff version 3.19.0 however many of the other libraries in this project uses a newer version 5.29.0 of proto buf. As a result, the andki_vector library needs to be udated with the proto files generated with the latest version of proto buff to allow it wo work with other modern libraries.

On a mac, this was done by downloading protobuf using brew, then downloading the vector sdk source files from github. Navigating to the anki_vector/messaging folder and then using the terminal command bellow to generate the new py2 files. Be aware I had to download the googleapis source code from github as the command below needed it to generate the .proto files.

$ `protoc --proto_path=/path/to/vector-python-sdk-master \
       --proto_path=/path/to/googleapis \
       --python_out=/path/to/vector-python-sdk-master/anki_vector/messaging/newproto_files \
       /path/to/vector-python-sdk-master/anki_vector/messaging/alexa.proto \
       /path/to/vector-python-sdk-master/anki_vector/messaging/behavior.proto \
       /path/to/vector-python-sdk-master/anki_vector/messaging/cube.proto \
       /path/to/vector-python-sdk-master/anki_vector/messaging/extensions.proto \
       /path/to/vector-python-sdk-master/anki_vector/messaging/external_interface.proto \
       /path/to/vector-python-sdk-master/anki_vector/messaging/messages.proto \
       /path/to/vector-python-sdk-master/anki_vector/messaging/nav_map.proto \
       /path/to/vector-python-sdk-master/anki_vector/messaging/response_status.proto \
       /path/to/vector-python-sdk-master/anki_vector/messaging/settings.proto \
       /path/to/vector-python-sdk-master/anki_vector/messaging/shared.proto`

I then copied all these files into the anki_vector/messages folder in the site-packages of the python environment I am running the project in.

If you get an error from the library that one of the imports is not installed but it is. Then most likey you have a missing dependency. Create a python project with the imports that are creating the error and run it. This should help identify the missing dependencies.

Additionally I have had to make a lot of small patches in the anki_vector library to get it to work on mac and then again to get it to work on the raspberry pi.

### Patches

For example, loop argument is being passed to asyncio.Event() in the anki_vector/events.py and anki_vector/connection.py file. You will need to remove the loop parameter from both files.
And to run the flask app example in the vector SDK I had to modify the anki_vector SDK code to use the newer textbbox method instead of textsize


## Install system dependencies

Some system dependencies may need to be installed manually. For example to pip install pyaudio you need to first instally the portaudio19-dev system package using

$ sudo apt-get install partaudio19-dev

# final set up step
For this study we used the raspberry pi  touch display 2. In your case you will have to change the part to the brightness file to allow the screen to be dimmed.

Additionally, you will have to ensure that the USB microphone is connected. Type the following in the terminal:

$ arecord -l

This will list all the input devices, for example

card 3: Device [USB PnP Sound Device], device 0: USB Audio [USB Audio]

In the speech recognition service you will have to replece the input device index with the the card it is connected to, in the example above the input device index is 3.


# Auto start script

We tried a few different methods to automatically start the program on the raspberry pi. The most reliable was to use use _systemd_ with a delay to ensure the desktop enviroment is ready before the scrip runs. This is to ensure that the browser launches on start-up which will only happen after the desktop enviroment has finished loading.

1. Create a systemd service file
```
sudo nano /etc/systemd/system/autostart_script.service
```

2. Add the following configuration
```
[Unit]
Description=Run Custom Startup Script After Desktop Loads
After=multi-user.target network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStartPre=/bin/sleep 2
ExecStart=/bin/bash -l /home/pi/hri_study/SAR_for_habit_formation/bash.sh
User=pi
WorkingDirectory=/home/pi
Environment="DISPLAY=:0"
Restart=always
StandardOutput=append:/home/pi/logs/systemd_autostart.log
StandardError=append:/home/pi/logs/systemd_autostart.log

[Install]
WantedBy=multi-user.target
```
This will run the bash.sh 2 seconds after the desktop enviroment has loaded

3. Create a log directory to store the output
```
mkdir -p /home/pi/logs/
```

4. Apply changes and reboot
```
sudo systemctl daemon-reload
sudo systemctl enable autostart_script.service
sudo reboot
```


# License

This project is licensed under the MIT License.


# Contact

If you have questions or need assistance, feel free to reach out.