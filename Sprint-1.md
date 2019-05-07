# Picking and Placing System

## Bill of Materials
|Sl.no.|Part Name|Material with which part is made up of|Description about part|Quantity required|Fabrication Process if needed|
|--|---------------|---------------------|-------------------------------------|-------|---------------------|
|1.|Micro controller|Arduino Mega 2560|Controls the machine|1|-|
|2.|Bread board|Plastic and copper|Used for connections|1|-|
|3.|Micro Sevro motor|Copper,polyethylene and stainless steel|5gm-cm, 180*|1|-|
|4.|Grippers|Plastic|Grips the object|2|Cutting and bending to attach to the motors|
|5.|Jumper wires|Plastic,copper and tin plated wires|Connecting wires|8|-|
|6.|Spur Gear|Plastic|Transmit power between parallel shafts|2|Attached to the motor|
|7.|Rack|Plastic|Facilitate the movement of the gripper.|1|Attach with the gripper|

## Circuit Diagram
![](https://github.com/m-division-2018-2019/Team-16/blob/master/gripper_circuit.jpg?raw=true)




## Flow Chart
![](https://github.com/m-division-2018-2019/Team-16/blob/master/gripperflow.jpg?raw=true)




## CAD
![](https://github.com/m-division-2018-2019/Team-16/blob/master/grip.jpg?raw=true)

## Functionality test report
The picking and placing unit contains gripper mainly designed for the picking of the objects like cube boxes , rectangular shaped boxes etc.The  design is made in such way that servo motors is used to control this system before grabbing the objects gripper is in its original position as we come closer to the object  to pick, servo is set to zero degree such that it widens and ready to grab the object and again in order to hold the object the servo is set to 180 degree such that it hold the object firmly and all this functionality of the gripper is being controlled by gesture using Bluetooth module and MIT app 