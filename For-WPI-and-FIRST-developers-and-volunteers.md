For WPI and FIRST developers and volunteers
===
This page is for anyone from the FIRST program or any developers working on WPILib or similar projects (such as RobotPy). This page contains a few backend details that will be useful for people in this demographic, and why Toast does it. This page assumes you have basic knowledge on what Toast is (the modular FRC loader) and what it's capable of.  
  
## UsageReporting
The UsageReporting class is used by FIRST as a way to read statistics on the robot, such as the language, framework, motor types and other details. Because Toast is modular, a framework of its own, and runs multiple languages, there are a few things we need to do in the UsageReporting class that may seem like anomalies to anyone viewing these statistics, such as FMS officials or anyone viewing the DriverStation log. We hope these details are to be adopted into the FMS and DriverStation code for 2016 and following years.  
  
#### ResourceType_Framework
- Identifier: 22
- Description: This usually contains a value of 1 or 2. This is related to the robot's Base class, and describes either an Iterative or Simple implementation  
- Our Value: 3. We choose a value that fits neither into values 1 or 2 for multiple reasons. The most common reason is because of Toast's ``` StateTracker ``` implementation, providing an Event-like ticking mechanism for Modules to opt-in. Additionally, we also use this as an Identifier that the Robot is running Toast.  
- Since: Toast v2.0.0