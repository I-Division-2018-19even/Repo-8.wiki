#  Weightage for the stated objectives

Objectives|Weightage
-|-
Precise|10
Cost|9
Uniformity|8
Time|2

# PUGH Chart

Objectives|Weightage|Design Idea 1|Design Idea 2(Datum)|Design Idea 3|Design Idea 4
-|-|-|-|-|-
Precise|10|--|0|0|++
Cost|9|+|0|--|++
Uniformity|8|0|0|0|0
Time|2|0|0|0|0
-ve score|-|-20|0|-18|0
+ve score|-|9|0|0|38
Total|-|-11|0|-18|38

# JUSTIFICATION
### Design NO 1
Objectives|Score given|Justification
-|-|-
Precise|-20|Datum has 3 degree of rotation, where as 1st design has only i degree of rotation, hence it can not move in all the direction and draw the pattern neatly.
Cost|9|High power motor is used in datum, which is not required in design 1, hence design 1 is less expensive compared to datum.
Uniformity|0|Servo motors are used in both datum and design 1 to control the flow of rangoli,hence both the design does the same work of maintaining uniformity.

### Design No 3
Objectives|Score given|Justification
-|-|-
Precise|0|Both datum and design 3 has 3 degree of freedom, they both can move in all direction and drawn the pattern neately, hence both the designs does the same work of cleanliness.
Cost|-18|design 3 needs strong base and strong steel supports to withstand the linkage weight, hence design 3 is costlier than datum.
Uniformity|0|Servo motors are used in both datum and design 1 to control the flow of rangoli,hence both the design does the same work of maintaining uniformity.

### Design No 4
Objectives|Score given|Justification
-|-|-
Precise|20|Design 4 can be moved in x axis and y axis , hence  and draw the pattern neatly.
Cost|18|High rpm motors are used in datum where as low rpm motors are used in design 4, hence design 4 is less expensive when compared to datum.
Uniformity|0|Servo motors are used in both datum and design 1 to control the flow of rangoli,hence both the design does the same work of maintaining uniformity.

# Selected Design
![das1](https://user-images.githubusercontent.com/46930486/53065347-43c11200-34f1-11e9-8990-ff16d9578164.jpg)

# clustering of function and sub function into a subsystem
![add image](https://user-images.githubusercontent.com/46940064/52942199-8d461b80-3390-11e9-9c73-aec1482ea2a9.png)



# Identified Subsystems List

Sl no.|Subsystems name
-|-
1|Input unit
2|Storage unit
3|Drawing unit

# Interaction Details
## Sub System 1
Interactions|Subsystem 2|Subsystem 3
-|-|-
Energy interaction|1|1
Data interaction|1|1
Material interaction|0|0
Spatial interaction|0|0

***Explanation***

For (Subsystem 1 and Subsystem 2)

-There is a flow of electrical energy from input unit to storage unit.

-There is a flow of data(code for its respective design) from  input unit to storage unit.

-There will be  no flow of Rangoli powder from input unit to storage unit.

-There will be no spatial interaction between input unit and storage unit.


For (For subsystem 1 and subsystem 3)

-There is a flow of electrical energy from input unit  to drawing unit.

-There is a flow of data(code for its respective design) from  input unit  to drawing unit.

-There will be  no flow of Rangoli powder from input unit  to drawing unit.

-There will be no spatial interaction between input unit and drawing unit.

##  Sub System 2

Interactions|Subsystem 1|Subsystem 3
-|-|-
Energy interaction|0|0
Data interaction|0|1
Material interaction|0|1
Spatial interaction|0|1



***Explanation***

For (Subsystem 2 and Subsystem 1)

-There is no flow of electrical energy from storage unit to input unit.

-There is flow of data(code for its respective design) from storage unit to input unit

-There will be  no flow of Rangoli powder from storage unit to input unit

-There will be no spatial interaction between storage unit to input unit


For (For subsystem 2 and subsystem 3)

-There is no flow of electrical energy from storage unit to drawing unit.

-There is a flow of data(code for its respective design) from  storage unit to drawing unit.

-There will be flow of Rangoli powder from storage unit to drawing unit.

-There will be  spatial interaction between storage unit and drawing unit.


##  Sub System 3
Interactions|Subsystem 1|Subsystem 2
-|-|-
Energy interaction|0|0
Data interaction|0|0
Material interaction|0|0
Spatial interaction|0|1



For (Subsystem 3 and Subsystem 1)

-There is no flow of electrical energy from drawing unit to input unit.

-There is no flow of data(code for its respective design) from drawing unit to input unit.

-There will be  no flow of Rangoli powder from drawing unit to input unit

-There will be no spatial interaction between drawing unit to input unit


For (For subsystem 3 and subsystem 2)

-There is no flow of electrical energy from  drawing unit storage unit .

-There is no flow of data(code for its respective design) from  drawing unit storage unit.

-There will be  no flow of Rangoli powder from  drawing unit storage unit.

-There will be spatial interaction between  drawing unit storage unit.


# Functional Tree vs Components Hierarchy

SL.No|Function|Components
-|-|-
1|Energy Input|Power supply-adapter
2|Storage Unit|Funnel
3|Bypassing rangoli to end|Cone
4|Signal|Bluetooth
5|Receive Signal|Arduino 	
6|Mechanism|Timing belt
7|Movement|Stepper motor			
8|Uniformity and thickness of Rangoli|Servo motor	
9|Indication of Termination|LED




