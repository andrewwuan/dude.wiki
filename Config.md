**audio jack sound:**

sudo modprobe snd_bcm2835

sudo amixer cset numid=3 1

sudo reboot


**usb speaker:**

lsusb

alsamixer

arecord -l

arecord -D plughw:1,0 test.wav


**linksssssssssssssssssssssssssssss:**

https://code.google.com/p/python-weather-api/

