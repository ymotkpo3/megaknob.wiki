# Software
The software is divided into several logical layers.


# Software Architecture
### Audio Layer

Responsible for:

- Enumerating active audio sessions
- Reading volume levels
- Applying volume changes

Libraries:

- PyCAW

### Process Layer

Responsible for:

- Process discovery
- Executable path retrieval
- Process metadata extraction

Libraries:

- psutil

### Application Layer

Represents audio-controllable applications.

Application objects aggregate:

- Audio session
- Process information
- Icon
- Display name
- Volume information

### UI Layer

Responsible for:

- Menu system
- OLED rendering
- Navigation state

### Communication Layer

Responsible for serial communication between RP2040 and Python application.