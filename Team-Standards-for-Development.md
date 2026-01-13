**Last Updated:** January 2025 | **Owner:** Team

### Team Communication Standards

- **Primary Channel**: Discord server
- **Meetings**: Weekly sync every [day/time TBD]
- **Sprint Planning**: Every 3 weeks at sprint boundaries
- **Response Time**: Within 24 hours on weekdays
- **Blockers**: Immediately escalate in Discord

### Coding Standards

**Language**: C++17

**Style Guide**:
- Follow JUCE framework conventions
- 4-space indentation (spaces, not tabs)
- Descriptive variable names (avoid single letters except loop counters)
- `camelCase` for variables and functions
- `PascalCase` for classes
- `UPPER_CASE` for constants

**Comments**:
- Document complex algorithms and DSP logic
- Explain WHY, not WHAT (code should be self-documenting)
- Use `/** ... */` for class/function documentation
- Use `//` for inline clarifications

**Real-Time Audio Rules** (CRITICAL):
- NEVER allocate memory on audio thread
- NEVER call UI functions from audio thread
- NEVER use mutexes in audio callback
- Use lock-free data structures only
- Pre-allocate all buffers at startup

### Testing Plan & How to Run Tests

**Testing Strategy** (MVP):
- Manual testing during development
- Integration testing at sprint boundaries
- Cross-platform testing before merging to main

**Test Categories**:
1. **Audio**: Recording, playback, synchronization, latency
2. **UI**: Layout, responsiveness, keyboard shortcuts
3. **File I/O**: Save, load, corruption handling
4. **Performance**: CPU usage, memory leaks, sustained operation

**Running Tests**:
```bash
# Build project
mkdir build && cd build
cmake .. && cmake --build .

# Run application
./AudioLoopStation  # or .exe on Windows

# Manual test checklist:
# 1. Record single track → verify playback loops
# 2. Record 4 tracks → verify sync
# 3. Test mute/solo → verify no audio glitches
# 4. Save/load project → verify restoration
# 5. Rapid parameter changes → verify smooth updates
```

### Branching & Release

**Branch Strategy**:
- `main` - Stable, production-ready code (protected)
- `develop` - Integration branch for completed features
- `feature/*` - Individual feature branches
- `bugfix/*` - Bug fix branches
- `docs/*` - Documentation updates

**Workflow**:
1. Create feature branch from `develop`
2. Develop and test locally
3. Create pull request to `develop`
4. After code review and approval, merge
5. At sprint end, merge `develop` → `main` with tag

**Versioning**: Semantic versioning (v0.1.0, v0.2.0, v1.0.0)

### Code Review

**Requirements**:
- All code requires review by at least one team member
- Functional area owner must approve changes to their code
- Run local tests before submitting PR
- PRs should be <500 lines when possible

**Review Checklist**:
- [ ] Code follows style guide
- [ ] No audio thread violations (memory allocation, UI calls, mutexes)
- [ ] Comments explain complex logic
- [ ] Builds without warnings
- [ ] Manual testing completed

### CI/CD

**Current State** (MVP): Manual builds and testing

**Future**: GitHub Actions for automated builds on all platforms

---