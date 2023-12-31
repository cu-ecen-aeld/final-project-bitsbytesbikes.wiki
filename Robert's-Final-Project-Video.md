This page provide's an overview of Robert's contribution to the AESD Final Project (solo project)

# Video Outline

## Links
[mp4, 3440x1440, 126MB]( https://drive.google.com/file/d/1eIsjZxVxz_kXTgitx36rXj5CPaKNCg5z/view?usp=sharing)

[mp4, 1720x720,  46MB](https://drive.google.com/file/d/1oI-LiBxn3jS9FrZYLCmL15i_CzfnRy4f/view?usp=sharing)

[mkv, 3440x1440, 126MB](https://drive.google.com/file/d/1bUJsN0S6VpuI5LNSe1Xtni7KqOjVr7OU/view?usp=sharing)


## The video demonstrates:
- Hardware Setup for the whole project:
  - RaspberryPi 4 with Yocto Image and Bosch BME280 sensor and UART GPS module
  - Raspberry Pi 5 running a web server (Flask/Python)
  - The web application running in a browser on a normal desktop computer
- Serial connection to the Raspberry Pi 4 showing the boot process
- SSH connection to the Pi 5 showing the console output of the web server
- After the Pi 4 boots completely, data is being transmitted via HTTP to the web server on the Pi 5
- The web application receives the updated data and displays it on an interactive map

## Challenges
My most difficult challenges when implementing this project were:
- The first BME280 module was broken, leading to a lot of debugging effort with the I²C kernel module
- GPS signal indoors is very unreliable (even depending on the time-of-day - could be related to satellite position). That means while the GPS connection was working perfectly in the morning, it could not be established in the evening with the exact same setup.

## Lessons Learned
The most important topics I learned from this project were:
- Try to verify if Hardware works correctly before trying to debug the problem in software
- Read the HW manual very carefully (there are gaps in the I²C addresses of the BME280 sensor)