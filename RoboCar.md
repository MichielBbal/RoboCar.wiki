# A raspberry pi robot car with a camera.

![My RoboCar](https://github.com/MichielBbal/RoboCar/blob/master/RoboCar.jpeg.jpeg)

# Basic setup: Raspberry Pi robot car with camera

## List of materials:
* Joy-IT chassis, wheels and electrical motors. You can buy it at [conrad.nl](https://www.conrad.nl/p/joy-it-arduino-robot-car-kit-01-robot03-robot-chassis-1573542) (Dutch website) 
* Raspberry Pi (3 or 4)
* a L298N motor bridge 
* a PiCamera with camera ribbon. Preferably a PiCamera holder.
* a powerbank/5V battery to power the raspberry
* a 9V battery to power the motors. Connect the 9V battery to the L298N with a a cable like [this one.](https://www.conrad.nl/p/beltrona-9v-i-clip-batterijclip-1x-9v-blok-drukknopaansluiting-l-x-b-x-h-26-x-13-x-8-mm-624691?searchTerm=9v%20&searchType=suggest&searchSuggest=product). Take note: 9V is really minimum, better is 2x 9V in series or a more powerful battery such as a LiPo battery.
* jumper wires 
* an Android device with the app 'Bluedot' installed (see below)
* a computer with a browser (to open the webstream with video)

## Software (new)
You can find the python script under code. Use the script 'bluedot_webstreaming.py'.

I've made this script using the following python modules:
* gpiozero - to control the engines. Find the module [here](https://gpiozero.readthedocs.io/en/stable/api_boards.html#robot).
* picamera - to control the camera. Find the module [here](https://picamera.readthedocs.io/en/release-1.13/) The picamera module also has a webstreaming recipe. Find it [here](https://picamera.readthedocs.io/en/release-1.13/recipes2.html#web-streaming)
* time.sleep - a widely used module.
* bluedot. See below.

### BlueDot
To control the robot, we use Bluedot. Bluedot is both an Android app and a Python module. Bluedot uses Bluetooth for communication between the Android device and the RPi. Please find an instruction to install bluedot on both android and RPi [here](https://projects.raspberrypi.org/en/projects/remote-control-buggy/2). You can find the 'readthedocs' [here](https://bluedot.readthedocs.io/en/latest/gettingstarted.html).

## Wiring and set up:
![wiring diagram](https://github.com/MichielBbal/RoboCar/blob/master/RoboCar_wiring.png)
Steps:
* First connect the engines to the LN298 motor shield. 
* Next, connect the camera to the Raspberry.
* Third connect the battery for the engine and the battery for the Raspberry.
* Finally connect the Raspberry to the L298N motor using the following schedule:
1. Connect pin 17 to IN1 on L298N 
2. Connect pin 22 to IN2 on L298N
3. Connect pin 23 to IN3 on L298N
4. Connect pin 24 to IN4 on L298N
5. Connect ground pin 6 on RPi to ground on L298N

Make sure your RPi, the Android device and the computer (for the webstream) are all connected to the same wifi network. 

When everything is set up, you need to pair the android app with the RPi. First, start the script Bluedot_webstreaming.py and then press 'connect' in the bluedot app. Next, open the webstream in a browser on the computer by entering https://raspberry-ip-address:8000 (for example https://192.168.0.10:8000). Have fun!

# Extensions 

## Distance sensor
I've added a distance sensor to this project. The distance is based on sonar and the 'time-of-flight' principle. In order to make it work you need a (cheap) distance sensor such as [this one](https://www.kiwi-electronics.nl/ultrasonic-sensor-hc-sr04?search=distance%20sensor&description=true). 

## Line follower
You can make the RoboCar follow a line using optical sensors. The Raspberry Pi Foundation has a very [good] instruction(https://projects.raspberrypi.org/en/projects/rpi-python-line-following).

# Advanced: Computer Vision

## The car stops for a stop sign
I've written a small script that can be used to stop the car. It works by putting a stop sign in front of the car. (You can use a toy stop sign or, for lazy people, show a stop sign on your phone). In order to do this just install the scripts cv2_robot.py and the associated haar_cascade_stop.xml. 

This script makes use of OpenCV. You can find it's documentation [here](https://www.opencv.org). OpenCV is a large module with loads of possibilities and on my Github you can find a Jupyter Notebook on OpenCV with some example scripts. For the haar_cascade module you can find information [here](https://www.docs.opencv.org/2.4/modules/objdetect/doc/cascade_classification.html)

Installing OpenCV on a Raspberry can be hard and PyImageSearch made a nice instruction, which can be found [here](https://www.pyimagesearch.com/).

Use VNC for connecting to the raspberry pi desktop. (see below)

## Object identification

When you use VNC you can combine it with EdjeElectronics object identification for Raspberry Pi.  (see [here](https://github.com/EdjeElectronics/TensorFlow-Lite-Object-Detection-on-Android-and-Raspberry-Pi) for an example)

## Use VNC (for combination with AI)
An alternative is VNC (Virtual Network Computing). With VNC you can remotely control your Raspberry. Use this [tutorial](https://www.raspberrypi.org/documentation/remote-access/vnc/) to install VNC on both your device and the Raspberry. Make sure you have a VNC account and are logged in on both devices. It's important to change the desktop resolution to maximum value. (an instruction can be found [here](https://pimylifeup.com/raspberry-pi-screen-resolution/).

# Ideas / Backlog
- line following sensor
- distance detection using sonar
- measuring velocity, x,y-coordinates etc
- voice commands