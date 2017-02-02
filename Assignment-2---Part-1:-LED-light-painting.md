1. Circuits constructed with one LED and one resistor:
![](https://cloud.githubusercontent.com/assets/7194563/22535517/a72c7a80-e8c9-11e6-9706-0db7a36ebe4e.jpg)
![](https://cloud.githubusercontent.com/assets/7194563/22535514/a72a10ec-e8c9-11e6-8134-d47dc0a7a2d3.jpg)

2. Fritzing Circuit Diagram:
We added 5 LEDs and 5 resistors in parallel to construct the following circuit.

![](https://cloud.githubusercontent.com/assets/7194563/22536693/bfd9378c-e8d1-11e6-9a0e-090a67cc8557.jpg)
![](https://cloud.githubusercontent.com/assets/7194563/22536692/bfd8d17a-e8d1-11e6-9234-18f266927afd.jpg)

Actual Circuit:

![](https://cloud.githubusercontent.com/assets/7194563/22536833/1b253bc6-e8d3-11e6-9bbd-7df1d897eda1.PNG)

Code for Blinking:

void setup() {
  //setting the LED's to OUTPUT mode
  pinMode(LED_1,OUTPUT);
  pinMode(LED_2,OUTPUT);
  pinMode(LED_3,OUTPUT);
  pinMode(LED_4,OUTPUT);
  pinMode(LED_5,OUTPUT); 
}

void loop() {
  // LED 1 to 5 will blink sequentially with a delay of 1 sec
digitalWrite(LED_1, HIGH);
delay(1000);
digitalWrite(LED_1, LOW);
digitalWrite(LED_2, HIGH);
delay(1000);
digitalWrite(LED_2, LOW);
digitalWrite(LED_3, HIGH);
delay(1000);
digitalWrite(LED_3, LOW);
digitalWrite(LED_4, HIGH);
delay(1000);
digitalWrite(LED_4, LOW);
digitalWrite(LED_5, HIGH);
delay(1000);
digitalWrite(LED_5, LOW);

}

3. The circuit we constructed was connected to a 5V source port and we connected a Resistor of value 1k Ohm.
   Hence as per Ohm’s Law R = V/I.
   1000 Ohm = 5V/I.
   I = 5V/1000 Ohm.
   I = 0.005A.
   The current in the circuit is therefore 5 mA.

4. Letters:

   ![](https://cloud.githubusercontent.com/assets/7194563/22535518/a72dee24-e8c9-11e6-8c64-abb5a844ae6d.jpg)
   ![](https://cloud.githubusercontent.com/assets/7194563/22535516/a72a69a2-e8c9-11e6-8182-e00df3d8e2a7.jpg)
   ![](https://cloud.githubusercontent.com/assets/7194563/22535515/a72a3630-e8c9-11e6-9c97-6ca4b78ef47a.jpg)

   LED Painting:

   ![](https://cloud.githubusercontent.com/assets/7194563/22536616/3a9b6338-e8d1-11e6-97f8-9ad0642a89a2.jpg)
   ![](https://cloud.githubusercontent.com/assets/7194563/22536620/3a9c8e2a-e8d1-11e6-9a4e-11816fdff3b4.jpg)
   ![](https://cloud.githubusercontent.com/assets/7194563/22536621/3a9ca360-e8d1-11e6-8a92-b2d7ce5abe80.jpg)
   ![](https://cloud.githubusercontent.com/assets/7194563/22536618/3a9c74bc-e8d1-11e6-949f-df54ea221d89.jpg)
   ![](https://cloud.githubusercontent.com/assets/7194563/22536619/3a9c6d28-e8d1-11e6-862f-3475f3f26379.jpg)
   ![](https://cloud.githubusercontent.com/assets/7194563/22536617/3a9c3c5e-e8d1-11e6-86bb-8c458acd0108.jpg)


   
   


