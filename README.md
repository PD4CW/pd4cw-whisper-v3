# Whisper v3 — ultra-quiet field recorder

The final version of **PD4CW**'s Whisper: a pocket-sized stereo recorder for nature sound, built for audiophile quality and weeks in the field. With the UltraNox add-on it also listens for bats in the ultrasonic range.

![Whisper v3 with two 18650 cells](docs/case-battery.png)

## What it does
- **Binaural stereo:** two electret capsules, one per ear, on a single 3.5 mm stereo jack. Made for the PUI AOM-5024 and Primo EM272.
- **Extremely low noise:** discrete preamp with a matched SSM2212 transistor pair, about **-130 dBu EIN** (A-weighted, 150 Ω).
- **32-bit float without clipping:** every channel runs through a quiet path (+40 dB) and a loud path (0 dB). The firmware merges both into one 32-bit float file, so a whisper and a nearby shout are both clean.
- **44.1, 48 and 96 kHz,** also as 16, 20 or 24 bit.
- **Proper microphone power:** a 5 V bias supply gives the capsules at least 3.1 V, for full headroom.
- **Ultrasonic with UltraNox:** a separate MEMS board on its own cable listens for bats from sunset to sunrise. Listening costs only about 0.77 mA; it starts recording when it hears something.
- **Weeks in the field:** two 18650 cells, about 15-22 mA while recording at 48 kHz (estimate) and about 22 µA in standby.
- **Works with and without batteries:** on USB or a power bank as well. During recording nothing switches, so nothing clicks.
- **Plug in and out at any time:** every microphone input has its own protection in hardware.
- **Bluetooth only when you need it:** always off during recording, unless you press the button. The app sets the mode, the schedule and the clock (time taken from the phone); a text file on the card works too.
- **USB-C:** charging, a binaural USB microphone (48/96 kHz, 24 bit), USB drive mode and firmware updates.
- **Schedules:** dawn chorus, and bat mode automatically from sunset to sunrise based on date and location.
- **Looks after itself:** a self-test of noise floor and capsule voltage at switch-on, the remaining recording time as a LED blink code, a daily log of temperature, battery and card, and it carries on recording after a reset.

![Inside: board on top of the battery holders](docs/case-open.png)

## Design in short
- Board 77 × 41 mm, 4 layers with a solid ground plane, audio routed as stripline, filled and capped vias.
- STM32U575 processor, AKM AK5704 four-channel ADC, 8 MB PSRAM as a buffer, microSD with its own LDO.
- Separate low-noise supplies for analog, digital, the card and the preamp, each switched off when not needed.
- BQ25302 charger with a seamless power path (LM66200), battery protection and reverse polarity protection per cell.
- CH592F Bluetooth chip with its own power switch.
- All parts on one side, assembled by JLCPCB. 3D-printed MJF case: flat without cells, or with room for two 18650s.
- Every chip checked against its datasheet in several independent reviews; circuits simulated, design rule checks clean.

![Board top](docs/board-top.png)

![Board bottom](docs/board-bottom.png)

## UltraNox — Explore the Unheard
A 19 × 29 mm board with an Infineon MEMS microphone and an instrumentation amplifier, connected with a standard 4-pole jack cable. It amplifies at the source, so the cable length does not matter for the signal.

- **Sample rate 384 kHz or 192 kHz:** the recorder's own ADC samples at 768 kS/s per channel and averages down, so the anti-alias filtering is done digitally.
- **Bandwidth about 10 to 240 kHz:** a high-pass at 10.3 kHz keeps wind and birdsong out, and a gentle low-pass at 241 kHz (-1.4 dB at 150 kHz) keeps the band flat where bats call.
- **Quiet and loud path:** like the audio inputs, the signal is taken twice: amplified 21× for faint calls and unamplified for loud ones close by. The firmware merges both, so nearby bats do not clip.
- **Listens before it records:** a comparator watches the signal in low-power mode with an adaptive threshold (about 45-48 dB SPL at 45 kHz, so a common pipistrelle at roughly 15 m, calculated). Only a call starts a recording.
- **Frugal:** about 0.77 mA while listening, and fully off outside the listening window (by default sunset to sunrise).

| | |
|---|---|
| ![UltraNox board](docs/ultranox-board.png) | ![UltraNox case](docs/ultranox-case.png) |

## Status (December 2026)
Design finished and reviewed, ready to order. Nothing built yet. The first version is [Whisper v1](https://github.com/PD4CW/pd4cw-whisper-v1).

---
*Private project by PD4CW.*
