# Cybersecurity : CSN150
Project: ESP32 XXXXXXXX

## Purpose
setting up camera software on esp32. 

## Equipment
* [ESP32Cam](https://www.amazon.com/Aideepen-ESP32-CAM-Bluetooth-ESP32-CAM-MB-Arduino/dp/B08P2578LV/ref=sr_1_3?crid=4FY0ECFW0ZX7&keywords=ESP32+Cam&qid=1678902050&sprefix=esp32+cam%2Caps%2C240&sr=8-3)

* [USB Micro Data Cable](https://www.amazon.com/AmazonBasics-Male-Micro-Cable-Black/dp/B0711PVX6Z/ref=sr_1_1_sspa?keywords=micro+usb+data+cable&qid=1678902214&sprefix=Micro+USB+data+%2Caps%2C89&sr=8-1-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUFaU0NaUVZHU1RFUlAmZW5jcnlwdGVkSWQ9QTA3NTA4MDVFVERCS01HVlgxM1YmZW5jcnlwdGVkQWRJZD1BMDE4NTE1NTIwWUdONkdWSzU1M1Amd2lkZ2V0TmFtZT1zcF9hdGYmYWN0aW9uPWNsaWNrUmVkaXJlY3QmZG9Ob3RMb2dDbGljaz10cnVl)

## Links to documentation and tools

##### Video 1: https://www.youtube.com/watch?v=4inE-n6kXSE&t=434s
Chatgpt


## Steps I followed
1. Installed the Esp32 board package by first going to file the prefrences, Additional board manager url, copy and pasted the url then finally the board started to install.
2. Install the esp32 package by first opening the board manager then typed esp32 in the search bar and installed the one by espressif systems.
3. made sure to select the esp32 device i was working with by going to tools then board then esp32 then selecting the right board, finally went to tools, port, and then selecting the port my device was connected to.
5. Uploaded the camera webserver sketch when everything was set up.
6. Once the setup was successful I began to execute the "CameraWebserver" Sketch by clicking file, hovering over examples and scrolled down until i saw esp32 then camera, then camerawebserver.
7. Launched the sketch
8. Then went to open the serial monitor by pressing tools, then selecting serial monitor and i adjusted the baud rate to 115200 to begin the scan and get the output.
## Problems and Solutions
Note your problems or errors here.  Google any error you may come across, and not what you tried (even if it does not work), and what was the final answer. Document your errors and solutions that worked for you.  

**Problem:** At first i didnt have the proper camera model in the code, as well as had a library that was too recent  
**Solution:** Double checked to rewrite the correct camera model in the code and lowered the version of the library to version 2.0.17

### Example Problem
**Problem:** Arduino code will not load on ESP32 Cam.
**Solution:** Camera drivers were incorrect I needed to install the driver: [https://www.wch-ic.com/downloads/CH341SER_ZIP.html](https://github.com/martin-ger/esp32_nat_router).  I used file, "CH341SER.ZIP" and it worked.

## Final Report
