#Introduction
uSpeech is not for the feint-hearted. It is a limited voice recognition software for the AVR and a fair deal of patience will be required for your first project.
#Calibrating
In the ```void setup()``` function you will notice a lot of code related to calibration. A full tutorial video is available [here](http://www.youtube.com/watch?v=BctPULWywYY). In case video cuts off, or you are behind some firewall here is whats going on: Firstly, µSpeech needs to be calibrated for every microphone and pre-amp. In its most basic form, this involves the volume of the microphone. Using the  ```debug_uspeech``` sketch in the ```examples>installation``` submenu we upload it to the Arduino. Open up serial monitor, and you will see something like:
```
uSpeech debug tool--------
 Press 'a' if you wish to calibrate/check the f algorithm
 Press 'b' if you wish to calibrate/check the getPhoneme
 Press 'c' if you wish to calibrate/check the volume of your microphone
 Press 'd' if you wish to calibrate/check the coeff
```
To start with we play around with the volume of our microphone. So one sends the character 'c' to uSpeech. You will see a stream of numbers. While you are silent these numbers will be less than a certain threshold. Once you start talking into your microphone the numbers will cross a certain threshold. It is for you to estimate what this threshold is and it varies from microphone to microphone.
Work in Progress-----