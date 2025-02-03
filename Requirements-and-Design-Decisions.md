What requirements does the study need to satisfy to be able to complete the task?

- Review the design doc as most of the requirements should be in there

# User Requirements

Utilising the results from our focus groups, we have condensed the analysis of the focus group discussion into a set of design guidelines for robot coaches:

- **Adaptive coaching strategy**: The robot must dynamically adjust its coaching strategies to the individual based on ongoing analysis of client feedback and progress to ensure interventions remain relevant and effective.
- **Professional boundaries**: The robot must maintain a clear distinction between coaching and therapy by avoiding psychological counselling and instead focusing on helping the client to achieve their behaviour change goal.
- **Provide reminders and cues**: The robot must be able to schedule and send timely reminders for daily tasks such as medication intake and exercise, using auditory or visual cues to prompt action.
- **Track progress and provide feedback**: The robot must have capabilities to track the client’s progress against their health goals.
- **Motivate and encourage**: The robot must offer adaptive motivational messages and rewards based on the client’s progress to encourage continuous improvement.
- **Make the process fun and engaging**: The robot should include gamification elements (e.g., scoring, challenges) to make the health routine engaging and fun, increasing a client's adherence to performing their chosen behaviour.
- **Availability and accessibility**: The robot should be accessible to clients and maintain proactive engagement to maximise engagement with the behaviour change intervention.
- **Support for autonomy and personal growth**: The robot must allow clients to set their own health goals and select preferred methods for achieving these goals, thereby supporting their autonomy and promoting personal growth.
- **Ethical data handling**: The robot must ensure that all personal data collected during interactions is securely stored and handled in compliance with legal regulations.

![Final study setup showing how the complete setup with the touchscreen placed behind the robot](https://github.com/msahmed1/SAR_for_habit_formation/blob/master/documentation/final_setup.jpg)
# Choce of robot

Technical requirements for a social robot,
For robots to engage in sophisticated social interactions such as face-to-face, it needs:
- Audiovisual processing
- Social signal processing
- Action selection
- Robot navigation
- Motion planning

* I will only focus on social signal processing and action selection, possibly audio-visual processing.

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
- USB microphone,
- Raspberry Pi Touch display 2
- Raspberry Pi 5V power supplies,
- Mobile WiFi module,
