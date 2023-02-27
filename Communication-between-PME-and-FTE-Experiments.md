## Testing: Pinout Setup

Both PME board and FTE board:
* Input Voltage (either 5V or 3V board-to-board) into USB connector or USB pin
* Ground into GND pin

* Connect desired Digital output pin on the PME board (marked 9 through 13 on the Feather M0) to desired Digital input pin on the FTE board (also marked 9 through 13), taking note of the pin numbers used

## Code Setup

**PME Board**
* In Setup: use pinMode(outPin, OUTPUT); function to configure digital output pin ("outPin" is the output pin number (9-13), "OUTPUT" marks the pin to be configured as an output)
* In Loop: use digitalWrite(outPin, HIGH); function to send a voltage to the FTE board, triggering FTE function ("HIGH" directs the board to send a 3.3V signal; "LOW" in its place would direct the board to send a 0V signal, which is presumably not desirable)

**FTE Board**
* In Setup: for testing purposes, use Serial.begin(9600) to open a serial monitor to allow tester to verify whether the PME board is sending the correct signal (will display 1 in the serial monitor for high, 0 for low). For all purposes, use pinMode(inPin, INPUT); function to configure digital input pin ("inPin" is the input digital pin number used on the FTE board, "INPUT" marks the pin to be configured as an input)
* In Loop: use digitalRead(inPin) to store the value of the signal sent. As noted before, a "1" marks a HIGH signal and a "0" marks a LOW signal. This can be assigned to a variable and used to trigger operation of the FTE board.

## Relevant Code
### Digital Send
```
int sendPin = 12;

void setup() {
   // put your setup code here, to run once:
   // Sets the desired output pin (12, in this case) as an output
   pinMode(sendPin, OUTPUT);
}

void loop() {
   // put your main code here, to run repeatedly:
   // Alternates between sending a HIGH and a LOW signal every one second
   digitalWrite(sendPin, HIGH);
   delay(1000);
   digitalWrite(sendPin, LOW);
   delay(1000);
}
```
### Digital Read
```
int inPin = 12;

void setup() {
   // put your setup code here, to run once:
   Serial.begin(9600);
   // Configures the internal LED on the Feather M0 to trigger an output signal
   pinMode(inPin, INPUT);
   // Configures the internal LED on the Feather M0 to trigger an output signal
   pinMode(LED_BUILTIN, OUTPUT);
}

void loop() {
   // put your main code here, to run repeatedly:
   // Reads the input signal on the input pin and assigns it to a variable
   int sensedValue = digitalRead(inPin);
   // Prints the input signal to be verified by a tester
   Serial.println(sensedValue);
   // Triggers an LED on the board to blink when a HIGH signal is received
   if(sensedValue > 0) {
      digitalWrite(LED_BUILTIN, HIGH);
   }
   else {
      digitalWrite(LED_BUILTIN, LOW);   
   }
}
```