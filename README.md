# GPS home direction

Firmware for a small Arduino device with a physical needle that is meant to point back to
a saved home location.

## Status: early prototype

Only the first building block exists so far: a **compass-driven pointer**. The firmware
reads a magnetometer and turns a servo against the device's rotation, so a needle on the
servo keeps pointing in the same compass direction while the device is turned.

There is no GPS code yet. The firmware does not read a position and does not store a home
point.

## How the current code works

1. Read the heading (azimuth, 0-360 degrees) from a QMC5883L compass, with smoothing.
2. If the heading changed by more than 1 degree, move the servo to `180 - heading`.
3. A hobby servo only covers 180 degrees, so for headings between 180 and 270 the needle
   parks at one end of its travel, and between 270 and 360 at the other end.

The heading is also printed to the serial port (9600 baud) for debugging.

## Hardware

| Part | Connection |
|---|---|
| Arduino Nano (ATmega328) | PlatformIO board `nanoatmega328` |
| QMC5883L compass module | I2C (SDA / SCL) |
| Hobby servo | Signal on pin D2 |

## Build and flash

The project uses [PlatformIO](https://platformio.org/). The libraries
(`QMC5883LCompass`, `Servo`) are downloaded automatically.

```
pio run -t upload
```

## What is missing

- Reading a position from a GPS module.
- Saving the home position.
- Computing the bearing from the current position to home and feeding it to the pointer
  instead of a fixed compass direction.
