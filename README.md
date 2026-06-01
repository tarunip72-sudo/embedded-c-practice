# Embedded C Practice

Foundational Embedded C programs written during my semester break —
building toward STM32 bare-metal embedded systems development.

## Topics Covered

### 1. Pointers
How C accesses memory addresses — foundation of all embedded 
hardware register access.

### 2. Bit Manipulation
SET, CLEAR, TOGGLE, CHECK operations — how every hardware 
pin and register is controlled in embedded firmware.

### 3. volatile, const, static
Critical embedded keywords — volatile for hardware registers,
const for fixed configuration, static for persistent counters.

### 4. Memory Layout
Stack, heap, BSS, data segments — understanding how a chip 
with only 20KB RAM organises its memory.

### 5. Structs, Unions, Bitfields
Modelling hardware registers cleanly — the foundation of 
real STM32 peripheral driver code.

## Why These Topics?
Every concept here directly maps to real embedded firmware.
Bit manipulation controls GPIO pins. Volatile prevents compiler 
optimisation of hardware registers. Structs model peripherals 
like GPIOC->ODR in STM32 HAL.

## Hardware Target
STM32F103C8T6 (ARM Cortex-M3) — arriving soon for 
bare-metal hardware projects.

## Tools
- Language: C
- Editor: VS Code + GCC
- Board: STM32F103 (Blue Pill)
- IDE: STM32CubeIDE

## About
2nd year ECE student at Sathyabama Institute of Science & 
Technology, Chennai — building skills in embedded systems 
and bare-metal STM32 programming.

📫 tarunip72@gmail.com
🔗 linkedin.com/in/krishna-taruni-pillala-644b35324
