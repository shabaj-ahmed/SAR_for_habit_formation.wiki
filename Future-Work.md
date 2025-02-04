# Known issues

This study uses Google speech-to-text to transcribe audio-to-text. We found that the transcription quality is much better with a cloud service provider than with local speech-to-text recognition. However, this means that the quality of the Human-Robot Interaction depends on the quality of the internet connection. We have provided each participant with a mobile 4G WiFi router and requested that they put it in line with the robot and a location with a good mobile WiFi reception. In cases where the WiFi connection is poor, it introduces a lot of latency in the interaction.
The following are known issues that have not been resolved. The only workaround we have implemented is to reboot the Pi until the program operates as intended.
1. On the Raspberry Pi, the microphone sometimes disables itself. This is a stochastic error that could be caused by an incorrect driver or microphone configuration. The issue occurs during the check-in process when PyAudio requests audio from the microphone.
 
The Vector SDK has been deprecated since 2019, and patched to the library had to be implemented. However, there are limitations that had to be worked around. For example, some sensors, such as the directional microphone, are not accessible. Additionally, the following issues have been identified that are limiting the potential of the study:
1. The robot sporadically rejects authentication and invalidates the certificate. There is no known reason for this. The only workaround is to manually re-authenticate with the robot, which can't be automated without significant effort.
2.  The Vector library runs as blocking code; i.e., until a request is fulfilled, the program will be held up. Therefore, it has been isolated in its own thread and request-response messaging has been implemented in MQTT. Additionally, commands are executed sequentially.
3.  If the robot loses connection, it can take half a minute to identify and attempt a reconnect. This interferes with the user interaction, but little can be done to resolve it. Automatic reconnection has been implemented, but as you can imagine, this entire process can take around a minute. One way of reducing the impact of this is to implement feedback on the user interface, notifying the user that the robot is taking a long time to respond. We implemented an error dialogue to reconnect to the robot if it loses connection. Otherwise, we have requested participants to restart the Wi-Fi, robot, and Raspberry Pi and re-attempt the interaction.


# Further improvements

- Character designs for the vector, such as explainer, empathise, encourager, challenger, … and personalisation of the responses it gives by prompting an LLM to follow a decision tree dialogue. The participant should be able to configure the robot according to their preferences.
    * Create a story character around the participant (social personalisation-read paper: Back to School – Sustaining Recurring Child-Robot Educational Interactions After a Long Break)
- Remove the touch screen and put all the focus on the robot; the touch screen seems to be too distracting and takes away from the robot. If the robot had clearer speech utterance, then the need for a touch screen would be significantly reduced.
    - If I had to do this again I would host a webpage from the Raspberry Pi that the user can gain access to to see the data that the robot has about them. Otherwise, I would convert this to a purely speech-based interaction.

Allow participants the freedom to choose what behaviours to form…
* For participant recruitment I may need to do an activity for them to identify what behaviour they would like to change.
    * Bubble task → setting guided goals

Sentiment analysis of the responses to mimic the participant

Face recognition was taking too long to process onboard the vector. However, video from the vector can be transmitted back to the Raspberry Pi. It may be useful to do face recognition on board the Raspberry Pi and manoeuvre the robot to face the participant.

To further increase engagement, the robot can summarise the previous interaction before starting the new interaction, and it can close with a reflection of the current interaction. i.e. remember the conversation history.

Generate more unique voices for the vector robot... van play WAV files so can pregenerate audio to be played through the vector.

Docker can be used to restart a service in case it crashes, therefore increasing the fault tolerance. In our case, the system was stable enough to run without needing to be containerised.