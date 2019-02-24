# Lab 5: Microcontrollers
# By: Spencer Givan, Ashley Bergman, and Jordan Mckinney

# Summary
During this lab our main goal was to learn the basics of using microcontrollers. We used Arduino as our microcontroller because it is very popular and has excellent documentation. The main objective was really just to explore the basic uses and functions of Arduino.

# Materials
Breadboard, Arduino, laptop, connection wires, potentiometers, resistors, LEDs, button/switch

# Assembly Procedure

Our main tasks are as follows,
 - Design a circuit such that the voltage output is proportional to the light intensity. 
 - Read the output using the Arduino.
 - Detect difference in lighting intensity using Arduino.

1. The image below is from where we ran the program "Blink" from the basics tab, and downloaded it to the Arduino.

![img_3457](https://user-images.githubusercontent.com/46691767/53179397-9c5fe000-35c1-11e9-89ae-d429904bc0f5.jpg)

2. Then we set up the appropriate circuit for AnalogReadSerial and ran the program on the Arduino. 

![img_3459](https://user-images.githubusercontent.com/46691767/53179449-b39ecd80-35c1-11e9-91e3-377ff6467443.jpg)

3. The image below is when we set up the switch circuit, and ran the basic program DigitalReadSerial. 

![img_3463](https://user-images.githubusercontent.com/46691767/53179469-bc8f9f00-35c1-11e9-8e4c-754eb4e75d89.jpg)

4. The following image is where we modified DigitalReadSerial to control an LED.

![img_3467](https://user-images.githubusercontent.com/46691767/53179510-d16c3280-35c1-11e9-8dde-37fb85bd9b1d.jpg)

5. The follwoing image is where we set up AnalogInOutSerial and ran it.

![img_3468](https://user-images.githubusercontent.com/46691767/53179549-e2b53f00-35c1-11e9-9b79-9a8a8bbb55e0.jpg)

# Test Equipment

The only test equipment we used was the arduino coding program and the circuits themselves to see if they were running properly.

# Test Procedure
1. Blink 
* This program on Arduino uses the setup function and the loop function. The setup function runs once you press reset or power the board. The loop function runs over and over again forever. 

![blink](https://user-images.githubusercontent.com/46691767/53178441-dc25c800-35bf-11e9-9706-b5d3f7951cf8.jpg)

2. Analog Read Serial 
* This reads an analog input on pin 0, and then prints the result to the serial monitor. The center pin of a potentiometer is attached to pin A0 and the outside pins are attached to 5V and ground. 
* We then modified the program to display volts on the serial output instead of A/D counts by multiplying by 5.00 and dividing by 1023.00. 
* We changed the program to read A1 instead of A0 by moving the potentiometer. Then we changed the program to read A1 and A0 by creating a new sensorValue and used analogRead.
* This program on Arduino uses the setup routine, the loop routine, and the float routine. 

![potentiometers](https://user-images.githubusercontent.com/46691767/53178449-e1831280-35bf-11e9-91eb-26c548c15c0f.jpg)

3. Digital Read Serial 
* The pushbutton was attached to digital pin 2 and had to be given a name in Arduino.
* This program in Arduino uses the setup routine and the loop routine. 

![push button](https://user-images.githubusercontent.com/46691767/53178421-d29c6000-35bf-11e9-8537-639eb2a368e7.jpg)

4. Digital Read Serial with an LED 
* The code was modified to control an LED. We used an if, else statement so when the button was pressed the LED turned on but was off when not being pressed. 

![led button](https://user-images.githubusercontent.com/46691767/53178465-e6e05d00-35bf-11e9-9e5d-1557c575e65f.jpg)

5. Analog In Out Serial 
* This program on Arduino incorporated a potentiometer with an LED, so as the values changed the light got gradually brighter or dimmer. 

![potentiometer and led](https://user-images.githubusercontent.com/46691767/53178480-ecd63e00-35bf-11e9-806b-f5a2b88c52c2.jpg)

# Results

The results that we obtained were actually exactly what we desired. The LED would blink on/off when the arduino code told it to for step one. For the analog read serial our values stayed in between zero to five volts (from the serial output), and for the digital read serial, our two values added up to five volts. We were pleased with how smoothly this lab has gone.

# Discussion
So, now that we have seen the basic circuitry for each procedure, we can now explore the coding portion of each Arduino unit. For the blink set up (Code #1), the code runs through a loop. "pinMode" tells us what Pin to send a portion of the code to, and whether we want to make it an output or an input. So for this example, we have it going to pin 13 and being an output. We then can say that our output levels will be HIGH or LOW, meaning to send high or low voltage through the circuit. SO in this circuit we send a HIGH voltage to pin 3, making the LED light turn on. Then there is a 1 second delay (or 1000ms) and it turns the HIGH voltage to LOW voltage, making the LED turn off. Then, it runs through the loop after completing the HIGH to LOW, and starts from the beginning, making the light "blink" with HIGH voltage to LOW voltage repeatedly with a one second delay.