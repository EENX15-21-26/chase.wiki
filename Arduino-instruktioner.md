## Allmänt arduino utveckling
Flytta libraries från arduino_code till libraries till Arduino/libraries så att Arduino IDE kommer åt dom.


## Uppdatering av chase_msgs till arduinon
Detta är endast nödvändigt om chase_msgs paketet ändras med hänsyn till meddelanden som används av arduino. Detta är för tillfället chase_msgs/ChaseArdunio.msg.

För att skapa chase_msgs skall du följa dessa steg i terminal


```
cd robothund/chase_ros_ws
catkin_make
source devel/setup.bash

cd ../..

mkdir temp_ros_lib
cd temp_ros_lib

rosrun rosserial_arduino make_libraries.py .
```

Gå sedan in i mappen temp_ros_lib/ros_lib och hitta mappen chase_msgs. Denna mappen skall sedan kopieras över i arduino_code/libraries/ros_lib för projektet. Den måste även kopiera över till Arduino/libraries/ros_lib (Ja det är bökigt....)

Radera sedan temp_ros_lib.

När rosserial version 0.9.2 blir tillgänglig via sudo apt install ros-noetic-rosserial och ros-noetic-rosserial-arduino, kan detta steget göras smidigare se: 
http://wiki.ros.org/rosserial_arduino/Tutorials/Adding%20Custom%20Message.

Anledningen till att det är bökigt är att 0.9.1 har en bugg https://github.com/ros-drivers/rosserial/issues/537, som är fixat men ej  är lätt tillgänglig.

Detta är lättare än att hålla på att builda rosserial från source.

## Allmänt servo
För att se hur man kopplar arduino shielden till servo och strömkälla:
[Arduino shield koppling](https://learn.adafruit.com/adafruit-16-channel-pwm-slash-servo-shield/shield-connections)

<p align="center">
 <img src="https://github.com/Logisig/robothund/blob/main/images/servoDriver.jpg" width="400">
</p>

Hur man laddar ner library man behöver för att styra samt hur man ställer in den. fungerade bättre för mig när jag ändrade setOscillatorFrequency till 25000000 i exempelkoden. [Arduino shield library](https://learn.adafruit.com/adafruit-16-channel-pwm-slash-servo-shield/using-the-adafruit-library)

Utvecklingsmiljön
[Arduino IDE](https://www.arduino.cc/en/software)