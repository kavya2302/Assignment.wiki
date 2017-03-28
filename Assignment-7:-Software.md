#Sensor/Hardware Interaction:
The hardware we are using is the Wii Remote, the sensors in it are:
Accelerometer
Gyroscope
Infrared sensor 
The Wii Remote has the ability to sense acceleration along three axes through the use of an ADXL330 accelerometer.
Wii Remote senses light from the console's Sensor Bar.
The additional Wii Motion plus uses a Tuning fork Gyroscope.
We use the Wiiuse library in Qt creator in order to interact with the sensors and get feedback.

In the first iteration of our software design, we created a basic UI design to get an idea of what we have in mind for this project.

The initial UI

![design](https://cloud.githubusercontent.com/assets/7194563/24383110/056bf51a-1329-11e7-8c18-b964cbd1c856.JPG)

Notice how the gestures have been mapped to different actions given.

![design1](https://cloud.githubusercontent.com/assets/7194563/24383111/056e8546-1329-11e7-8443-75a80394e7fb.JPG)

Once the user clicks OK the mapping will be done by the underlying software, after which the gesture will be able to perform the corresponding action.

Following is a code snippet as to how this can be done:



Affordances:
Control your laptop through gestures using the Wii remote.
The gestures and the corresponding actions are configurable by the user.

Signifiers:
Status of the Wii remote sensors.
The action executed when the gesture is done.