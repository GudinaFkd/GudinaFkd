# Gudina Fekadu

Electrical and Computer Engineering major with minors in Computer Science, Quantum Engineering & Applied Mathematics at CU Boulder. I like working where hardware meets software:
bringing up boards, writing drivers, and building the host-side tools that talk to them.

### Projects

| | |
|---|---|
| [**gd-driver-firmware**](https://github.com/GudinaFkd/gd-driver-firmware) | STM32 firmware for a bias supply that powers RF amplifiers, for a Qualcomm-sponsored capstone. Register-level drivers, layered safety (ISR watchdog, IWDG, interlocks), SCPI-style protocol, and a host-side test harness that runs the real firmware against a simulated board in CI. |
| [**stm32-battleship**](https://github.com/GudinaFkd/stm32-battleship) | Touchscreen Battleship on an STM32F429: interrupt-driven touch over I2C, LCD UI, and a hunt/target CPU opponent seeded from the hardware RNG. |
| [**air-quality-node**](https://github.com/GudinaFkd/air-quality-node) | ESP32-C6 station with three I2C sensors (BME688, PMSA003I, SCD30). Each sensor is sampled at its own fastest useful rate, readings are averaged over 10-minute windows and uploaded to ThingSpeak, and it runs unattended with a watchdog. |
| [**canvas-scraper**](https://github.com/GudinaFkd/canvas-scraper) | Pulls every lecture file from a Canvas course over the REST API using a Playwright SSO session, with retry/backoff and atomic writes. |
| [**kokoro-tts**](https://github.com/GudinaFkd/kokoro-tts) | Offline text/HTML → speech CLI on the Kokoro-82M model. |

**Languages:** C, C++, Python
**Embedded:** STM32 (LL/HAL), ESP32, FreeRTOS, I2C/SPI/UART, JTAG/SWD, oscilloscopes & logic analyzers
**Systems:** Linux, kernel modules, pthreads, Git
