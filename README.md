# Home Depot R2-D2 Conversion: Simplified Droid

This build turns the 2024 Home Depot R2-D2 animatronic into a remote-controlled droid with AstroPixels lights, sound, a turning dome and powered feet.

**Build hub:** [mmcgeary.github.io/HDR2D2](https://mmcgeary.github.io/HDR2D2/) has the wiring reference, the drive visualizer and links to every guide.

## Two versions

This repository holds two designs:

| Branch | Design |
| --- | --- |
| `simplified-droid` (this one) | Receiver drives the feet directly; one dome board runs everything else |
| `dual-board-wifi` | Teensy body controller, body/dome link protocol and web commissioning |

## How it works

- **Feet:** the FlySky receiver drives the two VESC motor controllers directly. No board sits in between.
- **Everything else:** the dome's AstroPixels ESP32 runs stock AstroPixelsPlus plus one small add-on. It reads the receiver's iBUS line and runs the dome rotation, mood sounds, volume and holo servos.
- **Independence:** a fault in the dome electronics never affects driving.

```mermaid
flowchart LR
    TX["FS-i6X transmitter"] -. radio .-> RX["FS-iA6B receiver (body)"]
    RX -->|"CH1 / CH2"| VESC["Dual FSESC4.20<br/>two independent halves"]
    VESC --> FEET["Hub motors"]
    RX -->|"iBUS via slip ring"| ESP["AstroPixels ESP32 (dome)"]
    ESP -->|"servo signal via slip ring"| DOME["Dome servo (body)"]
    ESP <-->|"serial via slip ring"| DF["DFPlayer → amp → speaker (body)"]
    ESP --> HOLO["Holo servos, logics, PSIs, holo LEDs"]
    HALL["Dome Hall sensor + body magnet ring"] --> ESP
```

## Features

| Feature | Control |
| --- | --- |
| Drive | Right stick |
| Dome rotation | Left stick |
| Behaviour level: Still, Aware, Alive | SwC |
| R2 looks around: dome, holos and sounds together | SwC down |
| Play a mood sound, with a gesture | SwB |
| Mood: sets what R2 says and how it moves | VrA |
| Volume | VrB |
| Lights | Always on: stock AstroPixels patterns, paced by the mood. A holo lights up while R2 studies something. |

## Documents

### Build

| Document | Contents |
| --- | --- |
| [Bring-Up Checklist](BRING_UP.md) | First assembly, stage by stage, with checkboxes |
| [Power](POWER.md) | Battery, fuses, 5V supplies, wire sizes, audio power, charging |
| [Wiring](WIRING.md) | Every signal connection: receiver, VESC leads, slip ring, level shifter, sensor, PCA9685, DFPlayer |
| [Wiring Reference](https://mmcgeary.github.io/HDR2D2/wiring_reference.html) | Interactive diagram of every wire, power and signal, with a printable wire schedule. Online through GitHub Pages; the same file is [`wiring_reference.html`](wiring_reference.html) in the repository. |
| [Bill of Materials](Master_R2D2_BOM.xls) | Parts list; unused parts marked |

### Setup

| Document | Contents |
| --- | --- |
| [Transmitter Setup](TRANSMITTER_SETUP.md) | Model, binding, channels, output mode, Elevon mix, subtrim, failsafe |
| [Drive Setup](DRIVE_SETUP.md) | VESC receiver inputs, the half-B solder modification, VESC Tool settings, safety tests |
| [VESC 4.20 Pinout](VESC_PINOUT.md) | Every connector and pin on the FSESC4.20, the dual board's differences, and which pins this build uses |
| [Dome Setup](DOME_SETUP.md) | Flashing, lights, holo servos, radio link, magnet ring, dome servo, behaviour |
| [Sound Setup](SOUND_SETUP.md) | SD card layout and numbering, wiring, tests |

### Use

| Document | Contents |
| --- | --- |
| [Operating Guide](OPERATING_GUIDE.md) | Controls, power on/off, driving, dome, sounds, pre-session checks, charging |
| [Troubleshooting](TROUBLESHOOTING.md) | Symptoms and fixes |

### Firmware

| Document | Contents |
| --- | --- |
| [Dome Firmware](AstroPixelsPlus/HDR2D2.md) | Changes from stock, build, SD numbering, serial log, tuning, tests |

## Repository contents

| Path | Contents |
| --- | --- |
| [`AstroPixelsPlus/`](AstroPixelsPlus/) | Dome firmware: stock AstroPixelsPlus plus `R2*.h` |
| [`tests/`](tests/) | PC tests for firmware logic, magnet template, site links and wiring reference: `python3 -m unittest discover tests` |
| [`tools/magnet_template.py`](tools/magnet_template.py) | Generates the printable 13-magnet dome ring SVG template |
| [`docs/astropixels/`](docs/astropixels/) | AstroPixels reference documentation |
| [`docs/images/`](docs/images/) | Transmitter layout image and the Flipsky wiring sheet |
| [`index.html`](index.html) | Home page of the [GitHub Pages site](https://mmcgeary.github.io/HDR2D2/): links to the tools and guides |
| [`drive_visualizer.html`](drive_visualizer.html), `drive_visualizer.js`, `drive_visualizer.css` | Foot-drive layout visualizer |
| [`Razor_Hub_Motor_Slotted_Mount.stl`](Razor_Hub_Motor_Slotted_Mount.stl), [`generate_slotted_mount_stl.py`](generate_slotted_mount_stl.py) | Printable hub motor mount and its generator |
| [`mechanical/tekno-pop-motor-mounts-wip/`](mechanical/tekno-pop-motor-mounts-wip/) | Work-in-progress motor mounts. Check fit before final assembly. |

## Safety rules

1. Inspect all wiring with power off before the first power-up.
2. The body and dome 5V supplies never connect. Grounds are common.
3. Flash the ESP32 with the module out of the AstroPixels board. Refit it with power off.
4. The wheels stay off the ground for all drive setup and failsafe tests.
5. The receiver failsafe is set and tested before any floor driving.
6. The master cutoff is always within reach while the droid is on.

## Credits

* [AstroPixels Plus](https://github.com/reeltwo/AstroPixelsPlus) by the ReelTwo team: the dome firmware's base (LGPL-2.1)
* [AstroPixels](https://github.com/dpoulson/Astropixels) by David Poulson: display boards and original firmware ([documentation](https://r2djp.gitbook.io/astropixels))
* [ReelTwo](https://reeltwo.github.io/Reeltwo/html/index.html): robotics, lighting and animation framework
* [The Real Home Depot R2D2 Mods Group](https://www.facebook.com/groups/969844001468804): printable parts and conversion ideas

This is an independent hobbyist build, not affiliated with or endorsed by Home Depot, Lucasfilm or Disney.
