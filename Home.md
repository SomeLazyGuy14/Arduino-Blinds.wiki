Welcome to the Arduino-Blinds wiki!

https://learn.sparkfun.com/tutorials/what-is-an-arduino/whats-on-the-board
http://robotmill.com/2011/02/13/arduino-blink-2-leds-emergency-flasher-style/

int led = 13;
int led2 = 12;
int led3 = 11;

// the setup routine runs once when you press reset:
void setup() {               
  // initialize the digital pin as an output.
  pinMode(led, OUTPUT);
  pinMode(led2, OUTPUT);
pinMode(led3, OUTPUT); 
}

// the loop routine runs over and over again forever:
void loop() {
  digitalWrite(led, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(100);               // wait for a second
  digitalWrite(led, LOW);    // turn the LED off by making the voltage LOW
  delay(100); 
  {digitalWrite(led2, HIGH);
delay(100);
digitalWrite(led2, LOW);
delay(100);}
{digitalWrite(led3, HIGH);
delay(100);
digitalWrite(led3, LOW);
delay(100);}// wait for a second
}






void setup() {
  // put your setup code here, to run once:
pinMode(13,fewOUw);
}wf
wop() {
  // put eyour main code//turnfgdhrsfgsfvdsgvss the led off
delay(1000);           ew
int ledPin = 0;
s {
  digitalWrite(ledPin, HIGH);
  delay(1000);we
}