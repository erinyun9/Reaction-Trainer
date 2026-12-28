# Reaction Trainer

A hands-free random number voice caller and strict interval workout timer for adults and kids.

**Live App:** https://erinyun9.github.io/Reaction-Trainer/

## Features

- **Configurable Number Pool (`1` to `N`)**: Choose any range from `2` to `20` (default `1–4`), with an optional setting to avoid back-to-back repeats.
- **Flexible Call Pace**: Switch live between randomized intervals (default `1.0s–2.0s`) and fixed intervals (`0.5s–15.0s`).
- **Strict Multi-Set Interval Timer**: Default `45s work × 4 sets / 15s rest`, with exact boundary chimes at phase transitions and all inter-set voice prompts scheduled inside the rest window so zero active work time is lost.
- **Timer-Only Mode**: One-click toggle to mute number callouts and use it as a clean interval workout timer.
- **Bilingual UI & Built-in Speech**: Top-level `中文 | EN` toggle automatically syncs both interface text and built-in Web Speech API voice language, with smart natural-voice ranking and automatic silent-voice failover.
- **Focus View & Collapsible Advanced Settings**: Keep the stage uncluttered during workouts while keeping voice, audio style, cue volume (`100%` default), speed, and extra preferences one click away under Advanced Settings.
- **Zero Backend / Zero Login**: Single static `index.html` file; preferences stay in each user's own browser (`localStorage`), with automatic light and dark theme support.
