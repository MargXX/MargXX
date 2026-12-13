# Margeaux Corrigan

Electrical engineering student at Brown University, Class of 2029. I build embedded systems from the register level up: bare-metal C and Ada, written against the datasheet and verified on real hardware.

## Projects

**[Bare-Metal-Drivers](https://github.com/MargXX/Bare-Metal-Drivers)**: portable C driver stack (GPIO, SysTick, UART, I2C, BMP390) running unchanged on two MCUs. No HAL on the RP2040; on the STM32G431, a hand-written startup path and 144 MHz clock tree, with ST's HAL as the UART/I2C backend behind the same public headers. Host-side unit tests use link-time fakes with I2C NAK and timeout fault injection; GitHub Actions cross-compiles both targets and runs the suite on every push. Hardware verification uncovered an error in the BMP390/BMP388 datasheet's OSR reset default, confirmed by Bosch and documented in the repo.

**[Ada Flight Logger](https://github.com/MargXX/ada-flight-logger)**: bare-metal Ada firmware for an RP2040 rocket payload, built as sole developer under weekly AdaCore engineer review. Reads an LSM9DS1 and BMP390 over I2C and logs to W25Q128 SPI flash. Flown on 2 high-power launches (377 m apogee, boost past the IMU's ±16 g range). After flight 1, added launch detection and 100 Hz logging: flight 2 captured 3,748 samples vs. 222, with zero errors, and the logger has run 25 hours unattended with no dropped records. ([Original flown code](https://github.com/Brown-Rocketry/IREC-2025-2026/tree/main/terrarium_pico) in the Brown Rocketry repo.)

**[margxx.github.io](https://margxx.github.io)**: portfolio with build photos, flight data, and project writeups.

## Skills

- **Embedded:** bare-metal C and Ada, RP2040, STM32G4, Arm Cortex-M0+/M4F, I2C, SPI, UART, interrupts
- **Test & verification:** Unity/CTest, pytest, GitHub Actions CI, OpenOCD, CMSIS-DAP/SWD, Saleae logic analyzer (sigrok/PulseView)
- **Hardware & RF:** KiCad schematics and PCB layout, soldering, NanoVNA antenna testing, SolidWorks, Fusion 360, FEA
- **Toolchain:** arm-none-eabi-gcc, GNAT ARM, Alire, CMake, Git

## Currently

- Incoming Avionics Systems Engineering co-op at GE Aerospace (Fall 2027)
- UTRA research fellow, Brown Interactive 3D Vision & Learning Lab
- Embedded firmware mentee with AdaCore
- Co-President, Brown Rocketry Club; CubeSat antenna testing and characterization with Brown Space Engineering

margeauxcorrigan@gmail.com · [LinkedIn](https://www.linkedin.com/in/margeaux-corrigan/)
