# Gathering pertinent information

**History**:

This paper presents a history of robotic musical instruments that are performed by motors, solenoids, and gears. Automatic mechanical musical instruments from pianos, to turntables, to percussion, to plucked and bowed strings to wind and horns are presented. Quotes from interviews with a number of artists, engineers, and scientists who have built robotic instruments are included. Personal motivations, skill required for building musical robots, as well as future directions of the field of study are also discussed.

1.The kind of information we have searched:
 
**Wikipedia**:

https://en.wikipedia.org/wiki/Don_Cuco_El_Guapo

Compressor head is a project of Berlin-based artist Frank Barnes and collaborators Markus Kolb and Stock Plum consisting of a robot band that plays on real electric and acoustic instruments. The robots are made from recycled parts and are controlled by a MIDI sequencer. 


http://guyhoffman.com/shimon-robotic-musician/

"Don Cuco El Guapo" is a pianist robot designed and built at the department of microelectronics of the Universidad Autónoma de Puebla, Mexico in 1992.
The exterior of the robot was designed by sculptor Gloria Erika Weimer and is made of a crystal clear plastic, its body is 1.97 m tall and weighs 130 kg. 


https://youtu.be/0YpZnVCiMiU

Shimon is a robotic musician built to explore and research robotic musical improvisation in human-robot joint ensembles.The robot is used in research at the Georgia Institute of Technology, and in musical performances worldwide.

**Youtube**:

https://www.youtube.com/watch?v=l8MQtD2K5zE
 
 From this video we got an idea how to make a Arduino drum.

https://www.youtube.com/watch?v=FbwL-h7cv9ss

From this video we got some new ideas on how to make robotic drum.

https://youtu.be/yVFCHJHbAQQ

This is sensor-based project, except this one relies on ambient light rather than physical touch. Specifically, light-dependent resistors (LDRs) are used to “read” light levels, and these readings are converted into musical notes.

https://youtu.be/gd1DbiTWmHo

It is a single source file that you include in your Arduino code. Simple to set up and easy to use.


**E-Journal:**

https://dl.acm.org/citation.cfm?id=1514152

The paper introduces Shimon: a socially interactive and improvisational robotic marimba player. It presents the interaction schemes used by Shimon in the realization of an interactive musical jam session among human and robotic musicians.

https://www.liebertpub.com/doi/abs/10.1089/end.2007.9905

The purpose of this study was to determine whether music experience enhances the acquisition of robotic surgical skills.

https://www.inderscience.com/jhome.php?jcode=ijimr

This provides the basic information on robot . This is important because of the  ubiquitous nature of intelligent machines and their increasing impact on society. 


**Existing solutions**:

http://www.gtcmt.gatech.edu/robotic-musicianship-projects

Robotic Drumming Third Arm:

The Robotic Drumming Third Arm project explores how a shared control paradigm between a human drummer and wearable robotic third arm can influence and potentially enhance performance. A wearable system allows us to examine interaction beyond the visual and auditory that is explored in non-wearable robotic systems such as Shimon or systems that attach actuators directly to the drums. Here, we extend the interaction to the physical and garner the communicative functions that are inherently available as a result of the constant physical connection between human and robot. The primary research challenges addressed focused on design and usability. This included developing a prototype that allows for comfort and robust functionality and designing functions that increase the autonomy of the robot and decrease cognitive load for the human.
View a video of the project here


https://youtu.be/TZDMVy9HJSU

The device works like this: there’s a dial that you turn to select notes (naturals and sharps only), and a button that you click whenever you want to record the current note. A blank note exists for when you want a one-beat rest.

https://youtu.be/gd1DbiTWmHo

If you are looking for a clean and straightforward library that lets you play a melody line with your Arduino, this is the one you want. It’s a single source file (actually, a pair of .CPP and .H files that act as one unit) that you include in your Arduino code. Simple to set up and easy to use.

https://youtu.be/Ttm62RBdOuo

This project is sort of a two-in-one: two different applications that are based on the same concept. The gist of it is that you hook up a dozen or so aluminum cans to an Arduino, andeach can produces a different sound or clip when touched.


**DIY -Projects:**

https://www.youtube.com/watch?v=DBqdnujBSpI

The device is a robot that can play a fully automated acustic guitar. 
The commands are transmitted by an android smartphone,that by the means of a terminal Bluetooth send the code to Arduino, this code corresponds to the song to perform. Arduino decodes the received code and processes the program corresponding to one of the tasks stored in memory, providing the actuators (motor steppers and servomotors) the necessary instructions for the correct function of the robot. The guitar is placed horizontally on a smooth and regular surface where all the handcrafted supports are to support the various actuators.

https://youtu.be/aHDsutNMfXo

This video give the basic information on robotic musicians.

