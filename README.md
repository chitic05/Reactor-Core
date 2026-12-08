# Reactor Core — Nuclear Control Game

## Project Overview

This project implements an interactive **nuclear reactor** control and survival game (**Reactor Core**) built on the ESP32 microcontroller using the native ESP-IDF framework (C++). The player must keep the reactor core temperature within safe operating limits while resolving random real-time malfunctions (coolant leaks and jammed ventilation fans), receiving visual feedback via a 16x2 LCD with custom 8x5 sprites and audio alerts via a PWM-driven passive buzzer.

The software architecture relies on independent FreeRTOS tasks for each game state (`START`, `PLAYING`, `GAME_OVER`), synchronized using task notifications (`xTaskNotifyGive` / `ulTaskNotifyTake`), header-only object-oriented drivers protected by mutexes and atomic variables, and persistent high-score storage (`best_sec`) in flash memory via **NVS**.

---

## Hardware Components & Pinout

The circuit is built on a physical breadboard setup adhering to the ESP32's 3.3V logic level:

| Component | System Role | ESP32 Pin | Mode / Configuration |
| :--- | :--- | :--- | :--- |
| **LCD 16x2 (RS)** | Command / Data register select | `GPIO 33` | Digital Output (4-bit mode) |
| **LCD 16x2 (E)** | Enable signal for write operations | `GPIO 25` | Digital Output (4-bit mode) |
| **LCD 16x2 (D4)** | Data line D4 | `GPIO 26` | Digital Output (4-bit mode) |
| **LCD 16x2 (D5)** | Data line D5 | `GPIO 27` | Digital Output (4-bit mode) |
| **LCD 16x2 (D6)** | Data line D6 | `GPIO 14` | Digital Output (4-bit mode) |
| **LCD 16x2 (D7)** | Data line D7 | `GPIO 13` | Digital Output (4-bit mode) |
| **Photoresistor (LDR)** | Finger cover detection (seal coolant leak) | `GPIO 36 (ADC1_CH0)` | Analog Input (`ADC_CHANNEL_0`) |
| **HC-SR04 Ultrasonic (TRIG)** | Ultrasonic pulse trigger | `GPIO 19` | Digital Output |
| **HC-SR04 Ultrasonic (ECHO)** | Hand distance measurement (temperature control) | `GPIO 18` | Digital Input with ISR (`ANYEDGE`) |
| **MPU6050 Accelerometer** | Board shake detection (start, restart & unjam fan) | Default I2C pins (`SDA` / `SCL`) | I2C Master (`400 kHz`) + FreeRTOS Mutex |
| **Passive Buzzer** | Sound effects on game start and Game Over | `GPIO 5` | LEDC PWM (`LEDC_TIMER_0`, `CHANNEL_0`) |

*Hardware note: The photoresistor is wired in a voltage divider on `GPIO 36` (`ADC1_CHANNEL_0`), with the finger-cover detection threshold calibrated to `PR_COVERED_THRESHOLD = 1200`. The HD44780 LCD is driven in 4-bit parallel mode to conserve GPIO pins.*

---

## System Architecture & Game Mechanics

### 1. Initial State & Start Menu (`start_task`)
On power-up, the system loads the best survival time from Non-Volatile Storage (**NVS**) and displays the title screen (`REACTOR CORE` + `Best: XXs SHAKE!`) alongside two animated custom turbine icons in the corners of the screen. After an initial `600 ms` stabilization delay (to ignore movement from plugging in the USB cable), shaking the board (`is_shaken(1.2f)`) starts the game.

### 2. Core Temperature Control via Ultrasonic Sensor
Distance measurement runs continuously in a dedicated FreeRTOS task (`Ultrasonic.hpp`) assisted by a hardware interrupt service routine (`GPIO_INTR_ANYEDGE`):
- Core temperature starts at **`50%`**.
- **Hand close (`< 10 cm`):** temperature increases (`+14% / sec`).
- **Hand far (`> 20 cm` or out of range):** temperature decreases (`-10% / sec`).
- Reaching **`0%`** (reactor freeze) or **`100%`** (core meltdown) immediately triggers the `GAME_OVER` state.

### 3. Random Malfunctions & Resolution
During gameplay, the hardware random number generator (`esp_random()`) triggers two types of emergencies with individual countdown timers displayed on the second row of the LCD:
- **Coolant Leak (`WATER_DROP`):** The player must cover the photoresistor with a finger (`ADC < 1200`) before its timer reaches `0.0s`.
- **Jammed Cooling Fan (`VENT_FRAME_1` / `VENT_FRAME_2`):** The player must shake the board (`is_shaken(1.2f)`) to unjam the turbine before time runs out.

### 4. Three-Stage Difficulty Progression
The score is the total survival time (in seconds), tracked accurately using `esp_timer_get_time()` and `delta time` (`dt`) integration:
- **Stage 1 (`0 – 19s`):** Event duration `7.0s – 9.0s`, spawn interval `3.5s – 7.0s` (single active event at a time).
- **Stage 2 (`20 – 44s`):** Event duration `5.0s – 6.5s`, spawn interval `2.2s – 4.8s` (events can overlap).
- **Stage 3 (`45s+`):** Event duration `3.2s – 4.5s`, spawn interval `1.2s – 3.2s` (fast-paced, frequent simultaneous malfunctions).

### 5. Audio Feedback via LEDC PWM
The passive buzzer on `GPIO 5` is driven by the hardware LEDC peripheral (10-bit resolution, 50% duty cycle) to generate two distinct audio cues:
- **Game Start (`play_start_sound`):** Ascending startup chime (`523 Hz` $\rightarrow$ `659 Hz` $\rightarrow$ `1047 Hz`).
- **Game Over (`play_gameover_sound`):** Descending alarm sequence (`440 Hz` $\rightarrow$ `311 Hz` $\rightarrow$ `165 Hz`).

### 6. High-Score Persistence in NVS (`nvs_flash`)
At the end of each run (`gameover_task`), the survival time is compared against the record stored in the `"reactor"` namespace under the `"best_sec"` key. If beaten, the new high score is committed to flash (`nvs_commit`) and `NEW BEST!` is displayed on the LCD. Shaking the board (`is_shaken(1.2f)`) returns to the start menu.

---

## Key Technical Highlights

- **Custom 8x5 LCD Characters (CGRAM):** Overloaded `LCD` driver method converting `8x5` binary matrices (`0` and `1`) directly into custom glyphs for the spinning turbine animation and water droplet icon.
- **Multi-Task FreeRTOS Architecture:** Full separation of game states (`start_task`, `playing_task`, `gameover_task`) and sensor acquisition (`Ultrasonic`, `Accelerometer`) using thread-safe synchronization primitives (mutexes, atomics, and task notifications).
- **Persistent NVS Storage:** Retains the highest survival score across power cycles and resets.

---

## Media & Demo

### Circuit Schematic & Breadboard Setup
![Circuit Schematic](./img/schema.jpeg)
*Schematic note: The component represented by an LED symbol in the electrical schematic corresponds to the **photoresistor (LDR)** wired to `GPIO 36` (`ADC1_CH0`) in the physical circuit.*
![Assembled Circuit](./img/montaj.jpeg)

### Video Demonstration
The video below showcases the assembled circuit and full gameplay loop of **Reactor Core** (starting via shake detection, temperature regulation with the ultrasonic sensor, resolving coolant leaks and jammed fans, and saving the high score):

[**Watch the Video Demo on YouTube**](https://youtu.be/XGSJofb0aJI)
