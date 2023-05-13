This ECE484 Kids Toy project is for the project of making a speedometer for a skateboard/longboard. The main goal is to add two wheel encoders either magnetic or light admitting. One wheel in  the front and back will have an encoder on it that will both communicate with an Arduino. The Arduino will then output information to an LCD that is embedded into the skateboard. If there is extra time adding a system for whether or not any of the wheels are airborne. 

Inspired by: https://www.instructables.com/Arduino-Skateboard-Speedometer/


Parts: 
Magnetic Contact Switch (x2)
Magnets (x2)
Relay Switch (x2)
Arduino
LCD
Battery
Longboard

Goal: 
Using the Magnetic sensor and relay switch, create a magnetic wheel encoder for the front left wheel and the back right wheel of the long board. 
Using the input from the relay switch goes into pins 2 and 3 to use the interrupt pins. 
Attaching to interrupt to create a continuous wheel encoder to get better updating then polling. 
By averaging the rate at each encoder updates using the Arduino clock, can use the fact that each update is a full wheel rotation. 
Each wheel: 75mm diameter
1 rotation = 0.075/2 ^2 * pi
1 rotation / time = speed. 

By averaging the two wheels encoders, we can determine the actual speed. 
For added bonus by adding features to check how far off the two calculated speeds are, we can tell if one of the wheels is off the ground if there is a sudden high change of difference between the two calculated speeds. 

Progress:
Parts Ordered [X]
Parts Tested  [X]
Parts Working [ ]
Code Working  [ ]


Parts came in not working as expected. 
Overloaded the relay switch and burned it out. No time to get a new one
