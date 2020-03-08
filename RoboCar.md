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
 
# Ideas / Backlog
- line following sensor
- object identification with camera (see [here](https://github.com/EdjeElectronics/TensorFlow-Lite-Object-Detection-on-Android-and-Raspberry-Pi) for an example)
- some autonomy for the car (way finding /GPS)
- distance detection using sonar
- measuring velocity, x,y-coordinates etc

## Software OLD - the 1st version of the software

You can find the python script under code. 

I've made the first version of the script using the following python modules:
* gpiozero - to control the engines. Find the module [here](https://gpiozero.readthedocs.io/en/stable/api_boards.html#robot).
* pynput - for keyboard input/commands. Find the module [here](https://pynput.readthedocs.io/en/latest/keyboard.html).
* picamera - to control the camera. Find the module [here](https://picamera.readthedocs.io/en/release-1.13/)
* time.sleep - a commonly used module.

### VNC
Use this [tutorial](https://www.raspberrypi.org/documentation/remote-access/vnc/) to install VNC on both your device and the Raspberry. Make sure you have a VNC account and are logged in on both devices. It's also important to change the desktop resolution to maximum value. (an instruction can be found [here](https://pimylifeup.com/raspberry-pi-screen-resolution/)

For this project I use VNC because it has a low latency. I've also tried VLC, but with VLC latency was about 2-3 sec which is too much for our purpose.
Install the python script on your raspberry. Start VNC from your laptop/tablet and make a connection with the raspberry. Run the script. You can use your keyboard (with keys f, b, l,r) to control the car. Have fun! 

