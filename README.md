# Time-Difference-of-Arrival Acoustic Projectile Locator

A high-speed acoustic localization system built on the **ESP32 (ESP-IDF)** using a **4-channel INMP441 MEMS microphone array** to estimate the 360-degree physical bearing of transient acoustic events (sharp claps or simulated ballistics) via Time-Difference-of-Arrival (TDOA) geometry.

Rather than relying on abstracted Arduino libraries, this firmware uses bare-metal C and ESP-IDF to stream raw 32-bit audio directly into memory via **DMA** and compute real-time discrete cross-correlation delays.

## Core Architecture
- **Hardware:** ESP32 (Dual Core) + 4x INMP441 Digital I2S MEMS Microphones.
- **Data Ingestion:** Drives both hardware I2S peripherals (`I2S0` and `I2S1`) simultaneously to capture four synchronized audio channels without external multiplexing.
- **Signal Processing:** Runs an amplitude-gated, time-domain cross-correlation matrix to isolate microsecond arrival delays between sensor pairs.
- **Trigonometric Fusion:** Converts discrete sample delays into time differences and computes a 360-degree bearing vector via four-quadrant arctangent (`atan2`).
- **RTOS Integration:** Pins heavy acoustic DSP tasks strictly to **Core 1** via FreeRTOS scheduling, preventing watchdog resets and leaving **Core 0** free for UART/Wi-Fi telemetry.

## Repository Structure
- `src/` — ESP-IDF C firmware source files
- `Software/` — Companion analysis / host tooling
- `Documentation/` — Project notes and architecture references
- `platformio.ini` — PlatformIO build configuration
