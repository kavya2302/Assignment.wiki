Progress in Software part:

In order to start with the Gesture recognition using the Wiimote, we started developing a Recorder Application that records all the reading when the gesture is performed. To clearly identify the time interval in which the gesture is performed, we allow gestures to be recorded only when the "A" button is pressed and held. So the gesture performed from the point in time where the button was pressed until the point in time the button is released, will be recorded. These readings will be recorded in a file with raw data. The training data will be then added to the classifier which will be used to test our samples of the gestures.
We are currently using the Wiiuse library for recording and displaying the position and other corresponding readings of the wiimote connected to the laptop via bluetooth, however this library has no modules that can be used for recording data or Machine Learning.
There is a library called WiiC, which does contain such modules but it does not support Windows, also it is not the most suited one for the objectives of this project.
Hence we are now in the process of developing the Recorder Application and parallely we are also working on triggering key strokes programatically from Qt Creator.  
We are yet to learn how dynamically implement Machine learning and train the sample data recorded.

Following are some initial set of tasks that can be used to study the User Experience: 

1.Task-1
 
Switch to previous window
Conventional method (Windows) - 1.Search for the opened windows in task bar and click on it.This might involve user effort in identifying the icon and the following mouse clicks. 
Alternatively Alt+tab can be used to switch to the previous window.User will have to access the keyboard and the mouse to perform this action.

Using Wiirdo-
User just needs to hold the wiimote in his hand press A button and move in left direction to switch to previous window.(That seems to be easy and comfortable)

2.Task 2

Lock my device -
Conventional method(Windows) - Shortcut key - Windows + L.

Using Wiirdo - 
Swing the Wiimote down pressing button A and your device gets locked.


3.Task 3-

Open a new instance of the active application.
Conventional method -Shortcut key - Ctrl + N(windows)
Using Wiirdo-
Move the wiimote up and a new instance would be created for the active application.

4.Task-4 

Select all the content in active application
Conventional Method - Ctrl +A 
Using Wiirdo -
Move the wiimote right and everything in the active window will get selected.

It doesn't take much effort in pressing the shortcut keys but comparing it to just swinging the wiimote in air, the latter seems to be easier and more comfortable for the user.

Why to remember shortcuts if simple hand motions does the work for you! :P 

In order to measure the quality of this application, we plan to use the following methods for the purpose of comparison to the conventional method.

The time taken to perform the actions using Wiirdo vs the time taken by the conventional method. Also the user doesn't have to be physically present in front of the laptop to perform the task.

Ease of use can be determined how any random user and use this. We plan to provide gif for the gestures so that the user can refer to get a clear idea.

The configuration of the application in the user's system should not take too much effort.