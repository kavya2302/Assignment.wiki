Sensor Connections:

The Wiimote connects to the laptop via bluetooth. The Wii Remote uses a Broadcom Bluetooth chip to wirelessly send a constant stream of position, acceleration, and button-state data to the Wii console. The chip also contains a microprocessor and RAM/ROM memory for managing the Bluetooth interface and converting voltage data from the accelerometers into digitized data.

Data collection:

We performed a basic gesture: Shake Down and recorded the data for the same and used GRT to train the data.

Following is the snapshot of the CSV file:

![csv](https://cloud.githubusercontent.com/assets/7194563/24641219/e9cd94d2-18cb-11e7-9c36-8a6c57b6084b.JPG)

This is our training data set, and we use GRT GUI in order to train our sensor data. 

We used Classification mode, with 2 inputs, and 1 output.

Confusion Matrix
![cm](https://cloud.githubusercontent.com/assets/7194563/24641318/da991d14-18cc-11e7-9464-44fa28860870.JPG)

PCA
![pca](https://cloud.githubusercontent.com/assets/7194563/24641319/da99b2e2-18cc-11e7-9e1a-0f8684938fed.JPG)

Time series Graph
![ts](https://cloud.githubusercontent.com/assets/7194563/24641320/da99dd62-18cc-11e7-9a90-540238b25058.JPG)



