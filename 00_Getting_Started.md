# 00 Getting Started

## Overview

This section explains how to configure [Arduino IDE](https://www.arduino.cc/en/software) for the [UNIT Pulsar C6 development board](https://uelectronics.com/producto/unit-pulsar-esp32-c6/), which is based on the ESP32 microcontroller.

<div align="center">
  <img src="resources/img/getting_started/pulsar.jpg" width="420px" alt="UNIT Pulsar C6 development board">
  <p><em>UNIT Pulsar C6 development board</em></p>
</div>

## Library Installation

Open the **File > Preferences** menu, or press **Ctrl + comma**.

In **Additional Boards Manager URLs**, copy and paste the following URL:

```text
https://raw.githubusercontent.com/UNIT-Electronics/Uelectronics-ESP32-Arduino-Package/main/package_Uelectronics_esp32_index.json
```

<div align="center">
  <img src="resources/img/getting_started/menu-preferencias.png" width="700px" alt="Arduino IDE preferences menu">
  <p><em>Additional Boards Manager URLs field</em></p>
</div>

After adding the URL, press **OK** until all dialog windows are closed.

<div align="center">
  <img src="resources/img/getting_started/menu-preferencias-2.png" width="700px" alt="Arduino IDE additional boards manager URLs dialog">
  <p><em>Additional Boards Manager URLs dialog</em></p>
</div>

## Development Board Installation

Open the Boards Manager, search for **UNIT Electronics**, and install the ESP32 package.

<div align="center">
  <img src="resources/img/getting_started/boards-manager.png" width="700px" alt="Arduino IDE boards manager">
  <p><em>UNIT Electronics ESP32 package in Boards Manager</em></p>
</div>

To select the development board, open **Tools > Board > UNIT Electronics ESP32** and choose the UNIT Pulsar C6.

<div align="center">
  <img src="resources/img/getting_started/seleccion-tarjetas.png" width="700px" alt="Arduino IDE board selection menu">
  <p><em>UNIT Electronics ESP32 board selection menu</em></p>
</div>

## Test the UNIT Pulsar C6

The following test controls the onboard WS2812 RGB LED. Before uploading the sketch, install the **Adafruit NeoPixel** library.

Open the Library Manager with **Ctrl + Shift + I**, search for **Adafruit NeoPixel**, and install the library.

<div align="center">
  <img src="resources/img/getting_started/lib.png" width="320px" alt="Arduino IDE library manager with Adafruit NeoPixel">
  <p><em>Adafruit NeoPixel library in Library Manager</em></p>
</div>

Copy and paste the following code:

```c

#include <Adafruit_NeoPixel.h>

#define PIN 8

Adafruit_NeoPixel strip(1, PIN, NEO_GRB + NEO_KHZ800);

void setup() {
  strip.begin();
  strip.setPixelColor(0, 133, 180, 199);
  strip.show();
}

void loop() {
}

```

## Pinout

It is important to know the pin distribution on the UNIT Pulsar C6 development board. In the previous example, GPIO8 is used because it is connected to the onboard NeoPixel LED.

<div align="center">
  <img src="resources/img/pinout.png" width="700px" alt="UNIT Pulsar C6 pinout diagram">
  <p><em>UNIT Pulsar C6 pinout diagram</em></p>
</div>

---

<div align="center">

[◀ Previous: Home](Home) | [▲ Up](Home) | [Next: Board Assignment ▶](01_Board_Assignment)

</div>