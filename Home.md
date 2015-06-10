Welcome to the FastLED_Rotary_Encoder wiki!

Rotary Encoders are great if you want precise settings.

Compared to potentiometers they have the benefit, that the assignment of a value is much faster.
An analogRead of a pot takes about 110µsec and during this time the program cannot proceed.
Rotary Encoder counts are triggered with Interrupts. Make sure that the Interrupt routine is as short as possible, otherwise you will loose the time benefit.

There are many so ways to do this: http://playground.arduino.cc/Main/RotaryEncoders

Another interesting feature might be that also the encoder signal of a DC motor can be used (e.g. the faster the motor turns the brighter the animation gets).


This sketch is the basics what you need. The encoder shows values from 0..10. Only when the knob is turned and the value is changed it triggers a new effect.


`/*`
`Read regular Rotary Encoder`
`This sketch can also be used for motors with Hall sensors`

`Interrupts:`
`Board         int.0 int.1 int.2 int.3 int.4 int.5 `
`Uno, Ethernet   2     3         `
`Mega2560        2     3    21    20     19   18 `

`For two Hall Sensors / two Motors / two Rotary Encoders a Mega2560 or Teensy 3.1 is needed!`
`J.Bruegl, June 2015`
`*/`

`#define encoder0PinA_M1 2                    // Encoder A`
`#define encoder0PinB_M1 3                    // Encoder B`
`volatile int encoder0Pos_M1 = 0;             // also negative values`
`byte count = 0;`
`byte lastCount = 0; `
`#define MAX_ENCODER_VAL  10                  // defines how many steps the encoder shall deliver`
                                             `// e.g. 0..10`

`void setup () {`
  `pinMode(encoder0PinA_M1, INPUT);`
  `pinMode(encoder0PinB_M1, INPUT);`
  `digitalWrite(encoder0PinA_M1, HIGH);       // use internal pull-ups`
  `digitalWrite(encoder0PinB_M1, HIGH);  `
  `attachInterrupt(1, doEncoderA_M1, CHANGE); // encoder pin on interrupt 0 (pin  2)`
  `attachInterrupt(0, doEncoderB_M1, CHANGE); // encoder pin on interrupt 1 (pin  3) `
  
  `Serial.begin(115200);`
`}`

`void loop()      {`

`// set the upper and lower limits for counting `
      `if (encoder0Pos_M1 > MAX_ENCODER_VAL)            // this limits the encoder max value `
          `encoder0Pos_M1 = MAX_ENCODER_VAL;`
  
      `if (encoder0Pos_M1 < 0)                          // this limits the encoder max value `
          `encoder0Pos_M1 = 0;`

      `count = encoder0Pos_M1;`
      `bool trigger = 0;`
      `if (count != lastCount) trigger = 1;            // if it's changed, trigger the different events`

   `switch (count)  {`
 
     `case 0:`
       `if (trigger) {`
       `Serial.println("ZERO");`
       `// put here your light effect`
       `}`
     `break; `

     `case 1:`
       `if (trigger) {`
       `Serial.println("ONE");`

       `}`
     `break; `

     `case 2:`
       `if (trigger) {`
       `Serial.println("TWO");`
     
       `}`
     `break; `

     `case 3:`
       `if (trigger)  {`
       `Serial.println("THREE");`
     
       `}`
     `break; `

     `case 4:`
       `if (trigger)  {`
       `Serial.println("FOUR");`

       `}`
     `break; `

     `case 5:`
      `if (trigger)  {`
      `Serial.println("FIVE");`

       `}`
     `break; `

     `case 6:`
       `if (trigger) {`
       `Serial.println("SIX");`

       `}`
     `break; `

     `case 7:`
       `if (trigger)  {`
       `Serial.println("SEVEN");`

       `}`
     `break; `

     `case 8:`
       `if (trigger)  {`
       `Serial.println("EIGHT");`

       `}`
     `break; `

     `case 9:`
       `if (trigger)  {`
       `Serial.println("NINE");`

       `}`
     `break; `

     `case 10:`
       `if (trigger)  {`
       `Serial.println("TEN");`

       `}`
     `break; `
   `}`

   `lastCount = count;        // reset the counter`
   `trigger = 0;              // and re-arm the trigger  `

     `delay(30);`
`}`
 
 `//-----------------------------------------------------------------------------------------------------`
`void doEncoderA_M1(){`

`if (digitalRead(encoder0PinA_M1) == HIGH) {      // look for a low-to-high on channel A`
   `if (digitalRead(encoder0PinB_M1) == LOW) {    // check channel B to see which way encoder is turning`
     `encoder0Pos_M1 = encoder0Pos_M1 + 1;   }    // CW`
      `else {`
      `encoder0Pos_M1 = encoder0Pos_M1 - 1;  }    // CCW`
   `}`

`else  {                                          // must be a high-to-low edge on channel A                                      `
   `if (digitalRead(encoder0PinB_M1) == HIGH) {   // check channel B to see which way encoder is turning  `
     `encoder0Pos_M1 = encoder0Pos_M1 + 1;    }   // CW`
      `else {`
     `encoder0Pos_M1 = encoder0Pos_M1 - 1;    }   // CCW`
      `}`
  `}`
`void doEncoderB_M1(){`


`if (digitalRead(encoder0PinB_M1) == HIGH) {      // look for a low-to-high on channel B`
   `if (digitalRead(encoder0PinA_M1) == HIGH) {   // check channel A to see which way encoder is turning`
     `encoder0Pos_M1 = encoder0Pos_M1 + 1;    }   // CW`
      `else {`
     `encoder0Pos_M1 = encoder0Pos_M1 - 1;    }   // CCW`
   `}`



`else {                                           // Look for a high-to-low on channel B`
    `if (digitalRead(encoder0PinA_M1) == LOW) {   // check channel B to see which way encoder is turning  `
     `encoder0Pos_M1 = encoder0Pos_M1 + 1;    }   // CW`
      `else {`
     `encoder0Pos_M1 = encoder0Pos_M1 - 1;    }   // CCW`
     `}`
`} `
`//-------------------------------------------------------------------------------------------------------`





 

This sketch uses the Fire2012 from FastLED 3.1

   