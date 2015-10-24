Deploying Toast to your RoboRIO
===
**It is highly recommended to read the [Creating a Module -- Start to Finish](https://github.com/Open-RIO/ToastAPI/wiki/Creating-A-Toast-Module----Start-to-Finish) guide that covers everything with explanations and screenshots.**

To deploy Toast and the necessary libraries to the RoboRIO, Toast uses the same system that is responsible for building and distributing modules, the Gradle Build System. Before you can deploy Toast, you must first setup Gradle on your computer. This is very simple and can be done one of two ways.  

## Method 1: Gradle Release
**Recommended for most users**  
Head to the [Toast Releases](https://github.com/Open-RIO/ToastAPI/releases) and download the Toast.zip file under the release "Toast Universal". This zip file contains all the necessary files to deploy Toast and even build your own modules.  
  
Extract the zip file somewhere suitable on your system and open a command prompt to that folder. You may now continue on with the tutorial

## Method 2: Using Hotplate
**Recommended for users who want to create Java Modules**  
For users who wish to develop their own modules, it is recommended to use the 'Hotplate' system to create your project and module files. First of all, download the [HotPlate CLI](http://www.github.com/Open-RIO/HotPlate). Once you have installed the HotPlate CLI, open a command prompt in a folder where you want to store your module and run ```toast init``` fill in the appropriate details and your project should be created. ```cd``` into your project directory and follow the instructions below.

# Deploying Toast
Once your gradle system has been setup, you can now deploy Toast to your RoboRIO. On windows, run ```gradlew toastDeploy```. On Mac/Linux, run ```./gradlew toastDeploy```. Make sure your Robot is connected to your computer via the USB Tether Cable. You can also connect to the RoboRIO over ethernet or wireless, although users using "Method 1: Gradle Release" will have to edit their build.gradle to include their team number so we can find your RoboRIO.