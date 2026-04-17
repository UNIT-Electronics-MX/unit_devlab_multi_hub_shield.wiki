# Chapter: Modules and Interfaces

This chapter documents the main functional sections of the DevLab Multi Hub Shield, including relay modules, display hub, MikroBus compatibility, board assignment, PWM, tone buzzer, and QWIIC/DevLab connectors.

## Relay Modules

The shield includes 2 relay channels for switching external loads.

- Channel 1: Independent relay control line.
- Channel 2: Independent relay control line.
- Use case: Switching lamps, motors, and low-frequency AC/DC loads through isolated control.
- Recommendation: Always verify relay voltage/current limits before connecting loads.

## Hub to Display

The display hub section is designed for visual feedback and interface output.

- I2C OLED support (128x64).
- TFT display integration support.
- Intended for menus, telemetry, sensor values, and debug status.

## MikroBus Section

The board includes MikroBus-compatible expansion area for click-style modules.

- Dual MikroBus footprint support on the shield.
- Access to common signals such as power, analog, UART, SPI, and I2C.
- Useful for rapid testing with communication, sensing, and control modules.

## Board Assignment (Compatibility Zones)

Based on the pinout distribution image, the shield is segmented by compatibility zones:

- Zone 1-2: MikroBus format.
- Zone 3: Feather format.
- Zone 4: Pi Pico format.
- Zone 5: Devkit V4 format.
- Zone 6: Pulsar/Nano format.
- Zone 7: XIAO/QT format.
- Zone 8: UNIT CH340E format and dedicated signal breakout.

Note: Use the silkscreen labels and the pinout image as the reference before plugging any board.

## PWM Modules

The shield provides 2 PWM channels for signal generation and actuator control.

- Suitable for dimming LEDs and controlling speed on compatible drivers.
- Can also be routed to servo or modulation-based modules when voltage levels are compatible.

## Tone Buzzer

A PWM buzzer is available for audio notifications.

- Generates alert tones, feedback beeps, and simple sound patterns.
- Controlled from PWM-capable GPIO pins.

## QWIIC / DevLab Connectors

The DevLab ecosystem includes JST 1 mm connectors with QWIIC/STEMMA-compatible signaling.

- Multiple connector groups for modular peripherals.
- I2C bus-oriented expansion for sensors and small displays.
- Supports easy plug-and-play wiring for fast prototyping.

## Integration Tips

- Start with one module at a time and validate power rails first.
- Avoid mixing 3.3 V and 5 V peripherals unless level compatibility is confirmed.
- Confirm bus addresses on I2C devices to avoid conflicts.
- Use the pinout diagram as the primary wiring reference.