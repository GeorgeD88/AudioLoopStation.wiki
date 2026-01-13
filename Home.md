# Home

* [What Is Audio Loop Station?](#what-is-audio-loop-station)
* [What Is Audio Loop Station For?](#what-is-audio-loop-station-for)
* [What Problem Does It Solve?](#what-problem-does-it-solve)
* [How Does It Accomplish Its Goals?](#how-does-it-accomplish-its-goals)

---

## What Is Audio Loop Station?

**Audio Loop Station** is a real-time audio looping software for live music performance and musical creative production. It is designed with an easy-to-use interface accessible to any musician or performer, allowing you to record, stack, and cut multiple audio channels in synchronized loops.

## What Is Audio Loop Station For?

Audio Loop Station is designed to do the following:

* **Multi-Track Recording**: Record up to four available tracks (mono or stereo pairs) per loop with individual record/play/mute buttons.
* **Real-Time Mixing**: Control Volume (0-100%) and Pan (Left-Center-Right) for each track independently during playback.
* **Live Performance**: Switch between multiple saved loops seamlessly using the Loop Manager, where the current loop stops and the selected loop begins playing.
* **Creative Effects**: Apply **Time Stretching** (tempo change without pitch affect), **Pitch Shifting** (+/- 12 semitones), and **Reverse Play** while maintaining synchronization.

## What Problem Does It Solve?

Musicians often struggle with complex interfaces or expensive hardware. Audio Loop Station solves these issues by providing a software solution that handles the technical complexity of synchronization and latency management for you.

* **Synchronization**: The system solves "Tracks Out of Sync" issues by ensuring the loop start point is clearly defined by the first recording.
* **Latency**: It addresses audio latency/delay by allowing users to adjust buffer size in Settings (Start with 256 samples, decrease to 128 or 64 if needed).
* **Stability**: It mitigates application crashes during recording by managing memory and buffer usage.
* **Data Loss**: To prevent losing work, the system features **Auto-save**, ensuring all loops save automatically every 30 seconds.

## How Does It Accomplish Its Goals?

Audio Loop Station accomplishes this through a specific workflow and architecture:

1.  **Master Loop Definition**: The length of your first recording defines the loop length. All subsequent tracks will sync to this length.
2.  **Auto-Quantization**: The system automatically aligns your recording to the loop start point, ensuring perfect synchronization.
3.  **Visual Feedback**: It provides a visual representation of your current loop with waveform display, color-coded tracks, and individual level meters.
4.  **Cross-Platform Architecture**: Built on the JUCE framework, it provides cross-platform audio I/O and GUI capabilities for Windows, macOS, and Linux.

**Figure 1: Audio Loop Station Main Interface**
![Alt Text](https://i.postimg.cc/0Qk9wy7K/Screenshot-2026-01-12-183555.png)

---

### Development Team
* Maddox Nehls
* Besher Al Maleh
* Vincewa Tran
* George Doujaiji


**Version**: 1.0 (Preliminary) | **Last Updated**: October 2025