# Overview
# Smoke Detection System

This project is involved with the development of a prototype of a smoke detection system that can be used in industrial and residential settings to avoid the hazards caused by fire accidents. The system works by detecting the presence of harmful gases and smoke. Additionally, it also has the capability to measure the temperature of the environment, which aids in the better judgment of the severity of the accident, if any. The data collected by the sensors is then processed to trigger the appropriate signal, thus avoiding catastrophic disasters.
  
# Motivation
This project is intended to demonstrate the concepts that we have learned throughout the course. We have tried to implement it such that we can gain a deeper understanding of the topics covered as a part of ECEN 5013 Advanced Embedded Software Development. For the project, we take away concepts such as file operations, socket communication, inter-process communication, Buildroot setup, cross-compilation, and Linux drivers.

Furthermore, through the course of this project, we plan to implement shared memory, message queues and develop drivers for communication protocols such as I2C. This supports our motivation to learn these newer concepts. 
# Project Implementation
![](https://github.com/cu-ecen-5013/final-project-sarayumanagoli/blob/master/Wiki_Images/Updated%20Block%20Diagram.png)

As shown in the block diagram, our project involves the use of two BeagleBone Black Rev C boards that communicate through sockets. One of the boards acts as the client which is responsible for collecting all the data from the two main sensors - gas and temperature. The collected data is then stored in a shared memory, from where the client socket reads and sends the data to the server BeagleBone board. 

At the server-side of the communication interface the data received is constantly stored in a message queue, which is then read and processed to trigger indications of smoke/fire accordingly. Two LEDs, one for Gas sensor and another for Temperature sensor are used as indicators of the system. 

# Target Build System
Buildroot will be [set up](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Beaglebone-Black-Hardware-Support) on both the BeagleBone Black boards.  

# Hardware Platform

We plan to use [BeagleBone Black](https://cdn.sparkfun.com/datasheets/Dev/Beagle/BBB_SRM_C.pdf) as the only hardware platform which runs a custom designed Linux kernel using [Buildroot](https://buildroot.org/).

The two BeagleBone Black boards will be borrowed from the department for the project.

The following sensors and peripherals are used in the project:

-   [MQ-135 Gas Sensor](https://components101.com/sensors/mq135-gas-sensor-for-air-quality)
-   [TMP102 Temperature Sensor](https://learn.sparkfun.com/tutorials/tmp102-digital-temperature-sensor-hookup-guide/all)
-   LEDs
 
  

# Open Source Projects Used

We have not used any open source projects.

  

# Previously Discussed Content

As a basis for this project we have used the socket server application developed in Assignment 5 of this course as a reference.

  

# New Content

-   Inter-process communication (IPC) using message queues and shared memory
-   Inter-board communication using sockets
-   I2C interface
-   ADC interface


# Shared Material

We have not leveraged any content from the other courses.

# Future Work

Interfacing an LCD onto the server BeagleBone Black board as referenced in this [issue](https://github.com/cu-ecen-5013/final-project-sarayumanagoli/issues/5).

# Source Code Organization

Buildroot Repository will be hosted at [Buildroot Base](https://github.com/cu-ecen-5013/final-project-Gitanjali-Suresh).

  

Application code will be hosted in a repository at [Source Code Base](https://github.com/cu-ecen-5013/final-project-sarayumanagoli).

  

# Group Overview

## Team project members:

[Gitanjali Suresh](mailto:Gitanjali.Suresh@colorado.edu) - Responsible for Buildroot setup, socket implementation, message queue and I2C interface implementation

[Sarayu Managoli](mailto:Sarayu.Managoli@colorado.edu) - Responsible for implementation of shared memory, ADC interface and interface of peripherals

  

# Schedule Page

Click [here](https://github.com/cu-ecen-5013/final-project-sarayumanagoli/wiki/Project-Schedule) for the Project Schedule.

