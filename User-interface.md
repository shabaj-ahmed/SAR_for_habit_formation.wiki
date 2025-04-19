# User interface

A screen-based user interface was included to increase transparency around the data being collected (DR9) and to provide participants with an additional modality for interacting with the robot beyond voice dialogue. The user interface was implemented as a Web App using Flask and consisted of four main pages: Home, Check-In, History, and Settings. Each screen was designed to support a specific function, such as initiating interactions, tracking progress, or adjusting configuration settings. The interface also provided real-time feedback on the robot’s current state and offered users insight into the data being processed.

## Home
displays the participant's implementation intention, along with the time of the next scheduled reminder and the number of days remaining in the study (Figure 1.a). To access other screens, participants could click the “Open” button located at the top left corner, which revealed a menu for navigation (Figure 1.b).

<table>
  <tr>
    <td align="center">
      <img src="https://github.com/shabaj-ahmed/SAR_for_habit_formation/blob/master/documentation/home.png" width="250"/><br>
      <em>Figure 1.a: Home screen.</em>
    </td>
    <td align="center">
      <img src="https://github.com/shabaj-ahmed/SAR_for_habit_formation/blob/master/documentation/menu.png" width="250"/><br>
      <em>Figure 1.b: Menu screen.</em>
    </td>
  </tr>
</table>

| ![A](https://github.com/shabaj-ahmed/SAR_for_habit_formation/blob/master/documentation/home.png) | ![B](https://github.com/shabaj-ahmed/SAR_for_habit_formation/blob/master/documentation/menu.png) |
|:--:|:--:|
| *Figure 1: Home Screen.* | *Figure 1: Menu Screen.* |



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