# Final Prototype
We completed our final Software design.

We collected samples for 4 basic gestures that we plan to use in the application we are developing, Twist Left, Twist Right and Flick Up , Flick Down. We have also coded a module for Key stroke sender. This module basically maps all possible key strokes to the programmatic code of the key stroke which will then be passed to the operating system, we developed it as an independent module and added it to our project so that it can be deployed as an API in itself for key stroke sender. For every gesture we collected data by performing the gesture on the Wii mote.

Later we pass this data to **Dynamic Time Warping (DTW)**, a **GRT** classification module, which is a powerful classifier tool. This works efficiently for recognizing gestures that can be defined as a sequence of movements that occur over a varying time.

DTW creates a template series for all the gestures we plan to train and then compares it with the real time signals to find the best possible. It can be considered  as a learning algorithm that can be used to classify any type of a temporal signal or gesture. The best match is found also based on the rejection threshold that enables the algorithm to automatically reject real time values as not a particular trained gesture.

We tested our prototype by printing the recognized gesture and also when the gesture is not recognized. We have also made the **Key sender module** independent of OS, so when there is a keystroke not valid for a particular key stroke, the same will be displayed.


# User Study
Our User study followed **Experimental Design**.
We performed the study on 12 users and asked them to type letters on notepad **using wiimote** and  **without using wiimote**. We noted the time taken ,retries,accuracy.

Following is our analysis based on the user feed back we got from the following Google forms:
https://docs.google.com/a/cs.stonybrook.edu/forms/d/e/1FAIpQLScf61LjTWs-vLrrAcYiVwd4LZ_lQnCciBh6p3wtEDa2zaKwRw/viewform
Following is our feedback and analysis:\

## 1.Independent Variables -
### Ease of Use (Configuration Panel)
One of the independent variable in our system is user interface design  of configuration panel used by users to map actions to gestures.We got the feedback of users about how easily they were able to use the panel and if it was understandable.Below Line graph displays the ratings given by users on the basis of ease of use of the panel-

> **Average Rating - 4/5**

![](https://cloud.githubusercontent.com/assets/7194563/25509682/cb5cc9e4-2b88-11e7-88c2-91ca086e256c.png)
### Ease of Use (Wiimote)
This decision variable value is based on user's feedback on how easy was the gesture recognition system(performing actions with wiimote).

> **Average Rating - 3/5**

![](https://cloud.githubusercontent.com/assets/7194563/25509686/cfdc6c2c-2b88-11e7-9664-5212ef1e91c5.png)

50% of the users rated the system 3 out of 5.
![](https://cloud.githubusercontent.com/assets/7194563/25509689/cfe0605c-2b88-11e7-939d-deaca9fe841e.png)

## 2. Dependent Variables -
Dependent Variables of our system are time taken to perform the task,accuracy,task retries.
### Time Taken-
We noted the time taken by user to perform same task with and without wiimote and below is the graph representing time taken by users in both the cases -

![](https://cloud.githubusercontent.com/assets/7194563/25509688/cfdfc78c-2b88-11e7-9544-96f5496915d1.png)

We observed that there were few cases(3 out of 12) where uses took time to understand how the gesture needs to be performed to get the action done.In these cases time taken by users to perform the task was more than the time taken without wiimote.
> **Important Observation**- Time taken by users without wiimote was dependent on how much distance they were from laptop
> whereas time taken with wiimote was independent of distance (until they are in the bluetooth range)

We also plotted a graph of variance of time taken with and without wiimote -

![](https://cloud.githubusercontent.com/assets/7194563/25509685/cfd6ca2e-2b88-11e7-882d-b607edc8031e.png)

Negative variance (in 3 cases) represent that users took less time performing the task without wiimote compared to with wiimote.

### Accuracy - 
We measured this variable by asking users to perform the gesture minimum 10 times and counted the number of times the gesture was recognized and the task was performed.
> Average Accuracy - 51.7%

![](https://cloud.githubusercontent.com/assets/7194563/25509678/c0dfbec2-2b88-11e7-8aa1-ad6dda77ff15.png)

While user study,we also observed that some gestures were easy to perform by the users and some were difficult as compared to others.
We found this data useful for further extension of our system in future(a system in which users can give his own set of gestures as per his convenience). Also the tasks that needs to be performed frequently can be mapped to easier gestures.

![](https://cloud.githubusercontent.com/assets/7194563/25509687/cfdf5c98-2b88-11e7-8267-63910849f4dd.png)

> Easiest gesture - Flick up

> Most difficult gesture - Twist Left

 
