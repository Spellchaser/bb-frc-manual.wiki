# Basic Primer on Designing Ground-Based Mobile Robots 
### (advanced hs level, basic college level)
---
## Introduction and Scope
Robots capable of locomotion (ability to move from place to place) take on numerous forms. In our design analysis, we will restrict our scope to 3 DOF (three degrees of freedom, two translational and one rotational). This means we will *not* cover flying drones nor crawling robots nor jumping robots, but will provide comments when appropriate. Instead, we will focus on the most prevalent ground-based mobile robot, i.e. a wheeled vehicle restricted to 2-D movement in a flat enviroment. In layman terms, imagine a car with four wheels able to traverse a flat road with turns.

## What is DOF
Degrees of Freedom is technically defined as the mininum number of parameters needed to totally determine a body's state. 

Examples:

*1DOF* - the distance a train has traveled on a track (Station A --> Train)
* 	Since the train is bound to travel along the track, knowing how far away it is from Station A tells me exactly where it is.

*2DOF* - your longitude and laditude, (x,y) coordinates, which station a train is heading to and the distance to one station 
* 	Ignoring altitude (assuming you're on the ground), knowing your longitude and laditude is enough to know where you are.
* 	If a train is making regular round trips between Station A and Station B, knowing which direction it is heading and how far it is from a station will tell me where it is. This introduces the idea that there are independent degrees of freedom. 

*3DOF* - GPS coordinates with altitude, an automobile on a flat plane
* 	In the case of an automobile, it has two components of translational freedom (forward/backwards and left/right) and then one rotational component (what direction it is facing)

*6DOF* - plane or boat, position and orientation of a rigid body in space
* 	3 for translational (xyz), 3 for rotational (roll, pitch, yaw)

## What kind of Drive System
The first design criteria a ground mobile robot designer makes is determining the type of drive system and steering geometry for their robot. A comprehensive look at the pros and cons of the many different types can be found [here](http://robohub.org/pros-and-cons-for-different-types-of-drive-selection/) and an overview of wheeled systems with pictures can be found [here](http://www.robotplatform.com/knowledge/Classification_of_Robots/wheel_control_theory.html). Optionally a ground based robot can have no wheels at all and might have legs! Moreso, there are many types of motor control methods including differential drive, independent drive, synchronous drive, skid steering, ackerman steering, and omnidirectional drive. We will ignore legged robots due to their complexity and look at tracked and wheeled robots. 

### Wheeled Arrangements
The drive system of robots with standard wheels depends on the number of wheels it has. The most familiar form of a wheeled robot has four wheels like an automotive. Just as a car has the option of front-wheel drive, rear-wheel drive, or four-wheel drive, robots can have all these options as well. Additionally, just as with newer cars that electronically control all four wheels separately, robots can have independent drive, controlling each motor for each wheel distinctly. 

While four wheeled systems are familiar, robots can also achieve the same functionality with three wheels. Trike systems can have a single wheel to provide steering or have the single wheel free to move as needed. A differential drive with a caster wheel consists of two wheels that are independently driven utilizing two motors, one for each wheel, with a free turning wheel. This system preserves the maximal degrees of freedom, two translational and one rotational, assuming a plane, i.e. flat surface. 

By driving the two wheels at the same rpm, the robot will move forward. If one of the wheels rotates faster, the robot will turn towards that direction. If the wheels rotate at the same rpm, but in different directions, the robot will turn in place and will have a zero turn radius. This configuration avoids awkward turning maneuvers like parallel parking maneuvers that other three wheel or four wheel drives must employ. The differential two wheel system is similar to omnidirectional drives in the ability to move in any direction at will. The difference is that the differential system has an extra step of turning before moving straight in the desired direction. The differential system can accurately measure and control its rotation and movement compared to all other configurations requiring slippage. In addition to these favorable attributes, there are simple equations that govern the motion of the differential system:

> Distance Traveled = (Left rotations + Right rotations) / 2.0
>
> Theta = (Left rotations - Right rotations) / Distance between Wheels;
>
> X Position = Distance Traveled * sin(Theta);
>
> Y Position = Distance Traveled * cos(Theta);

### Tread and Track systems
Tracked robots is essentially a classic tank design with wheels and treads. Treads or tracks systems, e.g. tank treads, exhibit slippage when turning. While treads are more versatile systems, usually able to take more rugged terrain, and garner more traction than wheeled robots, they are hard to design well and are more prone to break, i.e. treads fall off.

### Omnidirectional Drives
Omnidirectional wheels allow robots to move straight in any direction. The wheels can be specialized like mecanum wheels or crab wheels for a crab drive system. The basic idea of an omnidirectional drive system is that the wheels are designed to slip in specific directions. Ultimately this does not allow the robot to reliably measure distance traveled via odometry due to unknown slippage, although some systems add an optical roller wheel like in physical computer mice for odometry. The approach of adding a roller wheel restricts the movement of the robot to purely flat surfaces without obstacles. Additionally since this design relies on slippage of the wheels, it has very little traction and will be easily overpowered (pushed around) by other robots.  

## Chassis Shape
Try to keep your design symmetrical. Keep your weight distributed and the center of balance low. In general if there is a way your robot can get stuck (imagine a turtle on its back waving it's feet uselessly in the air) it will. A tall and thin robot will sway with the wind and fall over more easily than a shorter distributed robot. 

## Encoder Basics
Encoders are used to track the turning of motor shafts to obtain positional information. There are many types of encoders that are all ultimately used to track the wheel’s position to allow us to track the robot and programmatically equalize the speed of the two wheels. Encoders can be incremental if only relative position is needed or absolute if shaft position needs to be determined with more accuracy. Quadrature encoders combine the output of two channels in order to detect very fine movements.

The major problem with encoders is slippage. When the robot is moving around, the wheels can lose traction and remain stationary despite forward movement by the robot. This makes it difficult to only use encoders in order to estimate the location of the robot. Hence using encoder data is unreliable for estimating position of the robot but can still be used to help control the speed of the robot, and allow it to move in a straight line.

## IMU Sensors for Mobile Robots
Accelerometers, gyroscopes, and magnetometers measure up to three axes each. Each of these sensors has a strength that can help compensate for the weakness of another. The combination of data from multiple sources to create a more reliable single measurement is called sensor fusion. Accelerometers are extremely sensitive and record every small disturbance which will cause extreme short term fluctuations. However accelerometers will always have an absolute reference to gravity. Gyroscopes are not susceptible to external forces such as gravity and will reliably track short term angular position. Unfortunately, unlike accelerometers which have an absolute reference, gyroscopes tend to drift on the long term due to integration errors. The accelerometer and gyroscope can be combined simply with a complementary filter which weighs the effect of the gyroscope short term while using the accelerometer to correct long term drift and provide vertical correction. The complementary filter is an iterative and simple alternative to more sophisticated sensor fusion algorithms such as the Kalman filter and its variants.

The integration of a compass provides an absolute reference for yaw. The gravitational absolute reference for accelerometers is orthogonal to orientation. Measurements of magnetic north correct the integration errors from the accelerometer and gyroscope data. However, compasses are extremely susceptible to local magnetic anomalies and must be calibrated based on location. Nearby ferromagnetic material and even the robot’s own motors could throw off this measurement. Indoor robots must face structural disturbances while outdoor robots must keep the magnetometer level due to the flux “dip” in declination of the Earth’s magnetic lines. Therefore a compass is not a general all-purpose sensor. Before adding a magnetometer, one must carefully consider the robot’s working environment.

The barometer is mostly useful for unmanned aerial vehicles (UAV) to track altitude. It usually compensates for the limited range of low altitude proximity sensors and to verify GPS position.

For the wheeled vehicle, a 9DOF IMU (a barometer is unnecessary) greatly improves position tracking. The combination of the accelerometer, gyroscope, and magnetometer yields stable and reliable tracking of heading irrespective of the robot’s movement and external forces.

An IMU combined with odometry provides reasonable position determination. However, while dead reckoning is simple, inexpensive, and easily implemented in real time, it will accumulate cumulative errors which quickly grow unbounded. The robot requires additional input from exteroceptive sensors which measure entities external to the robot. Using these measurements, the robot can map the environment and localize within the map to compensate for these errors. 

## Other Sensors for Mobile Robots
An overview of the features and uses of available sensor modules follows below.

Sonar sensors are common no-contact distance sensors in robotics due their low price and high availability. Historically, the development of the Polaroid camera which included a distance ranging sensor to help photographers accurately focus on objects contributed to the widespread availability and low cost of sonar sensors. The techniques behind the mass production of sonar sensors and R&D behind the technology resulted in highly reliable and cheap ultrasonic sensors like the SR-04 which cost around 4 USD. Ultrasonic sensors have been optimized for use in air medium resulting in highly accurate and dependable proximity sensors. Sonars do have disadvantages that posed problems for early SLAM algorithms. Since they are optimized, most sonars operate at the same frequency which introduces crosstalk where a sonar may sense another sonar’s identical signal. The acquisition time is on the order of around 30 microseconds which is not negligible. Sonar is also characterized by bad angular resolution, meaning that a measurement does not distinguish the direction the reflective surface but rather a distance in a "field of vision." Although there has been success in applying sonar to SLAM laser range-finders have largely replaced sonar distance sensors. 

Light Detection and Ranging (LiDAR) sensors are remote distance sensors that use a laser light instead of sound waves. Similar to sonar systems, LiDAR can use time of flight (TOF) measurements. LiDAR systems can also implement phase-shift techniques for continuous measurement. LiDAR has many advantages over sonar sensors. They can match the accuracy of sonars for further distances with shorter acquisition times. Since LiDARs emit a single point of light, the angular resolution is negligible, less than a degree. A sweeping LiDAR system is limited by the angular resolution of controlling the motor. However, LiDAR is blind to glass and much more expensive than sonar. In the past the only available LiDAR systems costing thousands of USD were available from the Sick, Velodyne, and Hokuyo brands.

In order to deliver a LiDAR sensor that meets autonomous automotive performance specifications at a manufacturing cost-effective price point, Velodyne has introduced the ULTRA Puck™ VLP-32A. The mass production of the VLP-32A for autonomous vehicles has brought the price down to an estimated 500 USD. The sensor may provide too much data for small robotics projects, but otherwise would provide the best performing LiDAR in the low cost LiDAR price range.

## NOT COVERED
*  PWM
*  Duty Cycle
*  Sight for Robots (Cameras and computer vision)
