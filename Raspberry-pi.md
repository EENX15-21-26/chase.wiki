## SSH
ssh ubuntu@<ip på pien> 

Om man har xserver installerat (ubuntu eller macosx) så kan man köra

mac: 
ssh -Y ubuntu@<ip på pien> 

ubuntu:
ssh -X ubuntu@<ip på pien> 

Då öppnas GUI applikationer på den datorn man kör ifrån

lösenord: chase1234

## Utveckling
Använd VSCode och använd SSH 
https://code.visualstudio.com/docs/remote/ssh-tutorial

## Stänga av och starta om
sudo shutdown -h now (vänta sedan på att den är helt avstängd)
sudo reboot

Stäng gärna av korrrekt så att den inte blir korrupt!!

## OS
Ubuntu server 20.04 32 bitar https://ubuntu.com/download/raspberry-pi

Ingen desktop än så länge endast ssh

## Wifi
https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi#3-wifi-or-ethernet

## OpenCV
installerat via sudo install python3-opencv

Kan vara värt att builda från source, kanske går snabbare då!

## Anteckningar från installation (Få kameran att fungera)(BEHÖVS endast göras vid nyinstallation!!!):
Följ denna guide för att få igång kameran, (Lägg märke till SET(CMAKE_SHARED_LINKER_FLAGS "-Wl,--no-as-needed") först så att du slipper builda två gånger.

https://zengliyang.wordpress.com/2021/01/04/raspberry-pi-4b-ubuntu-20-04-camera/

Ej säker om dessa hade betydelse:
sudo apt-get install libraspberrypi0 libraspberrypi-dev libraspberrypi-doc libraspberrypi-bin 

Se även:
https://github.com/waveform80/picamera/issues/334