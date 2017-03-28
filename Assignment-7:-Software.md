Sensor/Hardware Interaction:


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

QVector3D Accelerometer::getOrientation() {
  return QVector3D(_orient->pitch, _orient->roll, _orient->yaw);
  // TODO: There are raw variants, too
}

QVector3D Accelerometer::getGravity() {
  return QVector3D(_gforce->x, _gforce->y, _gforce->z);
}

QVector3D Accelerometer::getGravityRaw() {
  return QVector3D(_accel->x, _accel->y, _accel->z);
}

The readings of orientation, gravity of the wiimote can be used to identify the gestures.

Affordances:

Affordances of Wiimote-


1. It is a rectangular light weight remote(one-handed remote controlled device).So its affordance is holding in one hand and providing grip to users.

2. It is a wireless remote so it can be rotated in space without any restriction so this is the affordance we are using for our gesture recognition, for change in it’s orientation we can map an action.

3. Wiimote includes accelerometer that senses acceleration along 3 axes, which is an affordance through which we will be able to record the values when user moved his hand.

4. It can connect with laptops using Bluetooth wireless link. This affordance will be utilized to transfer sensor values from wiimote to laptop to perform appropriate action.

Affordances of laptop-


1. Bluetooth adaptor to connect to wiimote.

2. Affordance of laptop that an application can be installed with simple menu to configure wiimote actions. 
 
Affordances of application-


A desktop application(Configuration menu) created for the user to manually map gestures to actions for different applications.


1. Creating an application will let user open the configuration menu. We are utilizing here the affordance of simple desktop application that can be opened through laptop.


2. QT Quick UI forms provide options to add buttons, dropdown, texts. This will be added in the UI form of our application  to create a simple configuration menu.


3. Affordance of dropdown to store multiple values so each user can give different actions for single gesture making it customizable according to user requirements. 


4. Buttons in the applications will let the user save and activate the gestures for actions they selected.


5. Affordance of user to use the application and map the gestures to the action desired.

Signifiers:


1. Status of the Wii remote sensors.


2. The action executed when the gesture is done.


3. Application Name or Icon that will indicate that it’s a wiimote configuration menu.


4. Texts or icon used for each gesture so that user can understand the motion of wiimote and map the action accordingly.


5. “OK” button to indicate user that clicking on this button activates the actions mapped.


In this iteration of the software design we have designed how the UI would look like and the worked on getting the readings of the sensors in the Wiimote. We hope this is a good start to the software design of our project. In the next iteration we will be working on the UI design and formulating gestures using the Wiimote. We also plan to extend gesture mapping to multiple applications. We can provide tabs for different applications and let the user configure gesture to action mapping for each.

UI Design decisions and considerations:
* Buttons and labels divided into columns to be visually appealing and easy to read. The dropdowns have arrows and clearly indicate that they are meant to be clicked on to reveal a full list of options.
* Sufficient spacing between each row
* We plan to have some sort of animation demonstrating gestures. It's hard to accurately describe gestures using just text. Visualizations help describe exactly what the user has to do to perform gestures.
* Tabs at the top, divided by application, for navigation. This also allows the user to only focus on what they care about. They don't want to read through the options for all the apps; just what they want.
