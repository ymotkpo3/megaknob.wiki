# Software Architecture

The system is divided into three major components:

1. Firmware
2. Serial Communication
3. Desktop Application

```mermaid
flowchart TD
    Encoder --> RP2040
    RP2040 --> Serial
    Serial --> PythonApp
    PythonApp --> PyCAW
    PyCAW --> WindowsAudio
```