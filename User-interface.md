Why do I need a user interface?

- To provide feedback of the robot state
- For transparency, the UI will explicitly show all the data that is stored about the user

# Libraries

- pyQT 6

# Screens

- Home/Dashboard: this screen displays basic information e.g. habit streak, leaderboard and notifications
- Customisation: This screen has the different customisation options for the robot
  - Personality: encourager, challenger and empathises
  - Feedback: high, med and login-situ study with users
- Profile: This is the users personal data e.g. their Name, timers for the habit, the name of the habit, implementation intention...
- Contact: How the user can contact me
- Live data stream: This is the live feed of all the data from the robot e.g. the camera and mic and the other sensor data... not sure if it is needed. I can also show all the data that is being stored about the user and their interaction with the robot. This is for transparency so that the user knows exactly what all the data we have about them
- Survey: This will be active when a survey has started or when the user decides to fill in a habit tracker survey
- Start Interaction: This is triggered by the key word or by pressing the button. This screen will display the test dialogue similar to a chat window. Users can confirm their requests before sending it to the robot or they can delete a request and try again. They can also keep track of what the robot previously said. They can also save their dialog they had with the robot, with a message about why they want to save this dialogue e.g for when the robot provides inappropriate responses...

- Warning screen: This is a hidden screen incase the user tries to do something they should not do
- Error screen: This is displayed incase of a fatal error and it shows the error message being displayed

Display the conversion history
* Text is displayed as a chatroom style

- Check in page
    - For when the robot is interacting with the participant
    - For when I want to ask questions to record survey responses