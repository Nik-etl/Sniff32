# SNIFF32 👃
*"If it smells, we can define it."*

**SNIFF32** is a TinyML embedded project developed for the Embedded Programming 2 course. It utilizes an ESP32-S3 microcontroller and a 5-sensor gas array to detect, classify, and identify various odors.

This is a proof-of-concept and school project. The aim was to prove that a cheap MEMS gas-sensor array plus a small on-device model can tell real-world smells apart not to ship a production device. Within the time we had, we trained and deployed a working three-class model (see [Results](#results)).

## Hardware
* **Microcontroller:** ESP32-S3 (ESP32-S3-DevKitC-1)
* **Sensors:** 5× DFRobot MEMS gas sensors — VOC, NH3, H2S, ETOH, ODOR (analog, on ADC pins)
* **Display:** SSD1306 OLED (I2C)

### Wiring
| Signal | ESP32-S3 pin |
|--------|--------------|
| VOC    | GPIO 4 |
| NH3    | GPIO 5 |
| H2S    | GPIO 6 |
| ETOH   | GPIO 7 |
| ODOR   | GPIO 8 |
| OLED SDA | GPIO 10 |
| OLED SCL | GPIO 9 |
| Button | GPIO 2 |

## How it works
Sensors → 10-sample moving average @ 50 Hz → baseline-delta (reading − clean-air baseline) → Edge Impulse model → class shown on the OLED.

The firmware runs a one-button state machine: Ready → Baseline (5 s clean air) → WaitForPeak → Measuring (10 s) → Classify → ShowingResult. The classifier slides the model window over the capture (2 s window, 500 ms step) and averages the class scores.

## Project Scope
The goal of this project is to sample real-world gas emissions from various items throughout their lifecycle (e.g. a rotting apple) and train an Edge Impulse model to run locally on the ESP32-S3 for real-time scent classification. In practice, with limited sensor burn-in and collection time, we scoped the trained model down to three distinct classes as a proof of concept.

## Results
The deployed Edge Impulse model classifies three classes: **baseline** (ambient air), **coffee** (ground coffee), and **banana** (fresh fruit).

![confusion matrix](confusion_matrix.png)

The confusion matrix shows high accuracy, but that number is optimistic. In real use the model stumbles because the sensors do not return to their clean-air baseline fast enough between measurements, so a fresh reading can still carry residue from the previous sample. A model with a weakness we can explain is more honest than a suspiciously perfect one, and fixing the sensor recovery is the first thing we would tackle with more time.

## Data collection
Data was collected with a laptop recording the ESP32's serial stream over USB. To stop classroom airflow from diluting the gases, each sample was taken under a physical concentrator — an inverted plastic cup with the bottom cut off, placed over the item and the sensor array. For every sample we captured a 5-second clean-air baseline, trapped the gas under the cup until the sensors plateaued, then recorded ~15 s of the peak as **delta values** (peak − baseline). The delta approach compensates for sensor drift and saturation.

See [`data-plan.md`](data-plan.md) for the full collection protocol and ML feature design.

### Data format
Recordings are plain headerless CSV, one row per sample at 50 Hz, five columns in a fixed order: `VOC,NH3,H2S,EtOH,Odor`. The actual recordings are gitignored, but a file such as `banana-1.csv` looks like this:

```
1028.24,668.33,279.29,138.39,316.77
1027.27,667.32,279.25,139.43,318.80
1027.24,665.31,283.30,139.40,326.80
...
```

## Build & run
The firmware is a PlatformIO project in [`sniff32/`](sniff32/). Run these from that directory (`pio` on PATH):

```bash
pio run                       # build
pio run -t upload             # flash over the "UART" USB-C port
pio device monitor            # serial monitor at 115200
pio run -t upload -t monitor  # flash, then open the monitor
```

PlatformIO compiles only `src/main.cpp`. To switch firmware, copy the file you want (e.g. from `example_codes/`) over `src/main.cpp`.

### Host-side data tools
The Python tools run on your laptop, not the board. Install the dependencies once and close any open serial monitor first (the tools need the port to themselves):

```bash
pip install pyserial matplotlib PyQt5

python tools/record_live.py <name>.csv -b   # baseline mode: SPACE locks a 5 s baseline, SPACE again records 15 s of deltas
python tools/record_live.py --plot-only -c   # live plot, nothing saved
python tools/plot_csv.py <name>.csv          # plot an existing recording
```

## Directory layout
```
.
├── README.md             # this file
├── data-plan.md          # sensors, classes, collection protocol, ML features
├── threat-model.md       # asset / threat / response
├── report-template.md    # course report
├── confusion_matrix.png  # model results
├── datasheets/           # sensor datasheets (PDF) + wiring schematic
├── Test/Test.ino         # original Arduino IDE sensor test
└── sniff32/              # PlatformIO firmware project
    ├── platformio.ini    # board, flash mode, build flags
    ├── src/main.cpp      # on-device classifier (the deployed firmware)
    ├── example_codes/    # record.cpp (data-collection firmware), application.cpp (older prototype)
    ├── tools/            # host-side Python: live recording & plotting
    ├── lib/              # vendored libs + exported Edge Impulse model
    └── data/             # recordings (gitignored)
```

## Platform decision
We use ESP32, because its computation power and memory handle our analog sensor outputs with ease, there is no need for a big ML model. Power consumption is low and MCU keeps it readily and quickly available.

## Threat model
See [`threat-model.md`](threat-model.md). In short — asset: the TinyML model IP, Edge Impulse account data, and LAN access; threat: competitors and attackers via physical or network access; response: restrict physical and network access and harden the device before deployment.

## Team
* Niklas Etling
* Nikita Toporkov
* Eemeli Vartio
