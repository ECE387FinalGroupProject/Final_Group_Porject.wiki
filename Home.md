# Final_Group_Project
## ECE 387 C Runqiu Hu,   Yuhan Hu,   Shuhan Feng,   Fengwei Yu Spring 2018

*  Log
      * At the beginning of April, we purchased components of the smart car, the basic car model with 4 motors and one color sensor. Based on our midterm projects, we have already had ultrasonic sensors and Xbee explorers. After the components shipped, we began connecting them by modes and started typing codes. Yuhan Hu made the part of line following; Fengwei Yu made the part of obstacle avoiding; Shuhan Feng made the part of object following; And Runqiu Hu made the part of wireless controlling. We started doing these things together and we used 2-3 weeks to accomplish them. During the process, one Xbee explorer was broken because of the high temperature, so that we bought another one again. At the same time, we also found that the color sensor could not distinguish the color accurately because the range of distinguishing colors is too large. So, we bought a IR sensor to replace the color sensor. This problem was solved. At the end of April, we began to assemble the smart car. We also met some problems during the process. Based on that we connect left two motors together and right motors together, they could not work efficiently sometimes. The worst problem should be the motors and wheels. They do have really poor contact while we tested them. Luckily, we solved the connection problem by press them tightly at last. Eventually, we assembled the codes and smart car together successfully and we drew the diagram together. We actually work everything together except the module parts. 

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
      * The arduino smart car can drive wirelessly with another Arduino  board
      * Obstacle avoiding
      * Recognize the color and drive following colored line
      * Following the object in a specific distance

*  Circuit
![](https://github.com/ECE387FinalGroupProject/Final_Group_Porject/blob/master/Circuit.png)
*  Design
      1. First Module: Line Following
      * Concept of working of line follower is related to light. When light fall on a white surface it is almost full reflected and in case of black surface light is absorbed. In the Arduino based line follower module, we use IR sensor to detect the light and infrared rays. When infrared rays fall on white surface, it’s reflected back and catched by IR sensor which generates some voltage changes. When IR light falls on a black surface, light is absorbed by the black surface and no rays are reflected back, thus the IR sensor does not receive any light or rays. When the IR sensor is over a dark surface, the Arduino gets 1 as input. When it’s over a light surface, the Arduino gets 0 as input. In this way, to make the vehicle to follow the black line, line follower module senses black line by using sensor and then sends the signals to Arduino, the Arduino drives the motor according to sensor’s output. we write the code follow the table. When both of the right and left IR sensor get a value of 0, the vehicle will go straight. Once the right IR sensor get value of 1, the vehicle will make a right turn. Similar to the right turn, once the left sensor get value of 1, the vehicle will make a left turn. And when both of them get a 1, the vehicle will stop. 
![](https://github.com/ECE387FinalGroupProject/Final_Group_Porject/blob/master/IR%20Sensor.png)
      2. Second Module: Obstacle Avoiding 
      * After choosing the mode of obstacle avoiding, the smart car has two elements to determine the distance. If the obstacle is in between 2 and 15 cm in front of the smart car, it will stop for 2 seconds and turn right for 3 seconds. After it, the car will moving forward for 5 seconds. And it will turn left for 3 seconds and continue moving forward for 5 seconds. Moreover, it will turn left again for 3 seconds and then move forward for 5 second. Finally, it will turn right again for 3 seconds and go back to the original way it came before. By now, the whole process is completed.
      3. Third Module: Object Following
      * As mentioned above, object following part could be also succeed in the second mode, accessed with obstacle avoiding. If the obstacle is in between 15 and 30 cm in front of the smart car, it will stop for 2 seconds to determine whether the obstacle is moving or not, and then it will continuing moving forward.
      4. Fourth Module: Wireless Controlling
      * In this case we apply serial transportation to send the command moving forward, going left or right. Use Xbee USB adapter to connect Xbee chip with computer and download software called XCTU. In the software, user should be able to see Xbee's settings. If you are implementing serial communication, you only need to adjust two chip at the same channel and same pin ID. Then set master chip to "coordinator" and slave chip to "end device"
![](https://github.com/ECE387FinalGroupProject/Final_Group_Porject/blob/master/sender1.png)
xbee sender
![](https://github.com/ECE387FinalGroupProject/Final_Group_Porject/blob/master/receiver1.png)
xbee receiver      
       5. Switch Button
       * The mode select command is in the setup part of the code, which means you have to reset before you change the mode. All three buttons have debounce for it, in case of the mechanical problem of the button.  To achieve debouce, code will detecte each buttom input twice within 50 millisecond and only execute when they both get same value.   

*  Known Issue
      1. In the Ultrasonic sensor module, the chips on that was not very sensitive. Through the testing, the output of distance that the sensor detected was not accurate sometimes. 
      2. In the line following module, there was a delay between the IR sensor detecting the black line and the 
corresponding command motion of the vehicle. 
      3. The 6 volts batteries sometimes may not supply enough power to run the vehicle smoothly. 
*  Future Enhancement 
      * For the line following part, the delay may be decreased by adding a Arduino DC motor controller. In this way, the Arduino will have enough time to respond and drive the motor.
      
*  Conclusion
      * Through this project, we learned a lot of knowledge and have a deeper understanding of different electrical components. Especially with group working, cooperative on writing program code and complete the separate part together. This DIY project definitely is a very helpful skill for us on later learning of embedded system. Due to limited resources,we still developed and achieve these functions all by ourself.
![](https://github.com/ECE387FinalGroupProject/Final_Group_Porject/blob/master/remote%20control.jpg)
remote control
![](https://github.com/ECE387FinalGroupProject/Final_Group_Porject/blob/master/car.jpg)
multi-function car
*  Contribution
![](https://github.com/ECE387FinalGroupProject/Final_Group_Porject/blob/master/Contribution.png)

*  Demo Video
      * [Demo Video](https://www.youtube.com/watch?v=CWKyrE9QDNk&feature=youtu.be)
*  Reference
      *  [Arduino Line Follower Robot Code and Circuit Diagram](circuitdigest.com/microcontroller-projects/line-follower-robot-using-arduino)

      * [Smart Car Sample](https://drive.google.com/file/d/1zNoVOucrQk4em9gctuQxoLENw2msNNga/view?ts=5aebad6a)
      

 