https://www.youtube.com/watch?v=OsWgTTySJlEE

The robot is able to dynamically switch between hammering the string like a piano, bowing the string like in a violin, or plucking the string like in a guitar. Each method produces a distinctively different tone based on how the string vibrates. 

https://hardtech.tv/arduino/diy-music-studio/

A MIDI controller is a device that lets you control a whole set of virtual instruments with a few simple buttons. Basically, this device can turn you into a self-made DJ. 


**Components:**

**Aurdino:**

![aurdino](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSi8GPToEs7omCkwtDWBWoC0XsJfvBLUwiaGZ5WiFA1jnyIEAQ)
       
 image[1],Arduino

Arduino board designs use a variety of microprocessors and controllers. The boards are equipped with sets of digital and analog input/output (I/O) pins that may be interfaced to various expansion boards or breadboards (shields) and other circuits. The boards feature serial communications interfaces, including Universal Serial Bus (USB) on some models, which are also used for loading programs from personal computers. The microcontrollers are typically programmed using a dialect of features from the programming languages C and C++. In addition to using traditional compiler toolchains, the Arduino project provides an integrated development environment (IDE) based on the Processing language project. 


**IR Sensor:**

![IR Sensor](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRSzgBvfUm8Le_HRdM-8HLD2gC0j_aeS_yc1GPRDFk_JuBg6K-n)

image[2],IR Sensor

An infrared sensor is an electronic device, that emits in order to sense some aspects of the surroundings. An IR sensor can measure the heat of an object as well as detects the motion.These types of sensors measures only infrared radiation, rather than emitting it that is called as a passive IR sensor.

**DC Motor:**

