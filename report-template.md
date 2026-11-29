# Project report — *SNIFF32*
**Team:** Niklas Etling, Nikita Toporkov, Eemeli Vartio
## What it does

**SNIFF32** is a TinyML embedded project developed for the Embedded Programming 2 course. It utilizes an ESP32-S3 microcontroller and a 5-sensor gas array to detect, classify, and identify various odors, including ambient air, fresh banana, and coffee grounds.

## How it works

The ESP32 streams the gas-sensor array's analog readings → the model detects the gases from these → after detection, the identified class is displayed.

## Data

Initially, we collected 5 recordings of each class with 15 seconds per class at 50 Hz. But to increase model robustness, we collected 5 more samples to bring the total to ten, also replacing bad samples with new, better-collected samples. The data consists of 5 sensor delta values, which are the difference between baseline air (5-second recording before an object is in the vicinity) and the peak gas levels of the introduced substance. For example: The device is plugged into power and left running until sensor levels drop to a consistent level. 

### Collection
For collecting the data, we used modified code from lecture 2 materials, where we collected the gesture TinyML datasets. Filtering was added for the data-stream program that runs on the ESP32, while recording is done with a laptop using a Python program. The recording program runs a real-time graph of the data-stream to inspect data readings during and between measurements. Baseline readings are recorded before measuring organic samples. The delta of these 2 is used as the dataset, with 10 samples to train per class. Recordings and the final version of the recording program were made by Niklas. AI was used in the programming tasks.

### Collection set-up
1. Capture the average clean air reading for 5 seconds to establish the `baseline_air` value for the delta calculation.
2. Place a funnel, an inverted cup with the bottom cut off, over the gas-emitting item and the sensor array on the top where the bottom was cut off.
3. Wait for the gases to build up in the enclosure and allow the sensors to reach stable peak readings.
4. Use a Python script to record 15 seconds of the plateaued peak readings into a CSV file.
5. Remove the funnel cup, fan the sensors back to baseline, and repeat.

### Classes
-   **Baseline - Pure classroom air (ambient environment)** 
-   **Class 1 - Ground coffee**
-   **Class 2 - Banana fruit**


### From plan to reality
Our plan moved to using the raw readings from the sensors, not converted to accurate voltage changes. Getting the baseline back after data recordings turned out to be slower and harder than expected, so we were forced to limit the complexity of the model. 

## Results — honestly

![confusion matrix](confusion_matrix.png)

The matrix shows 100% accuracy on the test data, but this does not accurately reflect the model in application because the training and test data were recorded in a similar fashion, but when applied, many more variables are introduced. For example, in the case of decaying substances, we did not prepare the model to be able to accurately classify weak signatures, like from stale coffee. We experienced this when we tried to test the model against a stale coffee sample that was left out for a day and would no longer produce high sensor values.

## The two sentences

- **Platform:** We use the ESP32 because its computation power and memory handle our analog sensor outputs with ease; there is no need for a big ML model. Power consumption is low, and the MCU keeps it readily and quickly available. 
- **Threat model:** asset: the proprietary TinyML sniffing model intellectual property, personal data from Edge Impulse, LAN. · threat: competitors within the product segment, malicious actors who compromise the system through direct physical or network access. · response: physical and network access to the sensor array strictly restricted and secured.

## What was hard, and what you'd do next

At the start, sensors need 24-48 hours to be burned. We had to burn the sensors again after the first time because we did not notice tiny films on top of the gas chambers. Burning was done multiple times because the sensor readings didn't get back to ambient levels after measurements. This meant data collection was slow and inconsistent. With more time, we would reconsider which sensors to use and how to create a stable data-collection environment. With more time to collect data, a more accurate model is possible to make. Getting the ESP32 to send data wirelessly would make collecting and sampling easier. Also, with more time, we could improve the functionality of the device by training it on the lifecycle of a specific object, like rotting or ripe. 

## Who did what

- **Niklas:** — Sensor selection, sensor wiring, finalized version for data collection and data-stream program, the recording sessions' main recorder, assignment and report writing, Edge Impulse model training.
- **Nikita:** — Application code, sensor selection, the recording sessions assistance, assignment and report writing.
- **Eemeli:** — Sensor wiring, the recording sessions assistance, coding first versions of recording program and initial tests and data-stream program, assignment and report writing.

## AI use

AI was used in the planning of what sensors to use and what substances emit which gases, programming tasks, spellchecking, and sentence structure.
