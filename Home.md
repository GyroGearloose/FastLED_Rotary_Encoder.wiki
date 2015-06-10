Welcome to the FastLED_Rotary_Encoder wiki!

Rotary Encoders are great if you want precise settings.

Compared to potentiometers they have the benefit, that the assignment of a value is much faster.
An analogRead of a pot takes about 110µsec and during this time the program cannot proceed.
Rotary Encoder counts are triggered with Interrupts. Make sure that the Interrupt routine is as short as possible, otherwise you will loose the time benefit.

There are many so ways to do this: http://playground.arduino.cc/Main/RotaryEncoders

Another interesting feature might be that also the encoder signal of a DC motor can be used (e.g. the faster the motor turns the brighter the animation gets).


This sketch is the basics what you need. The encoder shows values from 0..10. Only when the knob is turned and the value is changed it triggers a new effect.
[Encoder_Reading_w_Trigger_on_Change.ino](https://github.com/GyroGearloose/FastLED_Rotary_Encoder/blob/master/Encoder_Reading_w_Trigger_on_Change.ino)
 

This sketch uses the Fire2012 from FastLED 3.1.

   