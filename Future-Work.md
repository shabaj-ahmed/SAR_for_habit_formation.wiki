# Unresolved Issues & Workarounds

1. This study uses Google speech-to-text to transcribe audio-to-text. We found that the transcription quality is much better with a cloud service provider than with local speech-to-text recognition. However, this creates a dependence on an internet connection, and the quality of the interaction depends on the internet speed. We have provided each participant with a mobile 4G WiFi router and requested that they put it in line of sight with the robot and a location with a good mobile WiFi reception. In cases where the WiFi connection is poor, it introduces a lot of latency in the interaction.
 
2. The Vector SDK has been deprecated since 2019, requiring patches to maintain its functionality. Additionally, the following issues impact the study:
    1. **Sporadic authentication failure:** The robot occasionally rejects authentication and invalidates the certificate for no known reason. The only workaround is to manually re-authenticate with the robot, which can't be automated without significant effort.
    2.  The Vector library runs as synchronously (blocking code), meaning that each request must be completed before another can begin. As a result, it has been isolated in its own service and, therefore, runs in a separate thread. This limitation prevents combining behaviour such as text-to-speech and animation.
    3.  When a request is made to the robot, it can take up to 30 seconds to be notified that the request has failed to complete or if the robot has lost connection. An automatic retry and reconnect have been implemented, but it can take up to one minute to reconnect and perform the requested behaviour. Additionally, we periodically check the robot connection and display an error dialogue to reconnect to the robot if it loses connection. If the robot fails to reconnect through the dialogue box prompt, we have requested participants to restart the Wi-Fi, robot, and Raspberry Pi and re-attempt the interaction.


# Further improvements


**Enhancing the Robot's Personality & Interactions**

* Introduce character-based interaction styles (e.g., explainer, empathiser, encourager, challenger).
* Allow participants to configure the robot’s personality and behaviour to suit their preferences. (social personalisation-read paper: Back to School – Sustaining Recurring Child-Robot Educational Interactions After a Long Break)
* To improve engagement, personalise responses by integrating a Large Language Model. The robot can summarise the previous interaction before starting the new interaction, and it can close with a reflection of the current interaction.

**Moving Toward a Fully Speech-Based Interaction**

Remove the touch screen and focus on a purely speech-based interaction; the touch screen seems to be too distracting and takes attention away from the robot. The decision to use a touch screen was motivated by the need for transparency and to display the text that the robot said.
* Enhance speech clarity by generating a custom voice and playing the WAV file through the vector SDK.
* For transparency, host a webpage on the Raspberry Pi to allow users to access their interaction data.

**Expand choice of behaviours**

Due to the limited time and resources, we specified that participants should focus on forming an exercise-related behaviour. As an improvement to the study, it is advisable to allow the participants the freedom to choose what behaviour they want to develop.

**Backchanneling and feedback**

Sentiment analysis of the responses to mimic the participant's emotion

**Robot engagement**

The Vector SDK enables face tracking, but this behaviour would block the acceptance of new requests until a face was first found. As a result, it was not implemented. However, video from the vector can be steamed, and steering commands can be sent to maintain eye contact with participants.

**Increasing System Stability & Fault Tolerance**

Docker can be used to restart a service in case it crashes, therefore increasing the fault tolerance. In our case, the system was stable enough to run without needing containerisation.