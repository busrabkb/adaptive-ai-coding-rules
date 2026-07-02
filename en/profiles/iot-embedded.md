# IoT and Embedded Project Profile

Ask only when not inferable:
1. Target MCU/board and toolchain?
2. RTOS, bare-metal or embedded Linux?
3. Memory, flash, power or real-time constraints?
4. Communication protocol?
5. Are OTA, secure boot or device identity critical?

Inspect the target board config, driver, task and protocol layer first. Do not load full vendor SDKs or datasheets; use only relevant registers, timing and electrical sections.

Preserve timing, ISR safety, stack/memory, watchdog, power, communication security, OTA rollback and pin configuration. Build and test the target board first.
