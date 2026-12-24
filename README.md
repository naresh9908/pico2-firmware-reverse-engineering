# Pico 2 Firmware Reverse Engineering and Patching

Binary-only analysis of an ARM Cortex-M firmware image for a fictional insulin pump ("InfuSafe Pro"), from the ECE 506 Embedded Systems Reverse Engineering course at George Mason University. With no source code, I located the code in Ghidra, patched four safety-critical bugs at the byte level and verified the fixes on a Raspberry Pi Pico 2.

This is a course exercise, not a real medical device. Do not use any of it for medical purposes.

![Breadboard test rig](writeup/hw_setup.jpeg)

## Bugs fixed

| Bug | Fix |
|---|---|
| Maximum single dose set to 150 units | Compare and clamp patched to 50 |
| Glucose conversion constant 18.5 | IEEE 754 float patched to 18.0182 |
| High dose labeled "SAFE" | String patched to "WARN" |
| Emergency stop logic inverted | `beq` changed to `bne` |

## Tools

Ghidra 11.4.2, Raspberry Pi Pico 2 (RP2350), UART serial, I2C LCD, Python, [UF2 conversion tool](https://github.com/microsoft/uf2)

## Full analysis

See the [write-up](writeup/README.md). The course firmware files and assignment documents are not included.
