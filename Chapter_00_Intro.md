# Quick Start with Arduino IDE

In this section, you will learn how to configure Arduino IDE to use the UNIT PULSAR C6 development board, based on the ESP32 microcontroller.

<div align="center">

  <img src="resources/img/intro/c6.png" width="550px" alt="Development Board">

  <p><em>Development Board</em></p>
</div>

# Installing the Board Package

Open the **File > Preferences** menu or press the **Ctrl + comma** shortcut.

In **Additional boards manager URLs**, copy and paste the following link:

```json
https://raw.githubusercontent.com/UNIT-Electronics/Uelectronics-ESP32-Arduino-Package/main/package_Uelectronics_esp32_index.json
```

<div align="center">

  <img src="resources/img/intro/ad-1.png" width="550px" alt="Development Board">

  <p><em>Development Board</em></p>
</div>

*Additional boards manager URLs menu*

Once you add the URL, press **OK** until all windows are closed.

<div align="center">

  <img src="resources/img/intro/ad-2.png" width="550px" alt="Development Board">

  <p><em>Development Board</em></p>
</div>

*Additional boards manager URLs submenu*

# Installing the Development Board

Open the **Boards Manager** menu, search for **UNIT Electronics**, and install the ESP32 package.

<div align="center">

  <img src="resources/img/intro/ad-3.png" width="550px" alt="Development Board">

  <p><em>Development Board</em></p>
</div>

To select your development board, open the **Tools > Board > UNIT Electronics ESP32** menu.

<div align="center">

  <img src="resources/img/intro/ad-4.png" width="550px" alt="Development Board">

  <p><em>Development Board</em></p>
</div>

# UNIT Pulsar C6 Test

We will test the board with a program designed to control the WS2812 RGB LED. To continue successfully, you need to install the **Adafruit NeoPixel** library. The following steps explain how to do it.

- Press the **Ctrl + Shift + I** shortcut.
- Search for the **Adafruit NeoPixel** library.
- Install the library.

<div align="center">

  <img src="resources/img/intro/ad-5.png" width="550px" alt="Development Board">

  <p><em>Development Board</em></p>
</div>

Copy and paste the following code:

```arduino
#include <Adafruit_NeoPixel.h>

#define PIN 8

Adafruit_NeoPixel strip = Adafruit_NeoPixel(1, PIN, NEO_GRB + NEO_KHZ800);

void setup() {
  strip.begin();
  strip.setPixelColor(0, 133, 180, 199); // Set the LED to blue
  strip.show();
}

void loop() {
  // Put your main code here, to run repeatedly:
}
```

# Pinout

It is important to understand the pin distribution of the UNIT Pulsar C6 development board.

For example, in the previous test code, **GPIO8** is assigned to the built-in NeoPixel LED on the development board.

[Pinout PDF](https://uelectronics.com/wp-content/uploads/2025/05/PULSAR-ESP32-C6-Pinout.pdf)