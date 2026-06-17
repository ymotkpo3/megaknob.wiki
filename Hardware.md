# Hardware

## Components

- Seeed XIAO RP2040
- Rotary Encoder
- USB connection to PC

## System Diagram

Encoder
    ↓
XIAO RP2040
    ↓ USB Serial
Python Application
    ↓
PyCAW
    ↓
Windows Audio Sessions

## Responsibilities

### RP2040

- Read rotary encoder input
- Read encoder button presses
- Manage menu navigation
- Communicate with desktop application

### Desktop Application

- Enumerate audio sessions
- Track processes
- Control audio levels
- Resolve application names
- Retrieve process icons