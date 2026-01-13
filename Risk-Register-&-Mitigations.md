# Risk Register & Mitigations

This page tracks the primary technical risks identified during our requirements phase and our strategies to handle them.

| Risk | Impact | Mitigation |
| :--- | :--- | :--- |
| **High CPU load with multiple effects** | Audio glitches (pops/clicks) | Limit concurrent effects, optimize DSP code. |
| **Audio buffer underruns** | Dropouts in playback | Prioritize audio thread, minimize UI thread interference. |
| **File corruption during auto-save** | Loss of progress | Atomic write (save to temp file first, then rename). |
| **Cross-platform inconsistencies** | Compatibility issues | Rely on JUCE abstractions for audio and UI (don't write OS-specific code). |
| **Latency variance** | Affects performance timing | Allow adjustable buffer size and latency compensation. |