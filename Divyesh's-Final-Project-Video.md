# Overview
This page provides an overview of Divyesh's contribution to the AESD Final Project  

DEMO [Link](https://drive.google.com/file/d/1kjWS6c8AVEJ_v9RDEzxF3huZZwelaCh6/view?usp=sharing)

# Video Outline

* High level overview of the entire system for the project.

### The video demonstrates the following:

1. Fetching current temperature values from the temperature sensor interfaced to the BeagleBone Black board via I2C communication and displaying it on the BeagleBone Black board user terminal.

2. Setting up a server-client connection wherein the BeagleBone Black board acts as a server that sends the current temperature values of the TMP102 sensor to the client upon receiving correct client commands.

Eg. 
* READC to display temperature values in Celsius  
* READF to display temperature values in Fahrenheit


## Challenges faced  
Some of the crucial challenges which I faced during the development of the project are listed below:   
1. Getting the USB gadget start script to allow wired connection network and allow SSH login to the BeagleBone Black board. We as a team had  to work around and get SSH access over ethernet network. The issue was later solved by changing the startup script's permissions after viewing startup logs.

2. Debugging the temperature sensor using logic analyzer in order to check for correct values retrieval.
   
## Key Learning Outcomes  
1. Learned how to interface I2C device using the ioctl system call method on linux.
2. Developing server socket on linux system and tweaking it according to user needs.
3. Learned how to build custom embedded linux image using buildroot and enable different packages of buildroot in detail.   
4. Project management skills using scrum practice.





  