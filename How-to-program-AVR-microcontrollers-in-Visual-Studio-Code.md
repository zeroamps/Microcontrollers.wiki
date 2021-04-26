How to setup Windows 10 machine for programming AVR microcontrollers.

## Install MinGW
* Download [MinGW](http://www.mingw.org/) and install at least these these packages for using make.

![MingGW packages](https://github.com/chovanj/Microcontrollers/blob/master/Documents/Images/MinGWPackages.png)

* Update the Path environment variable.

![Windows 10 Path for MinGW](https://github.com/zeroamps/Microcontrollers/blob/master/Documents/Images/MinGWPath.png)

## Install Arduino IDE 1.8.9
* Download [Arduino IDE 1.8.9](https://www.arduino.cc/download_handler.php?f=/arduino-1.8.9-windows.exe) and update the Path environment variable for using avr-gcc, avrdude and other tools.

![Arduino IDE Path for Windows 10](https://github.com/zeroamps/Microcontrollers/blob/master/Documents/Images/ArduinoPath.png)

## Install Visual Studio Code
* Download [Visual Studio Code](https://code.visualstudio.com/) and install the C/C++ extension for writing code.

![C/C++ extension](https://github.com/zeroamps/Microcontrollers/blob/master/Documents/Images/VSCodeCCPPExtension.png)

## Test it
* Download one of AVR [examples](https://github.com/zeroamps/Microcontrollers) and then compile and upload it to your microcontrollers.