There are two ways to interact with program for the simpleAC you can use wither visual studio code or the arduino IDE. Below we will go through the installation and setup of both.

## Development environment.
* [VS Code](https://github.com/clarketronics/SimpleAC/wiki/Software:#vs-code-visual-studio-code)
* [Arduino IDE](https://github.com/clarketronics/SimpleAC/wiki/Software:#arduino-ide)

## VS Code (Visual studio code)
1. Download the VS Code installed from [here.](https://code.visualstudio.com/download)
2. Run the installer, default options are fine.
3. Launch VS Code.
4. In the left bar click the "Extensions" tab.
5. In the serach box type "platformio", select "PlatformIO IDE" and click "Install".
6. Exit VS Code.
7. Download and install Git from [here.](https://git-scm.com/downloads)
8. Download and install the Arduino IDE from [here.](https://www.arduino.cc/en/software)
9. Download the latest simpleAC code from [here](https://github.com/clarketronics/SimpleAC) by selecting code then .zip.
10. Extract the zip to a folder of your choosing. 
11. Open VS Code.
12. Select "PlatformIO" from the left menu and click "Open Project".
13. Navigate to where you extracted the zip in step 10.
14. Select "Yes, I trust the authors".
15. Plug the simpleAC / Pro Micro 3.3v into your PC.
16. Go to the start menu, navigate to device manager and under "Ports (COM & LPT)" there will be a "USB Serial Device(COMx).
17. Take note of the COM number.
18. Back in VS Code the "platformio.ini" change the line `monitor_port = COM12` to the COM port you found in step 16.
19. Press "Ctrl + Alt + U" on your keyboard to upload.
20. If debug is enabled press "Ctrl + Alt + S" to open the serial monitor.

## Arduino IDE