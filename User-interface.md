# Uuser interface
- To provide feedback on the robot's state
- For transparency, the UI will explicitly show all the data that is stored about the user
- The user interface was a Web App written in Flask


# Screens

There are a total of 4 screens in this user interface.


## Home

The home screen displays your implementation intention, i.e., the behaviour you want to reinforce, the time of your next reminder, and the days remaining.

![Print screen of the home screen layout](https://github.com/msahmed1/SAR_for_habit_formation/blob/master/documentation/home.png)

To see the menu and select a new page, you need to click ‘Open’ on the top left.

![Print screen showing the menu with the four screen options](https://github.com/msahmed1/SAR_for_habit_formation/blob/master/documentation/menu.png)


## Check-In

Check-in: This is triggered by the keyword or by pressing the button. This screen will display the test dialogue similar to a chat window. Users can confirm their requests before sending it to the robot or they can delete a request and try again. They can also keep track of what the robot previously said. They can also save the dialogue they had with the robot, with a message about why they want to save this dialogue e.g. for when the robot provides inappropriate responses...

From here, if you want to start your check-in, you can click ‘Check-In’ in the menu, and you should be taken to the page below.

Text is displayed in a chatroom-style

To start a check-in, press the green “Start Check-In” button.

![Print screen of the check-in page before the check-in has started](https://github.com/msahmed1/SAR_for_habit_formation/blob/master/documentation/check_in.png)


## History

The history page tracks the days you last check-in.

![Print screen of the history page showing the dates of the previous checkin](https://github.com/msahmed1/SAR_for_habit_formation/blob/master/documentation/history.png)

## Settings

There are options for changing some of the robot’s configurations in the settings page

Settings: This screen has the different customisation options for the robot
- Personality: encourager, challenger and empathises
- Feedback: a high, med and login-situ study with users

![Print screen showing the settings page](https://github.com/msahmed1/SAR_for_habit_formation/blob/master/documentation/settings_1.png)


# Dialogue messages

- Error screen: This is displayed in case of a fatal error and it shows the error message being displayed