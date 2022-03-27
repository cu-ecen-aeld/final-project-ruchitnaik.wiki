# Overview  
The goal of our project is to implement device driver for i2c to interface temperature sensor with Beagle Bone Black. The Beagle Bone would send the temperature reading to the PC with Linux environment using a TCP socket based IPC. The end application would have an PC based interface to read the temperature readings over socket using the custom developed device driver using a test user source code.  

## Block Diagram  

## Project Description  
* Beagle Bone side of the project  
  1. Device Driver for I2C on Beagle Bone.  
  2. I2C user code using custom device driver.  
  3. Implement socket interface to communicate with PC.  

* PC side of the project  
  1. Read Temperature command for the sensor.  
  2. Display the temperature on terminal.  
  3. Implement socket interface to communicate with beagle bone.  

# Target Build System  
We will be using Yocto to deploy the build onto the beagle bone black. The specifications for yocto would be specified based on the advancements of development.  

# Hardware Platform  
The project would be implemented on Beagle Bone Black as the target board. The board is issued from the department. We also plan to use an I2C based temperature sensor. The exact part number would be updated based on the hardware availability. The sensor would be sourced by us.  

# Open Source Projects Used  
We do not plan to use any open source project at this point of implementation of the project.  

# Previously Discussed Content  
1. Network Socket implement over TCP.
2. Yocto to create build.

# New Content  
We aim to develop the device drive for i2c. Use the same device driver for creating the user space source code to interact with the temperature sensor.  

# Shared Material  
The project would leverage the lower level library developed for I2C for ECEN-5813: Principles of Embedded Software.  

# Source Code Organization  
* The yocto implementation and socket program for PC would be hosted on this repo.  
* The I2C device driver and embedded socket implementation for beagle bone black would be hosted on this repo.  

# Group Overview  
## Team Project Members  
Ruchit Naik: Embedded Software Engineer (runa7247@colorado.edu)  
Divyesh Patel: Embedded Software Engineer (dipa2655@colorado.edu)  

# Schedule Page  
Find the project schedule on the link [here](https://github.com/cu-ecen-aeld/final-project-ruchitnaik/wiki/Final-Project-Schedule).  