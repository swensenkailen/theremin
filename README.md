# theremin

A hands-free theremin meant to send MIDI, built on a Raspberry Pi Pico (RP2040) in spring 2022 by Kailen Swensen and Will McDonald. Two Sharp IR distance sensors read your hands, four panel buttons give extra controls, and a 6.35 mm jack carries audio out. The repo holds the firmware, a bench test for each part, the KiCad wiring diagram with a proposed PCB, and 3D-printed brackets for the prototype enclosure.

## Where it stands

This was a prototype, and the repo shows it at that stage:

- **Main sketch** (`theremin.ino`): reads both distance sensors, smooths them and prints each hand's position over USB serial every 50 ms. The MIDI output named in its header is the next step and isn't in the sketch yet.
- **Bench tests**: each part was proven on its own first: sensor reading and calibration, the four buttons, and audio out.
- **Daisy port**: an open branch, `daisy-test` (PR #7), moves the instrument to Daisy hardware and libraries and generates a sine wave output.

There's no recorded demo yet.

## How it works

| Part | File | What it does |
|---|---|---|
| Distance sensors | `IrDistanceSensor.h` | Reads a Sharp GP2Y0A41SK0F on the Pico's 12-bit ADC, averages the last 3 samples taken at least 40 ms apart, and turns voltage into distance with a curve fitted to the sensor's datasheet (`distance = 12.472 * voltage ^ -1.068`). `IrDistanceSensor_Relative` scales that to 0 to 1 between a set low and high point, so each hand becomes a control value. |
| Buttons | `Buttons.h`, `button-test/` | Four 16 mm momentary panel buttons on pins 10 to 13, with a shorter debounce gap so quick presses and releases register. `Buttons.h` wraps the four into one class; it isn't wired into the main sketch yet. |
| Audio out | `audio-out-test/` | A frequency sweeper class on Arduino's `tone()`, with a settable range, step period and rate of change, sent to the audio jack. |
| Wiring and PCB | `docs/` | KiCad project with the as-built wiring diagram and a proposed PCB. |
| Enclosure | `enclosure/` | FreeCAD, STL and 3MF files for the button panel and USB-B panel mount brackets used in the cardboard prototype box. |

![wiring diagram](docs/schematic/schematic.png)

## Parts

- Raspberry Pi Pico (RP2040)
- 2x Sharp GP2Y0A41SK0F IR distance sensor
- 4x Adafruit 16 mm panel-mount momentary button
- 6.35 mm stereo audio socket
- USB-B panel mount, a cardboard project box and the printed brackets in `enclosure/`

## How to build

1. Install **Arduino IDE 2.0** (uploads failed on 1.8.16; 2.0.0 rc-6 fixed them) and the **Arduino Mbed OS RP2040** board package. The board is `arduino:mbed_rp2040:pico`.
2. For the button sketches, install the [Arduino Button library](https://github.com/ubugnu/Arduino/tree/master/Button).
3. Wire the parts as in the [wiring diagram](docs/README.md).
4. Open `theremin.ino` (or one of the test sketches in its own folder), upload it to the Pico, and open the serial monitor at 9600 baud to see the sensor readings.

One gotcha from the sensor test: `analogRead()` on the RP2040 returns 10-bit values by default for Arduino compatibility. The sensor class calls `analogReadResolution(ADC_RESOLUTION)` to get the full 12 bits.

## Who did what

Kailen started the repo and ran it through pull requests. He wrote the audio output test and its sweeper class and the four-button class, and wrote the main sketch and the button test with Will. Will wrote the IR sensor class and its relative mode, the sensor test and its calibration notes, the KiCad project and the enclosure brackets.

## Docs

- [Wiring and PCB](docs/README.md)
- [Enclosure](enclosure/README.md)
- [Sensor test](sensor-test/README.md)
- [Button test](button-test/README.md)
- [Audio output test](audio-out-test/README.md)
