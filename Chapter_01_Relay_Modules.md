# Chapter 01: Relay Modules

<div align="center">
  <img src="resources/img/relay/relaysection.png" width="550px" alt="Development Board">
  <p><em>Development Board</em></p>
</div>

# Introduction

The 2-Channel G6K-2G-Y-TR Relay Modules included in your UNIT DevLab: Multi Hub Shield work as a control bridge, enabling the control of high-load devices using low-power digital signals from your microcontroller. This makes them ideal for projects requiring signal protection, such as motor control, LED lamps, and other high-power applications.

# Key Technical Specifications

<div align="center">

| **Parameter**   |            **Description**                                       | **Min** |       **Max**      | **Unit** |
|:---------------:|:----------------------------------------------------------------:|:-------:|:------------------:|:--------:|
|      $V_{CC}$   | Operation Voltage                                                |   3.3   |   5.5              |    V     |
| $V_{Relay}$     | Input Voltage for the relay coils                                |    5    |   -                |    V     |
|    $I_{CC}$     | Maximum current per channel(Logic Input)                         |    2    |   15               |    mA    |
|      $V_C$      |         Maximum voltage to handle with the relay coils           |    -    |   30(DC)/125(AC)   |    V     |
|      $I_C$      |         Maximum current to handle with the relay coils           |    -    |   1(DC)/0.3(AC)    |    A     |

</div>

# Pinout

<div align="center">
  <img src="resources/img/relay/pinout.png" width="550px" alt="Development Board">
  <p><em>Pinout Relay Module</em></p>

<br/>

</div>

# Characteristics

- 2-channel PWM : Two independent channels for versatile control.
- 5V and 3.3V Logic : Compatible with 3.3V and 5V microcontrollers.
- Isolated signals : With a integrated optocoupler , your circuit is safe of overloads. 
- This relay module are energized with a control input of **LOW** (0V) signal.
  - The expected behavior of the relay module is:
    - Input Signal Low - Relay Coils Energized
    - Input Signal High - Relay Coils Not Energized

# Safety Considerations

- Ensure that the power supply has the correct voltage and current
- Do not exceed the maximum values of module specifications
- Ensure of relays($ Pin \, Relay \, Power \, Input $ )always be energized with a 5 V source, for ensure a right funcionality
- The VCC pin of each module, must be connected to the same logic level of the microcontroller that you use:
  - If you use a microcontroller with 5V, logic signal  connect $V_{CC}$ to 5 V
  - If you use a microcontroller with 3.3 V logic signal, connect $V_{CC}$ to 3.3 V

# Use Examples 

### Connections
The next picture indicates how to connect all the needle wires for work with the relay module of the shield with the example codes listed under in arduino or micropython language.

It's very important to consider that the connector in the VIN it be setted to 3V3 connector, for microcontroller with the 3V3 working level.

<div align="center">
  <img src="resources/img/relay/relaymodule.png" width="550px" alt="Pin Connections">
  <p><em>Pin Connections</em></p>
</div>

### Relay Terminals
The connection of the relay terminals, are the next:
- COM (Common): This is the main input or reference terminal. The load voltage is connected here to be switched between the other points (NO and NC).

- NO (Normally Open): When the coil is de-energized, this terminal is physically disconnected from the COM terminal, leaving the circuit open. Once the coil is activated, the contact closes, allowing current to flow through this terminal.

- NC (Normally Closed): When the coil is OFF, this terminal is connected to the COM terminal, keeping the circuit closed by default. When an ON signal is received, the contact opens and the current stops flowing.

This program activates and deactivates a single-channel relay every second and prints the current state of the Normally Open (NO) and Normally Closed (NC) contacts to the serial console. As mentioned in the previous section, this relay module uses active-low logic. The relay is energized when the IN pin is low (0 V).

### Terminal uses 
Technical Application of Terminals
- NO (Normally Open) Usage: This configuration is used when the output device must remain de-energized by default and should only activate upon receiving a signal from the microcontroller.

