# Need statement
Design a gesture controlled robot which is compact, stable while carring the payload, is time efficient and performs the required number of to and fro motion in the give time and is affordable. 
# Gesture controlled robot
This is a smart robot which can efficiently move on the surface and can carry so amount of load with it.
## Existing Solutions
1. Accelerometer Based Hand Gesture Controlled Robot using Arduino
![](https://circuitdigest.com/sites/default/files/projectimage_mic/Gesture-Controlled-Robot.jpg)

Robots are playing an important role in automation across all the sectors like construction, military, medical, manufacturing, etc. After making some basic robots like line follower robot, computer controlled robot, etc, we have developed this accelerometer based gesture controlled robot by using arduino uno. In this project we have used hand motion to drive the robot. For this purpose we have used accelerometer which works on acceleration.

 Required Components

1. Hand gesture controlled car using Arduino

2. DC Motors

3. Accelerometer

4. HT12D

5. HT12E

6. RF Pair

7. Motor Driver L293D

8. 9 Volt Battery

9. Battery Connector

10. USB cable

11. Robot Chasis

### Working
Gesture controlled robot moves according to hand movement as we place transmitter in our hand. When we tilt hand in front side, robot start to moving forward and continues moving forward until next command is given.

When we tilt hand in backward side, robot change its state and start moving in backwards direction until other command is given.

When we tilt it in left side Robot get turn left till next command.

When we tilt hand in right side robot turned to right.

And for stopping robot we keeps hand in stable.

https://circuitdigest.com/microcontroller-projects/accelerometer-based-hand-gesture-controlled-robot-using-arduino

2.HAND GESTURE CONTROLLED PICK AND PLACE ROBOT

Our project is designed using 8051 family micro-controller, accelerometer sensor, gyroscope sensor and L293D motor driver, 12V geared liner motors, high torque robotic arm, etc. In this project, we design a hand gesture moment and it will be recognized by accelerometer and gyro sensors attached to the hand. The hand gesture signals received by the robot. The received signal is analyzed for pre-defined commands & the respective actions are performed like picking object, placing, movement of the robot etc.
Our project can be further extended by introducing sensors/wireless sensor network to manipulate multi-functional objectives which can be developed. We can also introduce web-hosting for online monitoring instead of RF communication which is much more efficient & we can also implement GPS, GSM communication modules for artificial intelligence operations for distant communication & communication. We can also provide data-logging to eliminate the errors in the complex operations of this pick & place robot module.

![](https://cdn.instructables.com/FDB/8V6C/HYE5Y0LQ/FDB8V6CHYE5Y0LQ.LARGE.jpg?auto=webp&width=933)

# Components Requried
|Component|Image|Function|Links|
|------------------|---------------------|----------------------|-----------------------------------|
|Accelerometer|![](https://www.elprocus.com/wp-content/uploads/2015/10/Accelerometer.jpg)|An accelerometer is a one type of sensor and it gives an analog data while moving in the direction of X, Y and Z. These directions depend on the type of sensor.This sensor consists of arrow directions, if we tilt the sensor in one direction, then the data at the particular pin will change in the form of analog. The accelerometer consists of six pins.|https://www.livescience.com/40102-accelerometers.html|
|DC motors|![](https://camo.githubusercontent.com/f6ca5b53345fef8e539af1a9242b1379ff251be2/68747470733a2f2f342e696d696d672e636f6d2f64617461342f4c572f51442f4d592d3132353035332f64632d6d6f746f722d353030783530302e6a7067)|Working principle of a DC motor. A motor is an electrical machine which converts electrical energy into mechanical energy. The principle of working of a DC motor is that "whenever a current carrying conductor is placed in a magnetic field, it experiences a mechanical force".|https://www.electricaleasy.com/2014/01/basic-working-of-dc-motor.html|
|MPU6050|![](https://www.electronicshub.org/wp-content/uploads/2015/12/Hand-Gesture-Controlled-Robot-Image-12.jpg)|MPU 6050 sensor works on the principle of MEMS (micro electro mechanically system) technology. Basically, this sensor module is a six DOF (degree of freedom) or six axis sensor module therefore it has six outputs. From these six outputs values, three are come form gyroscope and three are come from accelerometer.|http://microcontrollerslab.com/mpu6050-sensor-module/|
|HT-12E|![](https://gadgetronicx.com/wp-content/uploads/2013/12/HT12E-pin-diagram-configuration.jpg)|The communication between transmitter and receiver is using RF modules:. A 434 MHz transmitter and receiver pair are used in this project.It is an encoder IC that converts the 4-bit parallel data into serial data in order to transmit over RF link.HT-12E is an encoder IC that is often associated with RF Transmitter module. It converts the 12-bit parallel data to serial data. The 12-bit data is divided into address and data bits. A0 to A7 (Pin 1 to Pin8) are the address bits and they are used for secure transmission of the data. These pins can be either left open or connected to ground (Vss). In this circuit, Pin 1 to Pin 9 (A0 – A7 and Vss) of HT-12E are connected to ground.|https://electrosome.com/ht12e-encoder-ic-remote-control-systems/|
|HT-12D|![](https://www.engineersgarage.com/sites/default/files/HT12D_1.jpg)|It is a decoder IC that converts the serial data received by the RF Receiver into 4-bit parallel data. This parallel data can be used to drive the motors.HT-12D is the decoder IC that is often associated with RF Receiver. It converts the serial data received by the RF link into parallel data. A0 to A7 (Pin 1 to Pin 8) are the address pins and must be matched with the address pins of the encoder.Since the address pins of encoder (HT-12E) are grounded, the address pins of decoder must also be grounded. Hence, pins 1 to 9 (A0 – A7 and Vss) are connected to ground. The serial data from the RF Receiver is given to Din (Pin 14) of the decoder IC|https://components101.com/ht12d-rf-decoder-ic|
|L293D motor driver IC |![](https://potentiallabs.com/cart/image/cache/catalog/L293D_1-800x800.jpg)|L293D motor driver IC is used to provide the necessary current (for both forward and reverse directions) to the motors. Pins 1 and 9 are the enable pins and are connected to VCC (+5v) along with Pin 16 (which is the logic supply). Pins 3 – 6 and 11 – 14 are the outputs and are connected to the four motors.Pin 8 is the Motor Supply Pin and is connected to a separate power supply. Hence, you will need two batteries in the Receiver Section; one for the Circuit and one for the motors.|https://www.robotics.org.za/L293D-DIP|
|750KΩ resistor|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ1SVsanH1Trj491v0a3mG8kQlnshfLoVocswBHuNXWodlOg96u)|A 750KΩ resistor is connected between these pins to enable the oscillator. Dout (Pin 17) is the serial data out pin. It is connected to the data in pin of the RF Transmitter.|------|
|Arduino Nano|![](https://www.theengineeringprojects.com/wp-content/uploads/2018/06/introduction-to-arduino-nano-4-1.jpg)|The Arduino Nano is a small, complete, and breadboard-friendly board based on the ATmega328P; offers the same connectivity and specs of the UNO board in a smaller form factor.|https://www.theengineeringprojects.com/2018/06/introduction-to-arduino-nano.html|




### Working:
Working of a Basic Pick N Place Robot:
The basic function of a pick and place robot is done by its joints. Joints are analogous to human joints and are used to join the two consecutive rigid bodies in the robot. They can be rotary joint or linear joint. To add a joint to any link of a robot, we need to know about the degrees of freedom and degrees of movement for that body part. Degrees of freedom implement the linear and rotational movement of the body and Degrees of movement imply the number of axis the body can move.

![](https://www.elprocus.com/wp-content/uploads/2013/09/A-Simple-Pick-and-Place-Robot.jpg) 

A simple pick and place robot consists of two rigid bodies on a moving base, connected together with rotary joint. A rotary joint is a one which provides rotation in 360 degrees around any one of the axes.

The bottom or the base is attached with wheels which provide linear movement.
The 1st rigid body is fixed and supports the second rigid body to which the end effector is provided.
The 2nd rigid body is provided with movement in all 3 axes and has 3 degrees of freedom. It is connected to the 1st body with a rotational joint.
The end effector should accommodate all 6 degrees of freedom, in order to reach all sides of the component, to take up position to any height.
On a whole, the basic pick and place robot works as follows:

The wheels underneath the base help to move the robot to the desired location.
The rigid body supporting the end effector bends or straightens up to reach the position where the object is placed.
The end effector picks up the object with a strong grip and places it at the desired position.
Now that we have got a brief idea of the pick and place robot, the basic question is how it is actually controlled.
A simple pick and place robot can be controlled by controlling the movement of its end effector. The motion can be using hydraulic motion, i.e. using hydraulic fluid under pressure to the drive the robot, or using pneumatic motion, i.e. using pressurized air to cause mechanical motion. However the most effective way is using motors to provide the required motion. The motors have to be controlled in order to provide required motion to the robot and the end effector.

Working Example of Controlling a Pick N Place Robot
How about controlling the robot with a just a few buttons on the keypad? Yes, it is possible! Just pressing the required button, we can transmit command to the robot to make it move in any direction to achieve our task. Moreover this can be achieved using simple wireless communication.

Let’s see how this actually works:

The transmitter part consists of the keypad interfaced to the microcontroller. Any button number in decimal format is converted to 4 digit binary by the microcontroller and the parallel output at one of its port is applied to the encoder. The encoder converts this parallel data to serial data and this is fed to the transmitter, fitted with an antenna to transmit the serial data.

![](https://www.elprocus.com/wp-content/uploads/2013/09/Block-Diagram-showing-Transmitter-of-a-pick-and-place-robot1.jpg)
The receiver side consists of a decoder interfaced to the microcontroller. The decoder converts the received command in serial format to the parallel form and gives this data to the microcontroller. Based on this command the microcontroller sends the appropriate input signals to the motor drivers to drive the respective motors.

![](https://www.elprocus.com/wp-content/uploads/2013/09/Block-Diagram-showing-Receiver-of-a-pick-and-place-robot1.jpg)
The system consists of two motors for providing motion to the whole robot and two other motors to provide the arm motion. The end effector or the gripper needs to be controlled to apply proper pressure on the object to handle it effectly, to give it a soft grip. This is ensured by controlling the arm motors through proper command. The output from the arm motors is connected to a 10Ohms/2W resistor and at the time of motor over load or locked condition, a high voltage is developed across the resistor, which causes a logic high level at the output of the optoisolator and the interrupt pin of the microcontroller connected to the optoisolator output through a pnp transistor gets logic low signal, which halts all other operations of the gripper.

Thus through simple RF communication, we can actually control a pick and place robot.

Practical Applications of Pick and Place Robot:
Defense Applications: It can be used for surveillance and also to pick up harmful objects like bombs and diffuse them safely.
Industrial Applications: These robots are used in manufacturing, to pick up the required parts and place it in correct position to complete the machinery fixture. It can be also used to place objects on the conveyer belt as well as pick up defective products from the conveyer belt.
Medical Applications: These robots can be used in various surgical operations like in joint replacement operations, orthopedic and internal surgery operations. It performs the operations with more precision and accuracy.
Other than these applications, these robots can also be used in various other applications suitable to mankind.

 