# Overview  
This page provides an overview of Ruchit's contribution to the AESD Final Project. For the project, I was responsible 
* to manage and create the custom linux image for BeagleBone Black using Buildroot. 
* I also developed the client script to send commands to server and receive data along with the timestamps. The application connects to the server IP passed as an argument with the client executable. 

# Video Outline  

**Link to the video: [Demo Link](https://drive.google.com/file/d/1lXeJRAziBMajE10BEB5GUqtX2OTRb9u5/view?usp=sharing)**

* High level overview of the entire system for the project.
* Tasks accomplished in each sprint as an contribution to the project.
* Project demo
  * Booting server (BeagleBone Black) to accept TCP socket connections from clients.
  * Starting client program to connect to server's specific IP.
  * Server ready to accept command from the client and does not send the sensor data until valid command received.
  * Valid command test (READC) to return degree C with time stamps.
  * Valid command test (READF) to return degree F with time stamps.
  * Invalid command test return with error message from server.
* Challenges faced.
* Key learning outcomes.


## Challenges faced  
Some of the crucial challenges which I faced during the development of the project are listed below:  
1. Getting the USB gadget start script to allow wired connection network and allow SSH login to the BeagleBone Black board. We had to work around and get SSH access over ethernet network. The issue was later solved by changing the startup script's permissions.  
2. Debugging the hardware without debug tools on the custom build image. Had to resort to debug log or print statements in cases of error.
3. NTP synchronization status check with the NTP server for the NTP package added to the image. Worked around by terminating the NTP demon and initializing the NTP to a specific server connection to check synchronization.  

## Key Learning Outcomes  
1. Learned how to build custom embedded linux image using buildroot and explore the features of buildroot in a deeper detail.
2. Reading and understanding the device tree file to add support for hardware devices like I2C in the image.
3. Creating the patch to include the changes in the new linux images.  
4. Hardware debugging based on the debug log and print statement on the terminal.
5. Project management skills using scrum practices and manages collaborative projects over git.  