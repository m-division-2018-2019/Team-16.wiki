## Problem Definition

Design a gesture controlled machine which is compact and stable while carrying a payload, is time efficient and performs the required number of to and fro motions in required time. The payload to be carried out by the machine, should weigh less than 100g.  The machine should weigh less than 1.5 kilograms and it should work for a span of 1 hour continuously. Machine should not expose any parts except for the locomotives and the payload carrier and it should not have sharp edges for the locomotives and should cost less than Rs.5000/- in making and it should be built within 2 months. The machine should be controlled by mobile gestures and should carry the payload to the desired destination. It should detect and stop if a human is on it's way .And should alert (i.e glow LED's) if any other obstacle.

### Functional  structure(write detailed system subfunctions for each use case)
|sl.no|user case|subfunctions list|
|----------------|-----------------------|------------------------|
|1.|Guiding|Accepting the command through mobile gestures|
| | |Perform the given instructions|
|2.|Picking |Pick the object|
| | |Maintain the stability with the object|
| | |Hold the object firmly|
|3.|Placing|Place the object as per the instructions|
| | |bring the object to the destination|
|4.|Detecting|Sense the obstacle|
| | |Alert if the obstacle is found|
| | |Stop the machine|
            
## List of inputs and outputs of the robot

|Input|Output|
|------------|-------------|
|Power supply i.e Battery (Energy)|Mechanical Movements (Energy)|
|Mobile Gestures (Data)||
|Information about the surroundings (Data)|Safety alerts (Data)|
|Object to be moved (Material)|Moved Object (Material)|

## Black Box
![](https://github.com/m-division-2018-2019/Team-16/blob/master/girhub.jpg?raw=true)


## Glass Box
![](https://github.com/m-division-2018-2019/Team-16/blob/master/glassbox.jpg?raw=true)

## Function Chart
![](https://github.com/m-division-2018-2019/Team-16/blob/master/func_chart.jpg?raw=true)


## Morphological Chart
|**Picking Mechanism**|Electro-magnets|Gear|Rack an pinion||
|---------------------|----------------|-------------|------------|----------|
|**Movement Mechanism**|Chain mechanism|Wheel axles|Linkage mechansim|Pulley chain mechanism|
|**Gestures**|Using mobile|RF module for hand gestures|Using voice|||
## Identified subsystems
|sl.no|subsystems|
|-----------|--------------|
|1.|Picking unit|
|2.|Placing unit|
|3.|Detecting unit|
|4.|Controlling unit|
## Interaction details
|           |              |
|------------------------|------------------------------------|
| Material interaction|Every solid parts supporting other subsystem with partial rigidity.|
| Energy interaction|The power source supply from external source(i.e Battery) to initiate the other subsystems.|
| Data interaction|Transmission of signals from one subsystem to another.|

## Interaction details between subsystems
| | |Controlling unit|Placing unit|Detecting unit|
|--|-----|-----------|------------|------------|
|Picking unit|Material|No|Yes|No|
|  |Energy|No |Yes |No |
| |Data|Yes |No |Yes |

Explanation:Picking of an object is carried out by gripper which picks object and hold firmly until it reach desired destination gripper is a combination of mechanical linkage and electrical motor it is installed with sensor to detect object and to carry out open and close function supported by spur gears.Thus the gripper interacts with placing and controlling unit in the form of material and energy i.e object to be moved and power supply and mechanical energy. And with detecting unit as data by providing the obstacles whereabouts.

| | |Controlling unit|Picking unit|Detecting unit|
|--|-----|-----------|------------|------------|
|Placing unit|Material|No |Yes |No |
|  |Energy|No |Yes |No |
| |Data|Yes |No |Yes |


Explanation:Placing unit basically includes three parts, the first part include base which supports the whole base assembly. And links are connected to the base by means of screws and two servo motors are fixed at the base which helps in rotating it through desired angle. And the second part includes linkage 1 which is connected from base to linkage 2 to other end. And the third part includes linkage 2 is connected to the gripper and the movement of link is controlled by dc motor and the main part base is driven by the 4 dc motors with the help of ardiuno mega 2560 which help in reaching the desired destination to place the object.Here 

| | |Controlling unit|Picking unit|Placing unit|
|--|-----|-----------|------------|------------|
|Detecting unit|Material|No |No |No |
|  |Energy|No |No |No |
| |Data|Yes |Yes |Yes |

Explanation:Detecting unit uses the IR sensor which is installed near the gripper when the object 
comes in the range of sensor and sends signal to perform the functions like open or close and simultaneously the LEDs present near the gripper is turned on and beep sound is given out which acts as a notification .

| | |Picking unit|Placing unit|Detecting unit|
|--|-----|-----------|------------|------------|
|Controlling unit|Material|No |No |No |
|  |Energy|No |No |No |
| |Data|Yes |Yes |Yes |
Explanation: Controlling unit consists of the arduino board and sensors. Here the entire movement of the robot is controlled. With mobile gestures this system controls all other systems of the robot. Thus this system interacts with all other systems only in terms of data.