- NC (Normally Closed) Usage: This configuration is used when the device is required to be permanently energized, only interrupting the circuit when the relay is triggered (e.g., in fail-safe mechanisms, security systems, or alarms).

```cpp 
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

This program activates a single-channel relay when you press the button,and the relay is deactivated, when you drop the button, and prints the current state of the Normally Open (NO) and Normally Closed (NC) contacts to the serial console. As mentioned in the previous section, this relay module uses active-low logic. The relay is energized when the IN pin is low (0 V).

```cpp
int IN_PIN  = 12;           // Digital pin where the IN pin is connected
int BUT_PIN = 13;           //Button pin for toggle the action of the relay
int LED_PIN = 14;           //LED Pin for visual effects of on/off behaviour

void setup() {
  // Initialize the pin as an output
  pinMode(IN_PIN, OUTPUT);
  pinMode(LED_PIN, OUTPUT);
  pinMode(BUT_PIN,INPUT_PULLUP);
  digitalWrite(IN_PIN, HIGH);
  // Initialize the Serial port at 9600 baud
  //Serial.begin(115200);
  //while (!Serial) ;
}

void loop() {
  if(digitalRead(BUT_PIN) == LOW){
  // --- LOW (Relay ON) ---
  digitalWrite(IN_PIN, LOW);
  digitalWrite(LED_BUILT, HIGH);
  //Serial.print("NO: On ");
  //Serial.println("NC: Off");
  }else{
  // --- HIGH (Relay OFF) ---
  digitalWrite(IN_PIN, HIGH);
  digitalWrite(LED_BUILT, LOW);
  //Serial.print("NO: Off ");
  //Serial.println("NC: On");
  
  }
  

  
}
``` 

This program activate a single-channel relay when the user introduce a 1 in the serial monitor, and deactivate the relay when introduce a 0 in the serial monitor.

```cpp 
const int IN_PIN  = 4;                        // Digital pin where the IN pin is connected
const int T = 1000;                           // Interval in milliseconds
bool relayState = HIGH;                       //Turn off by default
unsigned long previousMillis = 0;             
const long interval = 2000;                   // ON/OFF Timer
int cycleCount = 0;                           //Cycle count


void setup() {
  // Initialize the Serial port at 115200 baud
  Serial.begin(115200);
  while (!Serial) ;

  // Initialize the pin as an output
  pinMode(IN_PIN, OUTPUT);

  digitalWrite(IN_PIN,relayState);
  Serial.println("Sistema de Control de Relevador Iniciado...");
  Serial.println("Envíe '1' para encender, '0' para apagar.");

}

void loop() {
  //Encendido por terminal serial
  if (Serial.available() > 0) {
    char command = Serial.read();
    if (command == '1') {
      activateRelay(LOW);
    } else if (command == '0') {
      activateRelay(HIGH);
    }
  }
  /*
  unsigned long currentMillis = millis();
  if (currentMillis - previousMillis >= interval) {
    previousMillis = currentMillis;
    relayState = !relayState;
    activateRelay(relayState);
  }
  */
}

void activateRelay(bool state) {
  digitalWrite(IN_PIN, state);
  if (state == LOW) {
    cycleCount++;
    Serial.print("Relevador ACTIVO. Ciclo nro: ");
    Serial.println(cycleCount);
  } else {
    Serial.println("Relevador INACTIVO.");
  }
}
```
## MicroPython
This program activates and deactivates a single-channel relay every second and prints the current state of the Normally Open (NO) and Normally Closed (NC) contacts to the serial console. As mentioned in the previous section, this relay module uses active-low logic. The relay is energized when the IN pin is low (0 V).

```python
# --------------------------------------------------
# Relay Blink with On/Off Messages
# --------------------------------------------------

import utime
from machine import Pin

