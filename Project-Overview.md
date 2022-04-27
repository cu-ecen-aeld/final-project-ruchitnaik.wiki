# Overview  
The goal of our project is to interface temperature sensor with Beagle Bone Black via I2C protocol. The Beagle Bone would send the temperature reading to the PC with Linux environment using a TCP socket-based IPC. The end application would have an PC based interface to fetch the temperature readings over socket. Each sensor reading will have timestamps for when the reading was recorded.  

## Project Motivation  
* Learn how to cross-compile application image for a target board and flash it to boot the target.    
* Implement PoC for PC based interface to control vital sensors (Generally used in industries).

## Block Diagram  
![Block Diagram](https://github.com/cu-ecen-aeld/final-project-ruchitnaik/blob/master/Wiki_Images/System_block_diag.png)

## Project Description  
* Beagle Bone side of the project    
  1. I2C user code for temperature sensing.  
  2. Implement socket interface to communicate with PC.  
  3. Configure NTP server to integrate timestamp for each readings.  

* PC side of the project  
  1. Read Temperature command for the sensor.  
  2. Display the temperature on terminal.  
  3. Implement socket interface to communicate with beagle bone.  

# Target Build System  
We will be using Buildroot to deploy the build onto the beagle bone black. The specifications for buildroot would be specified based on the advancements of development.  

# Hardware Platform  
The project would be implemented on Beagle Bone Black as the target board. The board is issued from the department. We also plan to use an I2C based temperature sensor. The exact part number would be updated based on the hardware availability. The sensor would be sourced by us.  

# Open Source Projects Used  
Device tree configuration [Link](https://github.com/derekmolloy/boneDeviceTree)  

# Previously Discussed Content  
1. Network Socket implement over TCP.
2. Buildroot to create build.

# New Content  
* Interface I2C based temperature sensor on target board.  
* Configuring device tree for custom image.
* API calls handling from socket on Beagle Bone.  
* NTP server integration for Timestamps.  

# Shared Material    
Socket server implementation from assignment 5 [Link](https://github.com/cu-ecen-aeld/assignments-3-and-later-ruchitnaik/releases/tag/assignment-5-part-2)  

# Source Code Organization  
* The buildroot implementation and socket program for PC would be hosted on this [repo](https://github.com/cu-ecen-aeld/final-project-ruchitnaik).  
* The I2C application code and embedded socket implementation for beagle bone black would be hosted on this [repo](https://github.com/cu-ecen-aeld/final-project-DivyeshShashikant).  

# Future Work  
Although we have achieved the functionalities we proposed for, but would like to expand the scope of the project my implementing features listed below:
* Integrate SDCard on Beaglebone Black to log the sensor data along with the timestamps.  
* Explore wireless networking capabilities using onboard wifi and bluetooth (802.11 b/g/n 2.4GHz) modules to have wireless control of the system.  

# Group Overview  
## Team Project Members  
Ruchit Naik: Embedded Software Engineer (runa7247@colorado.edu)  
Divyesh Patel: Embedded Software Engineer (dipa2655@colorado.edu)  

# Schedule Page  
Find the project schedule on the link [here](https://github.com/cu-ecen-aeld/final-project-ruchitnaik/wiki/Final-Project-Schedule).  