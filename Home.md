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

## User Guide

A complete user guide is available [here](https://docs.google.com/document/d/1ZVy_Q5DOq0Yu4z67nL5pVJqU3Qe--QI6-1pcIlqh6NA/edit?usp=sharing). 

--- 

## Development and Contributing
Our team follows a standard Integration Manager Workflow where each developer works in their own fork and an integration manager coordinates the merging of contributions by each team member into main. Team members are expected to regularly monitor for changes and keep their branches updated. 

### Development Team
* Maddox Nehls
* Besher Al Maleh
* Vincewa Tran
* George Doujaiji

### Git Repository Structure 

```
main                    - Production-ready code
[username]/dev          - Team members forks
or
[username]/task-##      - Task specific branching (optional but recommended)
```

### Workflow 

Starting a new task

```
# Sync your fork's dev branch with upstream
git fetch upstream
git checkout dev
git merge upstream/dev

# Create task branch from dev
git checkout -b task-##
```

Pushing to your fork (task -> fork)

```
git push origin task-18
```

Keeping branches updated 

```
# While on task-18
git fetch upstream
git merge upstream/dev

```

### Pull Request & Review Process 
1. Prepare for PR 
- update branch
- run tests and verify functionality 
2. Create a Pull Request
- include task and functionality in the title
- detail what was completed and note any blockers
3. Code Review
- just one approval required for merging
- reviewer should leave detailed comments for required fixes
- address reviewer comments by pushing to the same branch
4. After Approval
- delete task branch 
- update local repository

#### How Our Branching Strategy Prevents Conflicts/Confusion
By keeping all development work in isolated task branches and protecting main, our workflow ensures that stable code is never modified directly. Regularly syncing branches with upstream changes helps catch integration issues early and reduces large merge conflicts. Requiring pull requests with at least 1 approval, resolved review comments, and re-approval after new commits ensures that all changes are reviewed and clearly understood before merging. This process keeps collaboration organized, maintains a stable codebase, and minimizes confusion as multiple team members work in parallel.

### Commit Messages 
```
Task-## AND/OR functional area AND/OR purpose (addition/testing/deletion)
- detailed explanation of changes
- reference an issue # if applicable
- note breaking changes
```

### Merge Conflicts 
1. Fetch latest from upstream
```
git fetch upstream
git checkout task-18
git merge upstream/dev
```
2. Resolve conflicts in the editor 
3. Test
4. Push 

### Git Command Quick Reference 
```
# Setup upstream remote (one-time)
git remote add upstream https://github.com/organization/repo.git

# Daily sync
git checkout dev
git pull upstream dev
git push origin dev

# Create feature branch
git checkout -b task-18

# Update feature branch
git checkout task-18
git merge upstream/dev

# After PR merge
git checkout dev
git pull upstream dev
git branch -d task-18
git push origin --delete task-18  # Delete remote branch
```


**Version**: 1.0 (Preliminary) | **Last Updated**: January 2026