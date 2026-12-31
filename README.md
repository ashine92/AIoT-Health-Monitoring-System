# AIoT Health Monitoring System

Design and construction of a wearable device that tracks biometric indicators for healthcare (*Thiết kế và thi công thiết bị theo dõi các chỉ số sinh học trong y tế*).

An ESP32-S3 wrist device reads heart rate, SpO₂, body temperature and steps, classifies health risk with a small neural network running on the device (ESP-DL), shows the values on a TFT screen and uploads them to Firebase.

Student research project 01-SV-2025-VT2, Faculty of Telecommunications 2, Posts and Telecommunications Institute of Technology (PTIT), Ho Chi Minh City, 2025.

> **Not a medical device.** This is a research prototype. Do not use it for diagnosis or to make health decisions.

## Contents

- [System overview](#system-overview)
- [Hardware](#hardware)
- [Firmware](#firmware)
- [AI model](#ai-model)
- [Cloud and mobile app](#cloud-and-mobile-app)
- [Getting started](#getting-started)
- [Test results](#test-results)
- [Future work](#future-work)
- [Repository layout](#repository-layout)
  
## System overview

The system has three tiers: edge device, cloud and app.

```
MAX30102 ─┐
MLX90614 ─┼─ I²C ──> ESP32-S3 ──> ST7789 display
MPU6050  ─┘            │  ▲
                       │  └── DS1302 clock, sleep button
                       │
                       │ Wi-Fi / HTTPS
                       ▼
          Firebase Realtime Database ──> Flutter app
```

## Hardware

| Component | Role |
|---|---|
| ESP32-S3 Super Mini (4 MB flash) | Dual-core MCU with Wi-Fi and Bluetooth LE |
| MAX30102 | Heart rate and SpO₂ (PPG) |
| MLX90614 | Contactless infrared temperature |
| MPU6050 | Accelerometer and gyroscope, used for step counting |
| ST7789V2 TFT | On-device display |
| DS1302 | Real-time clock |
| Push button | Deep sleep and wake-up |
| TP4056, 3.7 V 1300 mAh Li-Po | Charging and battery |
| XL6009, YL-46 | Voltage boost and regulation |

The electronics are split over three stacked PCBs: display and clock on top, MCU and power in the middle, sensors and battery at the bottom. The 3D-printed case has three parts and an elastic wrist strap, and measures about 8 × 7 × 5.5 cm.

### Prototype

<table>
<tr>
<td width="33%" align="center"><a href="docs/images/device-worn.jpg"><img src="docs/images/thumbs/device-worn.jpg" alt="Worn on the wrist"></a><br><sub>Worn on the wrist</sub></td>
<td width="33%" align="center"><a href="docs/images/case.jpg"><img src="docs/images/thumbs/case.jpg" alt="3D-printed case"></a><br><sub>3D-printed case</sub></td>
<td width="33%" align="center"><a href="docs/images/case-top.jpg"><img src="docs/images/thumbs/case-top.jpg" alt="Top view"></a><br><sub>Top view</sub></td>
</tr>
<tr>
<td width="33%" align="center"><a href="docs/images/pcb-boards.jpg"><img src="docs/images/thumbs/pcb-boards.jpg" alt="Bare PCBs"></a><br><sub>Bare PCBs</sub></td>
<td width="33%" align="center"><a href="docs/images/pcb-stack.jpg"><img src="docs/images/thumbs/pcb-stack.jpg" alt="PCB stack"></a><br><sub>PCB stack</sub></td>
<td width="33%" align="center"><a href="docs/images/display.jpg"><img src="docs/images/thumbs/display.jpg" alt="Display"></a><br><sub>Display</sub></td>
</tr>
</table>

### Wiring

| Signal | ESP32-S3 GPIO |
|---|---|
| I²C SDA (MAX30102, MLX90614, MPU6050) | 9 |
| I²C SCL | 8 |
| Display SCL / SDA | 5 / 11 |
| Display RES / DC / CS | 7 / 6 / 10 |
| DS1302 RST / DAT / CLK | 2 / 3 / 4 |
| Sleep/wake button (to GND) | 1 |

The display pins come from the project report. They are set in the TFT_eSPI library configuration, which is not included in this repository.

### Diagrams

<table>
<tr>
<td width="50%" align="center"><a href="docs/images/block-diagram.png"><img src="docs/images/thumbs/block-diagram.png" alt="Block diagram (labels in Vietnamese)"></a><br><sub>Block diagram (labels in Vietnamese)</sub></td>
<td width="50%" align="center"><a href="docs/images/schematic.png"><img src="docs/images/thumbs/schematic.png" alt="Schematic"></a><br><sub>Schematic</sub></td>
</tr>
</table>

## Firmware

The firmware is in `model_inference/human_vital_signs/main/app_main.cpp`. It is built with ESP-IDF, uses Arduino-ESP32 as a component and runs these FreeRTOS tasks:

| Task | What it does | Delay between runs |
|---|---|---|
| Main processing | Collects 100 PPG samples, computes HR and SpO₂, runs the model | 100 ms |
| Temperature | Reads the MLX90614 | 1 s |
| Step counter | Low-pass filters the acceleration magnitude and applies two thresholds (13.5 / 12.45 m/s²) | 100 ms |
| Display | Refreshes time, HR, SpO₂, temperature, steps and risk | 500 ms |
| Firebase | Uploads the latest values | 2 s |
| Deep sleep | Sleeps when the button is pressed; the same button wakes the device | 200 ms |

A HR/SpO₂ reading is accepted only if the algorithm marks it valid, HR is 50–150 BPM and SpO₂ is at least 93 %. Otherwise the last accepted values stay on screen.

Temperature is shown in yellow above 37.0 °C and red above 37.8 °C.

## AI model

A fully connected network trained in PyTorch, quantized to INT8 with ESP-PPQ and embedded in the firmware as `model.espdl` (about 21 KB).

| Item | Detail |
|---|---|
| Architecture | 7 → 128 (ReLU) → 128 (ReLU) → 1 logit |
| Inputs, in order | Heart rate, body temperature, SpO₂, age, gender (0 = female, 1 = male), weight (kg), height (m) |
| Preprocessing | Z-score using the training set's mean and standard deviation |
| Output | Sigmoid probability, threshold 0.5 |
| Classes | `0` = High Risk, `1` = Low Risk |
| Training | Adam (lr 0.0001), BCE with logits, 20 epochs, batch size 32 |
| Data | `human_vital_signs_dataset_2024.csv`, 200,020 rows, 80/20 train/test split |

The device has no way to enter user details yet. Age 22, female, 70 kg and 1.7 m are hard-coded in `app_main.cpp`.

### Evaluation

These figures are for the **floating-point PyTorch model** on the test split, not for the quantized model on the device.

| Metric | Value |
|---|---|
| Accuracy | 99.67 % |
| Precision | 99.43 % |
| Recall | 99.87 % |
| F1-score | 99.65 % |
| ROC AUC | 100 % (rounded) |

Precision, recall and F1 are for class `1`, which is **Low Risk**. The scaler was fitted on the full dataset before the split.

<table>
<tr>
<td width="50%" align="center"><a href="docs/images/confusion-matrix.png"><img src="docs/images/thumbs/confusion-matrix.png" alt="Confusion matrix"></a><br><sub>Confusion matrix</sub></td>
<td width="50%" align="center"><a href="docs/images/roc-curve.png"><img src="docs/images/thumbs/roc-curve.png" alt="ROC curve"></a><br><sub>ROC curve</sub></td>
</tr>
</table>

The axis labels in the confusion matrix are swapped: class `0` (labeled "Low Risk") is High Risk.

## Cloud and mobile app

The device signs in with Firebase Authentication (email and password) and overwrites `users/<USER_ID>/realtime` in the Realtime Database:

```json
{
  "bpm": 75,
  "spo2": 98,
  "temperature": 36.6,
  "steps": 120,
  "riskStatus": "Low Risk",
  "riskLevel": 0,
  "timestamp": "2025-10-01 08:30:00"
}
```

`riskLevel` is `0` for Low Risk, `1` for High Risk and `-1` while there is no valid reading.

The project also has a Flutter app (tested on Android) with sign-up and login, a live dashboard and measurement history. **Its source code is not in this repository.**

### App screens

<table>
<tr>
<td width="50%" align="center"><a href="docs/images/app-account.png"><img src="docs/images/thumbs/app-account.png" alt="Sign-up and login"></a><br><sub>Sign-up and login</sub></td>
<td width="50%" align="center"><a href="docs/images/app-dashboard.png"><img src="docs/images/thumbs/app-dashboard.png" alt="Live dashboard"></a><br><sub>Live dashboard</sub></td>
</tr>
<tr>
<td width="50%" align="center"><a href="docs/images/app-history.png"><img src="docs/images/thumbs/app-history.png" alt="History"></a><br><sub>History</sub></td>
<td width="50%" align="center"><a href="docs/images/app-in-use.jpg"><img src="docs/images/thumbs/app-in-use.jpg" alt="In use with the prototype"></a><br><sub>In use with the prototype</sub></td>
</tr>
</table>

## Getting started

### Prerequisites

- ESP-IDF 5.4 (the dependency lock file records 5.4.2)
- A Firebase project with Realtime Database and Email/Password sign-in enabled
- Python 3 with PyTorch, scikit-learn, pandas and Jupyter, plus ESP-PPQ for quantization (only to retrain the model)

### 1. Get the source and libraries

```bash
git clone https://github.com/ashine92/AIoT-Health-Monitoring-System.git
```

The library folders are recorded as Git submodules, but the repository has no `.gitmodules` file, so **they are empty after cloning**. Clone each library into its folder before building. The sources below are inferred from the folder names, and the commit is the one this project records.

| Folder | Expected source | Commit |
|---|---|---|
| `esp-dl` | [espressif/esp-dl](https://github.com/espressif/esp-dl) | `189c5ec` |
| `components/arduino` | [espressif/arduino-esp32](https://github.com/espressif/arduino-esp32) | `8db8b55` |
| `components/TFT_eSPI` | [Bodmer/TFT_eSPI](https://github.com/Bodmer/TFT_eSPI) | `5793878` |
| `components/SparkFun_MAX3010x_Sensor_Library` | [sparkfun/SparkFun_MAX3010x_Sensor_Library](https://github.com/sparkfun/SparkFun_MAX3010x_Sensor_Library) | `72d5308` |
| `components/Adafruit-MLX90614-Library` | [adafruit/Adafruit-MLX90614-Library](https://github.com/adafruit/Adafruit-MLX90614-Library) | `b0b25e7` |
| `components/Adafruit_MPU6050` | [adafruit/Adafruit_MPU6050](https://github.com/adafruit/Adafruit_MPU6050) | `88b3f59` |
| `components/Adafruit_Sensor` | [adafruit/Adafruit_Sensor](https://github.com/adafruit/Adafruit_Sensor) | `0a9127a` |
| `components/Adafruit_BusIO` | [adafruit/Adafruit_BusIO](https://github.com/adafruit/Adafruit_BusIO) | `3b83642` |
| `components/Adafruit-GFX-Library` | [adafruit/Adafruit-GFX-Library](https://github.com/adafruit/Adafruit-GFX-Library) | `a969a70` |
| `components/Adafruit_SSD1306` | [adafruit/Adafruit_SSD1306](https://github.com/adafruit/Adafruit_SSD1306) | `03c96db` |
| `components/arduino-ds1302` | [msparks/arduino-ds1302](https://github.com/msparks/arduino-ds1302) | `5650f7d` |

`components/` is under `model_inference/human_vital_signs/`. Some libraries may also need their own `CMakeLists.txt` to build as ESP-IDF components. Configure TFT_eSPI for the ST7789 with the pins listed in [Wiring](#wiring).

### 2. Configure

- Set the Wi-Fi name and password, Firebase API key, database URL and device account in `main/firebase_config.h`.
- Set `USER_ID` in `main/app_main.cpp` to that account's Firebase UID.
- Keep real credentials out of commits.

### 3. Build and flash

```bash
cd AIoT-Health-Monitoring-System/model_inference/human_vital_signs
```

```bash
idf.py set-target esp32s3
```

Arduino-ESP32 needs `CONFIG_FREERTOS_HZ=1000`. Set it, along with the flash size and partition table, in `menuconfig`.

```bash
idf.py menuconfig
```

```bash
idf.py -p /dev/ttyUSB0 build flash monitor
```

### Retraining the model

1. Run `model_development/model_development.ipynb` to train and export the weights and scaler.
2. Quantize with `model_development/quantized_torch_model.py` to produce `model.espdl`.
3. Copy `model.espdl` to `model_inference/human_vital_signs/main/models/`.
4. If the data changed, update `means` and `stds` in `app_main.cpp` (`read_scaler.py` prints them).

## Test results

The prototype was compared with reference devices.

| Measurement | Samples | Mean absolute error | Range of error |
|---|---|---|---|
| Heart rate | 20 | 7.15 BPM | 0–20 BPM |
| SpO₂ | 20 | 1.8 percentage points | 0–4 |
| Body temperature | 5 | 0.24 °C | 0.1–0.4 °C |
| Step count | not reported | 5.75 % | 5.5–6 % |

Heart rate accuracy is limited, mainly because of hand movement and sensor placement. The samples are small, and the SpO₂ reference readings were all 96–100 %, so accuracy at low oxygen levels is untested.

## Future work

- Deep-sleep power management for longer battery life
- Smaller PCB and case
- Better heart rate filtering and a more secure sensor fit
- Personalized models trained on data from more users
- Long-term trend charts, emergency notifications and a dashboard for medical staff
- iOS support and Bluetooth LE

## Repository layout

```
├── esp-dl/                      # ESP-DL (submodule, empty after clone)
├── model_development/           # Dataset, training notebook, quantization, exported models
├── docs/images/                 # Photos, diagrams and screenshots used in this README
└── model_inference/
    └── human_vital_signs/       # ESP-IDF firmware project
        ├── main/                # app_main.cpp, Wi-Fi and Firebase config, model.espdl
        ├── components/          # Sensor, display, Arduino, Firebase and JSON libraries
        └── managed_components/  # Dependencies fetched by the ESP-IDF component manager
```
