# Uuser interface

The decision to use a screen was used for transparency of the data collected, and to provide an additional method of interacting with the robot that extends beyond voice dialogue. There are a total of 4 web pages in this user interface. The purpose of the user interface is to provide feedback on what the robot is currently doing and to trigger user events, transparency on what data the robot is processing and edit configurations. The user interface was a Web App written in Flask

## Home

The home screen displays the implementation intention, i.e., the behaviour the participants want to reinforce, the time of the next reminder, and the days remaining.

![Print screen of the home screen layout](https://github.com/msahmed1/SAR_for_habit_formation/blob/master/documentation/home.png)

To see the menu and select a new page, the participants click ‘Open’ on the top left of the screen.

![Print screen showing the menu with the four screen options](https://github.com/msahmed1/SAR_for_habit_formation/blob/master/documentation/menu.png)


## Check-In

To start a check in a user must first navigate to the check-in page, to start a check-in, press they must press green “Start Check-In” button. This screen will display the text dialogue similar to a chat window on messaging applications. Allowing participants to see what questions were previously asked and what responses were given. Once the check in is completed the participant has the option to save or re-do the check-in process, is no button is pressed 20 seconds after a check-in is completed it will automatically save the response.

![Print screen of the check-in page before the check-in has started](https://github.com/msahmed1/SAR_for_habit_formation/blob/master/documentation/check_in.png)


## History

The history page tracks the days the participant last checked in.

![Print screen of the history page showing the dates of the previous checkin](https://github.com/msahmed1/SAR_for_habit_formation/blob/master/documentation/history.png)

## Settings

There are options for changing some of the robot’s configurations in the settings page

![Print screen showing the settings page](https://github.com/msahmed1/SAR_for_habit_formation/blob/master/documentation/settings_1.png)


# Error handlening

Since this is a long-term study, it was important to be able to handle and manage errors appropriately.

- Error screen: This is displayed in case of a fatal error and it shows the error message being displayed