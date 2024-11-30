# Choce of robot

Technical requirements for a social robot,
For robots to engage in sophisticated social interactions such as face-to-face, it needs:

- Audiovisual processing
- Social signal processing
- Action selection
- Robot navigation
- Motion planning

* If necessary, I will only focus on social signal processing and action selection, possibly audio-visual processing.

* Vector lacks intonation and can use dynamic text to speak or pre-record utterances.

Social interaction capabilities of the vector:

- Head movement
- Eye movement
- Tactile
- Speech
- Gestures/animations
- Sounds
- Body movement

If there’s magic to Vector, it’s not in how advanced its capabilities are. It’s in how it turns those signals into what looks like meaningful behaviour.

# Robot Hardware that will be used

The robot was selected based on its ability to simulate emotions, small size, low cost, and available SDK. However, the technical capabilities of the robot limited the design of social interaction.

I am currently operating a Picoh robot using a Raspberry Pi with an attached touchscreen LCD. This controller is designed for a socially assistive robot, which means that it is not equipped with any physical movement abilities or the ability to interact with the environment. The robot's functions are limited to expressing emotions and conversing with individuals. The following components are used in the setup:

- Vector 2.0,
- Raspberry Pi 5,
- Micro SD card,
- Raspberry Pi camera 3,
- USB microphone,
- 7-inch touchscreen display,
- USB speaker,
- two 5V power supplies,
- Mobile WiFi module,
- Mechanical switch.
- LED indicator for showing when the camera is active

## Sensors

- Microphone
- Touch interface to interact with the user interface
- Camera
- on/off switch
- Real-time clock
- Proximity/sonar sensor to detect someone's presence in the room during reminder time???

## Actuators

- Speaker
- LED matrix
- Servos on robot to turn head
- Serovs on robot lip to display neutral, smile or frown.
