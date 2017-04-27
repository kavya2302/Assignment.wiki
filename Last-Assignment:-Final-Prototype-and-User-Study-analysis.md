We completed our final Software design.
We collected samples for 4 basic gestures that we plan to use in the application we are developing, Twist Left, Twist Right and Flick Up , Flick Down. We have also coded a module for Key stroke sender. This module basically maps all possible key strokes to the programmatic code of the key stroke which will then be passed to the operating system, we developed it as an independent module and added it to our project so that it can be deployed as an API in itself for key stroke sender. For every gesture we collected data by performing the gesture on the Wii mote. Later we pass this data to Dynamic Time Warping (DTW), a GRT classification module, which is a powerful classifier tool. This works efficiently for recognizing gestures that can be defined as a sequence of movements that occur over a varying time.
DTW creates a template series for all the gestures we plan to train and then compares it with the real time signals to find the best possible. It can be considered  as a learning algorithm that can be used to classify any type of a temporal signal or gesture. The best match is found also based on the rejection threshold that enables the algorithm to automatically reject real time values as not a particular trained gesture.
We tested our prototype by printing the recognized gesture and also when the gesture is not recognized. We have also made the Key sender module independent of OS, so when there is a keystroke not valid for a particular key stroke, the same will be displayed.

We performed the user study and following is our analysis based on the user feed back we got from the following Google forms:
https://docs.google.com/a/cs.stonybrook.edu/forms/d/e/1FAIpQLScf61LjTWs-vLrrAcYiVwd4LZ_lQnCciBh6p3wtEDa2zaKwRw/viewform

Following is our feedback and analysis:


