# Overview

For public services like weather prediction or storm warnings a large network of independent weather stations is required. The project aims to create a solution for easily deployable weather monitoring stations that in addition to measured environmental data like temperature, barometric pressure and humidity also send their current location to an web service in the internet. Based on the accumulated weather data this service can then display the data for the different environmental data stations on a map or can predict weather or special weather events for certain for certain locations or regions (outside the scope of this project). 

![Block Diagram](https://github.com/cu-ecen-aeld/final-project-bitsbytesbikes/blob/main/images/Untitled-2023-12-14-1957.png?raw=true)

# Hardware Platform
The weather stations will be based on a [Raspberry Pi 4 - Model B](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/).

The image for deployment on the board will be created using [Yocto Project](https://www.yoctoproject.org/) build system.

For sensors will be used:
- A [Bosch BME 280](https://www.mouser.com/datasheet/2/783/BST-BME280-DS002-1509607.pdf) sensor that is connected via the I²C bus
- A GT-U7 GPS module that is connected via UART 

# Open Source Projects Used

In addition to the already discussed projects like Yocto and the Linux kernel the following open source project will be used:
- The [Python](https://www.python.org/) programming language from collecting the data on the board and transmitting it to the server
- In addition to Python, the [Flask framework](https://flask.palletsprojects.com/en/3.0.x/) for receiving the data on the server and displaying a website to the user ( will only be implemented exemplary )
- For displaying the map Leaflet was used as a Javascript mapping library [Leaflet](https://leafletjs.com/index.html)
- The map data and images displayed by Leaflet are provided by [OpenStreetMap](https://www.openstreetmap.org/)

# Previously Discussed Content
The initial Yocto setup from the previous assignment will be used as a basis for the project. In addition, the implemented kernel modules will serve as an example for the kernel module(s) implemented in the final assignment.

# New Content
Content not previously covered by the course will be a kernel module interfacing to an external hardware via I²C in the form of the humidity and temperature sensor as well as the communication via UART to the GPS sensor. Additionally, packaging of Python into the Yocto build will be new material.

# Shared Material
None

# Source Code Organization

The main repository incl. the Yocto build will be hosted at [Main Repo](https://github.com/cu-ecen-aeld/final-project-bitsbytesbikes)

The repository for the required kernel module(s) will be hosted at [Driver Repo](https://github.com/bitsbytesbikes/cu-ecen-aeld-final-drivers)

The repository for the example server will be hosted at [Server Repo](https://github.com/bitsbytesbikes/cu-ecen-aeld-final-server)

# Group Overview
Robert Eichinger (bitsbytesbikes)

# Schedule Page
[Schedule Page](https://github.com/users/bitsbytesbikes/projects/1/views/1?groupedBy%5BcolumnId%5D=69037586)

# Student Video Demo
[Roberts Final Video Page](https://github.com/cu-ecen-aeld/final-project-bitsbytesbikes/wiki/Robert's-Final-Project-Video)