# ————— Configuration —————
RELAY_PIN = Pin(14, Pin.OUT)   # GPIO pin for the relay
ON_TIME   = 500               # ON duration in milliseconds
OFF_TIME  = 1500              # OFF duration in milliseconds

# Initialize state
last_tick = utime.ticks_ms()
relay_on  = False
RELAY_PIN.value(1)  # Start with relay OFF (HIGH = OFF for active LOW)

# ————— Main loop (non‑blocking) —————
while True:
    now = utime.ticks_ms()

    if not relay_on and utime.ticks_diff(now, last_tick) >= OFF_TIME:
        relay_on   = True
        last_tick  = now
        RELAY_PIN.value(0)  # LOW = Relay ON (active LOW)
        print("NO: On NC: Off")

    elif relay_on and utime.ticks_diff(now, last_tick) >= ON_TIME:
        relay_on   = False
        last_tick  = now
        RELAY_PIN.value(1)  # HIGH = Relay OFF (active LOW)
        print("NO: Off NC: On")

    # Other tasks can be performed here without blocking

```

This program activates a single-channel relay when you press the button,and the relay is deactivated, when you drop the button, and prints the current state of the Normally Open (NO) and Normally Closed (NC) contacts to the serial console. As mentioned in the previous section, this relay module uses active-low logic. The relay is energized when the IN pin is low (0 V).

```python
import sys
import select
from machine import Pin

# ————— Configuration —————
RELAY_PIN = Pin(12, Pin.OUT)   				# GPIO pin for the relay
BUTTON_PIN = Pin(13,Pin.IN,Pin.PULL_UP)		# GPIO pin for the button, with Pull UP interno
LED_PIN = Pin(14,Pin.OUT)					# GPIO pin for the led

# Initialize state
relay_on  = False
RELAY_PIN.value(1)  				# Start with relay OFF (HIGH = OFF for active LOW)

# ————— Main loop (non‑blocking) —————
while True:
    #Relay ON
    if boton.value() == 0:  # Con PULL_UP, presionado = 0
        RELAY_PIN.value(0)
        LED_PIN.value(1)
        print("NO: Off NC: On")
    #Relay OFF
    else 
        RELAY_PIN.value(1)  # HIGH = Relay OFF (active LOW)
        LED_PIN.value(0)
        print("NO: Off NC: Off")

    # Other tasks can be performed here without blocking
```

This program activate a single-channel relay when the user introduce a 1 in the serial monitor, and deactivate the relay when introduce a 0 in the serial monitor.

```python
# --------------------------------------------------
# Relay Blink with On/Off read from terminal Serial
# --------------------------------------------------

import utime
from machine import Pin

# ————— Configuration —————
RELAY_PIN = Pin(14, Pin.OUT)   # GPIO pin for the relay
ON_TIME   = 1000               # ON duration in milliseconds
OFF_TIME  = 1500               # OFF duration in milliseconds
PREVIOUS_TIME = 0;
# Initialize state
last_tick = utime.ticks_ms()
relay_on  = False
RELAY_PIN.value(1)  # Start with relay OFF (HIGH = OFF for active LOW)

# ————— Main loop (non‑blocking) —————
while True:
    now = utime.ticks_ms()

    # Comprobamos si hay caracteres esperando en el buffer de entrada
    res = select.select([sys.stdin], [], [], 0)
    
    if res[0]:
        # Leemos un carácter de la consola
        char = sys.stdin.read(1)
        print(f"Recibiste: {char}")
    if not relay_on and utime.ticks_diff(now, last_tick) >= OFF_TIME:
        relay_on   = True
        last_tick  = now
        RELAY_PIN.value(0)  # LOW = Relay ON (active LOW)
        print("NO: On NC: Off")

    elif relay_on and utime.ticks_diff(now, last_tick) >= ON_TIME:
        relay_on   = False
        last_tick  = now
        RELAY_PIN.value(1)  # HIGH = Relay OFF (active LOW)
        print("NO: Off NC: On")


    



```