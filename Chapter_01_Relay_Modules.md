# Chapter 01: Relay Modules

The DevLab Multi Hub Shield includes 2 relay channels for switching external loads.

## What It Does

It provides a dedicated 5V supply to power the relay coils, while the logic supply is aligned with the microcontroller's I/O voltage (3.3V or 5V). The module accepts digital control signals to activate the relays, and the relay contacts are designed with normally open (NO) and normally closed (NC) configurations, offering versatile switching options.

## Typical Uses

- Home Automation
- IoT Projects
- Automated Irrigation
- Testing and Laboratory
- Robotics and Mechatronics
- Smart Agriculture
- Security and Alarm Systems
- Education and Demonstrations

## Notes

- This relay module are energized with a control input of **LOW** (0V) signal.
- The expected behavior of the relay module is:
  - Input Signal Low - Relay Coils Energized
  - Input Signal High - Relay Coils Not Energized
  
## Arduino IDE

``` 
int IN_PIN  = 4;  // Digital pin where the IN pin is connected
int T = 1000;     // Interval in milliseconds

void setup() {
  // Initialize the pin as an output
  pinMode(IN_PIN, OUTPUT);

  // Initialize the Serial port at 9600 baud
  Serial.begin(9600);
  while (!Serial) ;
}

void loop() {
  // --- LOW (Relay ON) ---
  digitalWrite(IN_PIN, LOW);
  Serial.print("NO: On ");
  Serial.println("NC: Off");
  delay(T);

  // --- HIGH (Relay OFF) ---
  digitalWrite(IN_PIN, HIGH);
  Serial.print("NO: Off ");
  Serial.println("NC: On");
  delay(T);
}

```