*  Circuit with one sensor(Force Sensitive resistor) and one LED
   ![](https://cloud.githubusercontent.com/assets/7194563/22613825/962aa4d8-ea49-11e6-9506-2f7fe8c4c1f6.JPG)
*  Datasheet
   ![](https://cloud.githubusercontent.com/assets/7194563/22615819/5e43b344-ea6b-11e6-9a4f-46c81d119c6d.JPG)
   Graph (Force Vs Voltage)
   ![](https://cloud.githubusercontent.com/assets/7194563/22615846/82422536-ea6c-11e6-864d-6fedac8a3268.jpg)
   
   Voltage and Resistance - observed from circuit readings in the Serial monitor
   Current was calculated using Ohm's Law V/I = R
   Then Conductance is calculated by taking inverse of Resistance
   If conductance is less than 1000, Force = Conductance/80 Newtons
   Else, Force = (Conductance - 1000)/30 Newtons

   We varied the pressure on the FSR and we were able to vary the Analog Voltage from 0 to 1000, there by ranging the LED brightness to totally off to the maximum brightness possible. 

We were able to observe Volatage range - 0 to 4887 mV and Force range 0.004 to 110 N.

----------------------------------------------------------------------------------
int fsrAnalogPin = 0; 
int LEDpin = 11;     
int fsrAnalogReading;     
int LEDbrightness;
 
void setup(void) {
  Serial.begin(9600);   
  pinMode(LEDpin, OUTPUT);
}
 
void loop(void) {
  fsrAnalogReading = analogRead(fsrAnalogPin);
  Serial.println(fsrReading); 
  LEDbrightness = map(fsrReading, 0, 1023, 0, 255);  
  analogWrite(LEDpin, LEDbrightness);
}

-------------------------------------------------------------------------------------
 
int fsrAnalogPin = 0;     
int fsrAnalogReading;     
int fsrVoltage;     
long fsrResistance;  
long fsrConductance; 
long fsrForce;      
void setup(void) {
  Serial.begin(9600);   
  }
 
void loop(void) {
  fsrAnalogReading = analogRead(fsrAnalogPin);  
  fsrVoltage = map(fsrAnalogReading, 0, 1023, 0, 5000);
  Serial.println(fsrVoltage);  
 
         
    fsrResistance = 5000 - fsrVoltage;    
    fsrResistance *= 10000;               // The voltage = Vcc * R / (R + FSR) where R = 10K and Vcc = 5V
                                           // so FSR = ((Vcc - V) * R) / V   
    fsrResistance /= fsrVoltage;
    Serial.print("resistance= ");
    Serial.println(fsrResistance);
 
    fsrConductance = 1000000;           
    fsrConductance /= fsrResistance;
    Serial.print("Conductance: ");
    Serial.println(fsrConductance);
 
    if (fsrConductance <= 1000) {
      fsrForce = fsrConductance / 80;
      Serial.print("Force in Newtons: ");
      Serial.println(fsrForce);      
    } else {
      fsrForce = fsrConductance - 1000;
      fsrForce /= 30;
      Serial.print("Force in Newtons: ");
      Serial.println(fsrForce);            
    }
}
----------------------------------------------------------------------------------------------

* Fritzing Diagram

![](https://cloud.githubusercontent.com/assets/7194563/22656393/3d49d2fc-ec61-11e6-9336-9840a071a736.jpg)
![](https://cloud.githubusercontent.com/assets/7194563/22656394/3d49e242-ec61-11e6-8772-620fc64f5cf5.jpg)

* RC Filtering
Low pass filter circuit was created with 0.0001mF capacitor
![](https://cloud.githubusercontent.com/assets/7194563/22661901/129efa64-ec75-11e6-99c4-57304b51b1a6.JPG)
RC time value decreases with resistance value, so as and when the pressure applied on FSR increases the RC time varies from 30000 to 4
Cut-off frequency
 = 1/(2*PI*RC)
 = 1/(2*PI*4)
 = 0.0398 Hz




