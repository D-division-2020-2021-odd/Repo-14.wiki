## 1.1 Introduction to metal sorting machine
Automatic metal sorting machine, now a days people are trying to make there work easier .so people are trying a new method called metal sorting machine.
In today’s world of technology and due to speed running industries, the production rate has increased tremendously. Generally, industries manufacture similar models with little variation in material, height, color, weight or shape. This is where sorting plays an important role. Sorting can be done by using many ways like sorting of objects according to their dimensions, according to their colors, according to their weight, using machine vision (image processing), according to the material of an object etc. In such cases there can be no place for human errors in industries. Thus, it becomes necessary to develop a Low-Cost Automation (LCA) for sorting in an accurate manner. This thesis proposes the development of an LCA system to sort objects according to their metallic property, using DC geared motors which are controlled by a Programmable Logic Controller (PLC).

 This paper is based on Delta PLC which is a basic type of PLC having 8 inputs and 6 outputs. It has a 24V input slot which acts as a power source and a USB slot which is used to run the program. The work consists of two parts. The first consists of the software, which contains a ladder logic program used to program the PLC that controls the whole process of the project systematically according to input data sequence. Then we have the hardware part, which consists of conveyors, used to transport the objects; sensors used to sense the metallic property of the objects; pneumatic systems used to sort the objects and motors to drive the conveyor belt.

![](https://github.com/D-division-2020-2021-odd/Repo-14/blob/main/CA.PNG?raw=true)

As it has been very difficult to sort the items manually so the automatic sorting machine was introduced where it saves time and energy of man and needed here is only sensors like photo electric sensors or proximity optical sensors initially it was developed to reduce the cost. As we know the manual
sorting is quit expensive. Here in automated sorting machine the conveyor belt 1. Is used where the particles or items are passed through it. The conveyor belt takes the particle from one end of the machine to another end. IN between these the whole process of sorting takes place. where the proximity sensor or the photo electric sensors2 are used to detect the material ex. plastic bottles, spares, screws, metals, etc.

                                        Table 1: Input/output Modules of Metal

|Input Module| Output Module|
|----|----|
|Start Push Button| Conveyor Belt(12V Motor)|
|Stop Push Button| Solenoid Valve for Metal|
|Metal Detector Coil |Solenoid Valve for Non Metal|
|Photoelectric Sensor| Light Indicators|

With the ever-growing industry, the efficiency of work is also expected to increase. In countries where the markets have moved onto automation in their
industries, the efficiency of those industries has increased remarkably. Keeping this in mind, we are developing a system that will reduce the burden of manual labor along with the errors that can be caused by it.

 This system would help spend less energy and effort, so that there would be a definite increase in efficiency. There are many such systems that can help in metallic property, etc. We have selected the situation of sorting objects on the basis of their metallic characteristics. This system of sorting products is optimized to differentiate between products on the basis of their metallic property, which is done with the help of a metal detector. It uses sensors in order to sort them accordingly and into their respective boxes. Though it can be achieved using a microcontroller, using a PLC guarantees higher speed, performance and reliability. 
![](https://github.com/D-division-2020-2021-odd/Repo-14/blob/main/ca%203.PNG?raw=true)

A continuous conveyor belt carries the products and a pair of pneumatically actuated pistons pushes them into the sorting bin. If it is a metal product the first piston pushes the product into the container, and the skipped product goes further towards the second piston, which detects the oncoming product using the proximity sensor and pushes it into another container. All these functions are precisely controlled by the PLC. We can further modify the project by replacing DC motors by stepper motors to increase accuracy. Sensors can be replaced by cameras for digital Processing which can be done using MATLAB. We can also segregate them on the basis of size, height, etc. Robotic arms can be used instead of pneumatic pistons to place the objects in the desired locations. Such a system can not only be used in industries, but also for segregation of wastes, mineral sorting, agricultural grading, etc.
