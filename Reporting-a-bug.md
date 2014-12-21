This page is for referencing how to report a bug. Very often I get a message by email or by text stating that something is not working. This is great feedback and I appreciate the fact that you are not just giving up on something that does not work however, as uspeech is still fairly experimental it would be helpful if you attach the following to your bug report:

* The code you are using. If its an example just give me the example name.
* The version number e.g ```v4.2.2```;
* A text dump of the output: 
`````
void setup(){
    Serial.begin(9600);
}
void loop(){
    Serial.println(analogRead(A0));
}
`````
* Preferably some output from ```debug_uSpeech``` regarding calibration.

Hi I'm joel urtubia, from chile
I'm very new in Arduino, also I've test library uspeech, but didn't work, i have a arduino mega 2560 and micropone, and microphone it's work , this is the output in the first code

106
106
106
107
106
106
106
106
106
106
106
106
106

I don't find the version , only appears this into "uspeech.h" file

 uspeech v.4.x.x
 2012-2014 Arjo Chakravarty
very sorry




3 -

ùCalibrating
Calibrated at 8184
Ready
uSpeech debug tool--------
 Press 'f' if you wish to calibrate/check the f algorithm (micPower)
 Press 'p' if you wish to calibrate/check the getPhoneme
 Press 'v' if you wish to calibrate/check the volume of your microphone
 Press 'c' if you wish to calibrate/check the coeff

I've put v, but nothing happening

autoscroll is checked and select "no line ending"
please help me to find what happening, 
thanks !!!, apreciated your help