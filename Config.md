**audio jack sound:**

sudo modprobe snd_bcm2835

sudo amixer cset numid=3 1

sudo reboot


**usb speaker:**

lsusb

alsamixer

arecord -l

arecord -D plughw:1,0 test.wav

**rec config**
in ~/.bashrc:
export AUDIODEVICE=hw1,0
export AUDIODRIVER=alsa

**linksssssssssssssssssssssssssssss:**

https://code.google.com/p/python-weather-api/

