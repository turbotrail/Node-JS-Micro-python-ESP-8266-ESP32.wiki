Welcome to the Node-JS-Micro-python-ESP-8266-ESP32 wiki!

I have created a simple API in NodeJS(Express) and connection between that API and ESP32/8266 microconroller running on MicroPython code.

NodeJS(Express) CRUD:

1.Initialize your local repository with node(npm init) and install Express JS framework.
2. Create a server.js file using the code in the file server.js in my repository
3.run the server using node

PS: Make sure that you have a up and Running MongoDB server with the collection named in server.js

MicroPython:

1.Upload / write the contents of boot.txt and main.txt in boot.py and main.py in ESP32/8266 using UPyCraft IDE.
2.Make sure you enter the right SSID and Password in the code in BOOT.py
3.Identify the IP address of the local machine running the NodeJS server and mention it correctly in the main.py
4.Power on your ESP and connect it via Putty (Serial port : Com3, Baud Rate: 115200) to view the result or use UPyCraft IDE

PS: Make sure that you have a up and running MongoDB server with the collection named in server.js
