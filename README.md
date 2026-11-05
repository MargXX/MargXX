# Margeaux Corrigan

Electrical engineering student at Brown University, Class of 2029. I build embedded systems from the register level up: bare-metal C and Ada, written against the datasheet and verified on real hardware.

## Projects

**[Bare-Metal-Drivers](https://github.com/MargXX/Bare-Metal-Drivers)**: portable C driver stack (GPIO, SysTick, UART, I2C, BMP390) running on two MCUs. No HAL on the RP2040; on the STM32G431, a hand-written startup path and 144 MHz clock tree, with ST's HAL as the UART/I2C backend behind the same public headers. Host-side unit tests with link-time fakes; GitHub Actions cross-compiles both targets and runs the suite on every push. Hardware verification also found a BMP390 datasheet discrepancy, documented in the repo.

**[Multi-Sensor Data Logger (Ada)](https://github.com/Brown-Rocketry/IREC-2025-2026/tree/main/terrarium_pico)**: bare-metal Ada firmware for an RP2040 payload, built as sole developer. Reads an LSM9DS1 and BMP390 over I2C and logs to W25Q128 SPI flash. Ran 25 hours unattended with no dropped records, including a live high-power rocket flight through a boost past the IMU's 16 G range.

**[margxx.github.io](https://margxx.github.io)**: portfolio with build photos and project writeups.

## Skills

- **Embedded:** bare-metal C and Ada, RP2040, STM32G4, Arm Cortex-M0+/M4F, I2C, SPI, UART, interrupts
- **Test & verification:** Unity/CTest, pytest, GitHub Actions CI, OpenOCD, CMSIS-DAP/SWD, Saleae logic analyzer (sigrok/PulseView)
- **Hardware:** KiCad schematics and PCB layout, soldering, SolidWorks, Fusion 360, FEA
- **Toolchain:** arm-none-eabi-gcc, GNAT ARM, Alire, CMake, Git

Embedded firmware mentee with AdaCore (bare-metal Ada on STM32G431). UTRA research fellow, Brown Interactive 3D Vision & Learning Lab. Incoming Avionics Systems Engineering co-op at GE Aerospace (Fall 2027).

margeauxcorrigan@gmail.com · [LinkedIn](https://www.linkedin.com/in/margeaux-corrigan/)
