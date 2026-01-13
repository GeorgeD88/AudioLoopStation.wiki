**Last Updated:** January 2025 | **Owner:** Maddox Nehls

### Problem Statement

Hardware audio loop stations (Boss RC-505, Electro-Harmonix 95000) cost $400-650 and have antiquated interfaces requiring "menu diving" for basic functions. Digital Audio Workstations are too complex for live performance. Musicians need an affordable, intuitive software solution optimized for performance.

### Who Benefits

- Solo performers building layered arrangements live
- Beatboxers creating complex vocal loops
- Music producers sketching ideas quickly
- Amateur musicians who can't afford expensive hardware
- Anyone needing real-time multi-track looping

### Project Goals

1. **Accessibility**: Remove financial barrier by leveraging existing computer hardware
2. **Usability**: Eliminate "menu diving" with performance-first interface
3. **Professional Quality**: Achieve <10ms latency suitable for live use
4. **Cross-Platform**: Run identically on Windows, macOS, Linux

### Success Criteria (MVP - Winter 2025)

**Core Functionality:**
- 4-track recording and synchronized playback
- Real-time mixing (volume, pan, mute, solo)
- Sample-accurate synchronization (zero drift)
- Project save/load (.als file format)

**Performance:**
- Round-trip latency <10ms
- No audio artifacts (clicks, pops, dropouts)
- UI responsive at 60fps

**Platforms:**
- Builds and runs identically on Windows 10+, macOS 10.15+, Linux (Ubuntu 20.04+)

### Demo Checklist

MVP demonstration must show:
1. Launch app → Configure audio I/O
2. Record Track 1 (establishes loop length)
3. Layer Tracks 2, 3, 4 with synchronized recording
4. Adjust volume/pan controls in real-time
5. Use mute/solo for dynamic arrangement
6. Save project → Close app → Reopen → Load project
7. Switch between multiple loops (if implemented)
8. Apply one creative effect (reverse/pitch/time stretch)