![DC-Motor](https://d2drzakx2pq6fl.cloudfront.net/production/products/14427/large/r140-1-dot-5-3v-10000-rpm-brushed-dc-motor-6128352716.jpg?1525930390)

image[3],DC Motor

A DC motor is any of a class of rotary electrical machines that converts direct current electrical energy into mechanical energy. The most common types rely on the forces produced by magnetic fields. Nearly all types of DC motors have some internal mechanism, either electromechanical or electronic, to periodically change the direction of current flow in part of the motor. 

**Wire Cutter:**

![Wire Cutter](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRjXIgGjU4RXFB8Jvfv5eB-FCJ4fJ-8NjvaA8BkHg-nfdQX36PBDw)

image[4],Wire cutter 

A US-style simple manual wire stripper is a pair of opposing blades much like scissors or wire cutters. The addition of a center notch makes it easier to cut the insulation without cutting the wire. This type of wire stripper is used by rotating it around the insulation while applying pressure in order to make a cut around the insulation. 

**Resistance box: **

![Resistance box](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTDkY5WLzIYXwqcfBee9kTjhA38CtBmiCW53Ipzse5rMWDQERHOrw)

image[5],Resistance Box

The box which contains the resistors of different values for estimating and comparing the resistance is known as the resistance box. The accuracy of the resistance box is very high. The main application of the resistance box is to control the specific value of current to flow through the circuit.

**Stepper motor:**

![Stepper motor](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQr3iRoFewpvmhRCc0-gmTKAmUHivgJoxORZgdDldzIyTeJsJqHuw)

image[6],Stepper Motor

A stepper motor or step motor or stepping motor is a brushless DC electric motor that divides a full rotation into a number of equal steps. The motor's position can then be commanded to move and hold at one of these steps without any position sensor for feedback (an open-loop controller), as long as the motor is carefully sized to the application in respect to torque and speed. 
Switched reluctance motors are very large stepping motors with a reduced pole count, and generally are closed-loop commutated. 

**Stepper Motor Drive:**

![Stepper motor driver](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSX-ErM-YLxXAGrpnkQ9bOgckN7-PDIPmAvmxzCXoKjG9CT201X) 

image[7],Stepper Motor Drive

The Easy Driver is a simple to use stepper motor driver, compatible with anything that can output a digital 0 to 5V pulse. Easy Driver requires a 7V to 20V supply to power the motor and can power any voltage of stepper motor. The Easy Driver has an on board voltage regulator for the digital interface that can be set to 5V or 3.3V. 

**Breadboard:**

![Breadboard](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRgpe2R6VmG_W4NBk_INWLbO_wM_6iG5oqk6Uyjg4x_UPk5o3yTFQ)

image[8],Breadboard

A breadboard is a construction base for prototyping of electronics. Originally it was literally a bread board, a polished piece of wood used for slicing bread[. In the 1970s the solderless breadboard (a.k.a. plugboard, a terminal array board) became available and nowadays the term "breadboard" is commonly used to refer to these. 

**Potentiometer 10k:**

![Potentiometer 10k](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQL8FX8Evf2Bytcx9OHRrWWR7ebthEN2oq-soes84dPPNsonVgdVg)

image[9],potentiometer

A potentiometer is a three-terminal resistor with a sliding or rotating contact that forms an adjustable voltage divider. If only two terminals are used, one end and the wiper, it acts as a variable resistor or rheostat. 
The measuring instrument called a potentiometer is essentially a voltage divider used for measuring electric potential (voltage). 

**Strand wire:**

![Strand wire](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ-CaiuV52KAnFQkx3rwjPmovXrgTA-17MrENu3VxGNMhJkRUxw)

image[10],strand Wire

Stranded wire is composed of a number of small wires bundled or wrapped together to form a larger conductor. Stranded wire is more flexible than solid wire of the same total cross-sectional area. Stranded wire is used when higher resistance to metal fatigue is required. 

**LED assorted color:**

![LED assorted colour](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ2r4_A8oZCKCnxXTsOOJZv1V3huJlLsoIXQk_gxVt6Kj9whpDk2g) 

image[11],Led lights

A light-emitting diode (LED) is a semiconductor light source that emits light when current flows through it. Electrons in the semiconductor recombine with electron holes, releasing energy in the form of photons. This effect is called electron luminescence. The color of the light (corresponding to the energy of the photons) is determined by the energy required for electrons to cross the band gap of the semiconductor.

**Servo motor:**

![Servo motor](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTeBQ04RjajtXZrn4StvgnWyzrugA2foO99kjGCFIRNRfVRyeV6sw)

image[12],Servo Meter

A servomotor is a rotary actuator or linear actuator that allows for precise control of angular or linear position, velocity and acceleration.[1] It consists of a suitable motor coupled to a sensor for position feedback. It also requires a relatively sophisticated controller, often a dedicated module designed specifically for use with servomotors. 
Servomotors are not a specific class of motor although the term servomotor is often used to refer to a motor suitable for use in a closed-loop control system. 

**Jumper wire:**

![Jump wire](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRpeeWIAIE3RVo8qU_AcSHczkh7Bp_f6srzcqmdMD4fXYm-_61D)

image[12],Jumper Wire

A jumper wire  is an electrical wire, or group of them in a cable, with a connector or pin at each end  which is normally used to interconnect the components of a breadboard or other prototype or test circuit, internally or with other equipment or components, without soldering.


**Adapter:**                                                                          

![Adapter](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTzYHmv-_pB0jC2Yzu3p0ixDLKVvHJ_F92rGr5KbQ1SBhUH1aJC)

image[13],Adapter

An DC adapter is a type of external power supply, often enclosed in a case similar to an AC plug. Other common names include plug pack, plug-in adapter, adapter block, domestic mains adapter, line power adapter, wall wart, power brick, and power adapter. Adapters for battery-powered equipment may be described as chargers or rechargers. 

|S.no|componants or parts used |Mecaninism/working Priciple Identified|
|----|-------------------------|--------------------------------------|
|1|Arduino(Electrical)|Required for programming and controlling|
|2|Adaptor(Electrical)|Used to supply required amount of electricity|
|3|Motor Driver(Mechanical)|Used for mechanical rotations|
|4|Bread Board(Electrical)|used to connect all the wires|                                                                |5|Wires(Electrical)|Used to connect various components|                                                                        |6|Battery Plug(Electrical)|Plug is used to get the electricity|
|7|Battery 9V(Electrical)|used as a source of electricity|              |
|8|Switches(Electrical)|Used to connect and disconnect the circuits|
|9|LED(Electrical)|used as an indicator|
|10|Servo Motor(Mechanical)|used in mechanical rotations|


**Direct solutions:**

https://youtu.be/LIyJ41T0A70

This machine is widely used in temples .By this video we can see the working process of the machine.


**Cost estimation:**

The cost estimation for the project is: Rs  4000/-.


**Reference:**

Web Page:
•	Khodambashi R., Weinberg, G., Singhose. W., Rishmawi S., Murali V., Kim E. (2016)  “User Oriented Assessment of Vibration Suppression by Command Shaping in a Wearable Robotic Arm,” IEEE-RAS International Conference on Humanoid Robots, Cancun, Mexico.[1]

Washington Post. Scientists Created a Three-Armed Cyborg to Play the Drums Like No Human Can. February 18, 2016[1]
•	CNET. Robotic limb Turns Drummer Into Three-Armed Musical Cyborg. February 19, 2016[1]
•	IEEE Spectrum. Cybernetic Third Arm Makes Drummers Even More Annoying. February 18, 2016[1].
ARTICLE: Robotics, Volume 3, Issue 2, June 1987, pp. 143-155, 

https://www.sciencedirect.com/science/article/pii/0167849387900027

Youtube:

https://www.sciencedirect.com/science/article/pii/0167849387900027
https://www.sciencedirect.com/science/article/pii/0167849387900027










