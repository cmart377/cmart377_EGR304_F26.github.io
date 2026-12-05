---
title: Individual Block Diagram
tags:
- tag1
- tag2
---

## Block Diagram 

![Example of Indivial Block diagram ](IndividualBlockDiagram.png)

[link to Diagram](https://app.diagrams.net/#G1v6cgepnMAitRBlqKKVUrOrkUqEiVHEmp#%7B%22pageId%22%3A%22gLXtpbOQY8qZb5ti558H%22%7D)

My block diagram shows my PCB working as the brain of the project. First, I regulate 9V down to 5V, which then goes through a blue LED before powering the PCB. My PCB is the brain behind our heart rate monitor. I receive the analog input from the readings Connor gets, which is Connector 1. After that, I convert the analog information into digital and send it to Alessandro and Jackson, who are connectors 2 and 3. I have several spare connections connected just in case something goes wrong, but I only really need 1 analog connection to connector 1, and 1 digital connection to connectors 2 and 3. My subsystem consists of a thermistor and an op-amp that will allow monitoring of the PCB's temperature via PuTTY. If the PCB gets too hot, PuTTY will read "HOT"; if the PCB is at a non-dangerous temperature, it will read "GOOD."
