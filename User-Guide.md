# User Guide

This guide outlines the core workflows for using Audio Loop Station, based on our primary user stories from the Audio Loop Station Requirements doc.

## 1. Recording Your First Loop
* **Goal:** Quickly record a loop without extensive configuration.
* **How it works:**
    * System prompts for audio I/O selection on first launch.
    * Track 1 record button is visually emphasized.
    * Upon stopping recording, playback begins immediately.
    * Loop length is displayed prominently (time, bars, BPM).

## 2. Layering Tracks
* **Goal:** Layer additional parts over the initial loop to build arrangements.
* **How it works:**
    * User can arm any unused track while the loop plays.
    * System provides countdown showing when recording begins.
    * Recording starts automatically at loop start point (time 0:00).
    * New track plays back immediately in perfect sync.

## 3. Live Performance Controls
* **Goal:** Mute/unmute tracks in real-time for dynamic arrangements.
* **How it works:**
    * Each track has visible Mute button toggleable during playback.
    * Muting silences track immediately (<6ms) without affecting others.
    * **Shortcuts:** `SHIFT+1-4` provides rapid toggling.
    * **Solo:** `SHIFT+click` Mute isolates individual tracks.

## 4. Mixing
* **Goal:** Adjust volume and pan while the loop plays.
* **How it works:**
    * Each track has independent volume slider (0-100%).
    * Pan control provides full stereo positioning (L-C-R).
    * Adjustments take effect immediately without artifacts.
    * Master output meter reflects combined signal with clipping warnings.

## 5. Loop Management
* **Goal:** Create and switch between multiple loops.
* **How it works:**
    * Loop Manager displays all created loops with names and durations.
    * "New Loop" button creates empty loop and auto-saves current loop.
    * Clicking any loop name switches immediately with all track states preserved.

## 6. Effects (Advanced)
* **Goal:** Apply effects like reverse play or pitch shifting.
* **How it works:**
    * Each track has effects panel with available options.
    * Effects apply in real-time with minimal latency (<20ms).
    * Multiple effects can be applied simultaneously per track.