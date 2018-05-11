# Final_Group_Project
## ECE 387 C Runqiu Hu   Yuhan Hu   Shuhan Feng   Fengwei Yu Spring 2018

*  Introduction

      * This design is a multiple functional car based on Arduino Mega. The robot car has four modes. First mode allows you to drive it wirelessly from another Arduino board. The wireless environment based on  Xbee chip with the Xbee explorer shield. Second is the auto obstacles avoiding mode which drives the car continuously forward and avoids obstacles by stopping and drive away.It will use the ultrasonic sensor. The third mode can recognize the black line  and keep moving  follow the line on the floor. In this mode, a IR sensor is required to sense the color. The last mode, the robot car  will follow the object in front of it. 

*  Component 
      * 4 wheels smart car with motors
      * Arduino Mega board
      * Xbee chip with its shield
      * Ultrasonic sensor
      * IR sensor
      * Wires, breadboard, resistors, button, battery
*  Capability
*  Circuit
![](https://github.com/ECE387FinalGroupProject/Final_Group_Porject/blob/master/Circuit.png)
*  Design
      1. First Module: Line Following
      * Concept of working of line follower is related to light. When light fall on a white surface it is almost full reflected and in case of black surface light is absorbed. In the Arduino based line follower module, we use IR sensor to detect the light and infrared rays. When infrared rays fall on white surface, it’s reflected back and catched by IR sensor which generates some voltage changes. When IR light falls on a black surface, light is absorbed by the black surface and no rays are reflected back, thus the IR sensor does not receive any light or rays. When the IR sensor is over a dark surface, the Arduino gets 1 as input. When it’s over a light surface, the Arduino gets 0 as input. In this way, to make the vehicle to follow the black line, line follower module senses black line by using sensor and then sends the signals to Arduino, the Arduino drives the motor according to sensor’s output. we write the code follow the table. When both of the right and left IR sensor get a value of 0, the vehicle will go straight. Once the right IR sensor get value of 1, the vehicle will make a right turn. Similar to the right turn, once the left sensor get value of 1, the vehicle will make a left turn. And when both of them get a 1, the vehicle will stop. 
![](https://github.com/ECE387FinalGroupProject/Final_Group_Porject/blob/master/IR%20Sensor.png)
      2. Second Module: Obstacle Avoiding 
      3. Third Module: Object Following
      4. Fourth Module: Wireless Controlling
*  Known Issue
      1. In the Ultrasonic sensor module, the chips on that was not very sensitive. Through the testing, the output of distance that the sensor detected was not accurate sometimes. 
      2. In the line following module, there was a delay between the IR sensor detecting the black line and the 
corresponding command motion of the vehicle. 
      3. The 6 volts batteries sometimes may not supply enough power to run the vehicle smoothly. 
*  Future Enhancement 
      * For the line following part, the delay may be decreased by adding a Arduino DC motor controller. In this way, the Arduino will have enough time to respond and drive the motor.
      
*  Conclusion

 