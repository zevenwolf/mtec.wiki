## Arduino

Atmel - Company that makes microcontroller on the arduino

Arduino - Open-source electronic prototyping platform allowing to create interactive electronic objects.

resistor - Resistors act to reduce current flow, and, at the same time, act to lower voltage levels within circuits.

Common Resistors

10k Resistor - Resistor commonly used for switches and analog sensors

220 ohm - You can use a resistor in this range to run in series with your led

Potentiometer - A potentiometer is an adjustable resistor which consists of a wiper that slides across a resistive strip to deliver an increase or decrease in resistance. For the arduino we normally want to use a 10k pot

capacitor - used to store electrical energy temporarily in an electric field

transistor - used to amplify or switch electronic signals and electrical power.

pinMode - used to setup digital input or output

digitalWrite - function that sets a pin to HIGH or LOW

HIGH - keyword used to turn on a pin or to check if voltage is flowing through a pin

LOW - keyword used to turn off a pin or the check if voltage is not flowing through a pin

digitalRead - function used to check if voltage is flowing through a pin

analogWrite - Can be used to light a LED at varying brightnesses or drive a motor at various speeds.

PWM - is a technique for getting analog results with digital means. Digital control is used to create a square wave, a signal switched between on and off. This on-off pattern can simulate voltages in between full on (5 Volts) and off (0 Volts) by changing the portion of the time the signal spends on versus the time that the signal spends off.

analogRead - This means that it will map input voltages between 0 and 5 volts into integer values between 0 and 1023.

RX(0)/TX(1) pins - hardware serial pins on the arduino. Remember not to connect any thing to these pins unless you are attaching another serial device. ie bluetooth module. If you wire these pins you will impede communication between the computer and the arduino

Baud rate - is the rate at which information is transferred in a communication channel. In the serial port context, "9600 baud" means that the serial port is capable of transferring a maximum of 9600 bits per second.

int - stores a 16-bit (2-byte) value. This yields a range of -32,768 to 32,767

float - Datatype for floating-point numbers, a number that has a decimal point. large as 3.4028235E+38 and as low as -3.4028235E+38. They are stored as 32 bits (4 bytes) of information.

boolean - A boolean holds one of two values, true or false. (Each boolean variable occupies one byte of memory.)

array - An array is a collection of variables that are accessed with an index number.


##Python

Variable - Representation of value, such as numbers, words, and boolean. Commonly an alphabetic character or a word. It represents some value represented in computer memory.
