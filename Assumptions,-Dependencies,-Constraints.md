# Assumptions, Dependencies, Constraints

## System Dependencies

**System Software**
* **Framework:** JUCE 8.0+ (C++)
* **Build System:** CMake for cross-platform project generation
* **IDE Support:** Xcode (macOS), CLion (Linux)

**System Hardware**
* **Minimum specs:** Dual-core CPU, 4GB RAM to handle 4 concurrent audio streams

**Data**
* **Local Storage:** Read/Write access to the local file system is required for saving .als project files and recording .wav assets

---

## Design Decisions and Constraints

| Design Choice | Rationale |
| :--- | :--- |
| **C++ with JUCE** | Native performance, cross-platform audio support |
| **Modular design** | Allows team parallel development |
| **Memory buffering for all active loops** | Ensures seamless playback |
| **Separate threads for audio/UI** | Real-time performance and stability |
| **File-based persistence** | Avoids complex databases for simple assets |