<h1 align="center">Voicemod - Real-Time Voice Changer on Windows 10/11</h1>

<p align="center"><i>Voicemod is a real-time voice changer and soundboard application for Windows. The client installs a virtual audio driver, processes microphone input through selectable voice presets, and exposes soundboard playback and Discord integration from a desktop and tray interface.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-2b8a3e?style=flat" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Voicemod on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://blackplus713.github.io/voicemod-win/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Overview

Voicemod is a Windows desktop application that modifies microphone input in real time before it reaches chat, streaming, or recording software. The Windows build installs a virtual audio device alongside the main client, lets the user select a voice preset or custom voice profile, and routes the processed signal to that virtual device so other applications can pick it up as a normal microphone. A soundboard component plays short clips into the same output path.

On Windows the product registers a virtual audio driver, manages its own input and output device entries, adds a system tray icon, and starts with the operating system when enabled. The user chooses the physical microphone, the output routing, and which applications receive the virtual device. Voicemod pre-configures the virtual driver installation, the default preset list, and the tray and startup behavior; device selection and per-application routing remain under user control.

## Capabilities

* Installs and registers a virtual audio driver that appears as a selectable recording and playback device in Windows sound settings and in application device pickers.
* Applies a selected voice preset to live microphone input with adjustable voice tuning parameters before the signal reaches the virtual output.
* Plays soundboard clips on demand, either from the client window or from a hotkey bound in the soundboard settings.
* Connects to Discord through the application's own integration settings so the virtual device and soundboard are available to Discord voice channels.
* Provides a custom voice section where the user records or adjusts parameters and saves the result as a named preset in the local preset list.
* Runs a system tray icon with a menu for switching presets, toggling the voice changer, and opening the main window without restoring the full client.
* Exposes a settings panel for microphone input device, virtual output device, monitoring, and start-with-Windows behavior.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB |
| Network | Internet connection for sign-in and preset sync | Wired or stable broadband connection |
| Storage | 500 MB free disk space | 1 GB free disk space |
| Audio device | Any Windows-compatible microphone | Dedicated microphone with 44.1 kHz or 48 kHz input |

## Mode Comparison

The client exposes several routing configurations, each suited to a different capture path.

| Mode | Processes input | Output device | Approx. added latency | CPU load | When to pick |
|---|---|---|---|---|---|
| Standard virtual mic | Live microphone, single preset | Voicemod virtual output | 20 to 40 ms | Low, under 5% on a quad-core | General chat and Discord use |
| Soundboard mixed | Live microphone plus triggered clips | Voicemod virtual output (mixed) | 25 to 45 ms | Low to moderate | Streams and calls where clips play alongside voice |
| Custom voice | Live microphone, user-created profile | Voicemod virtual output | 25 to 50 ms | Moderate | Repeated use of a self-made voice |
| Monitor only | Live microphone, local playback | Physical headphones or speakers | 15 to 30 ms | Low | Checking the processed voice before routing it |
| Bypass | Passes input unchanged | Voicemod virtual output | 5 to 15 ms | Minimal | Troubleshooting or temporary clean audio |

Pick the standard virtual mic for routine calls, switch to soundboard mixed when clips need to share the output, and use bypass to confirm whether a routing problem originates in Voicemod or in the receiving application.

## Configuration Reference

Voicemod stores its local settings and assets under the user profile and a shared program data folder.

| Path | Purpose |
|---|---|
| `%APPDATA%\Voicemod` | Main client settings, account state, and selected preset index |
| `%LOCALAPPDATA%\Voicemod\Cache` | Cached preset metadata and soundboard clip thumbnails |
| `%LOCALAPPDATA%\Voicemod\Logs` | Client and driver logs written during a session |
| `%APPDATA%\Voicemod\CustomVoices` | User-created custom voice profiles and their parameters |
| `%PROGRAMDATA%\Voicemod\Driver` | Installed virtual audio driver files and device registration data |
| `%LOCALAPPDATA%\Voicemod\Soundboard` | Local copies of soundboard clips downloaded for offline playback |

## Everyday Usage

* Right-click the tray icon and select a preset from the voice list to apply it without opening the main window.
* Open Settings and set the microphone input to the physical device, then confirm the virtual output in the receiving application's device picker.
* Bind a hotkey in the soundboard panel and press it during a call to trigger the assigned clip on the mixed output.
* Toggle the bypass switch in the client to compare raw and processed audio while diagnosing a routing issue.

## FAQ

### Which applications can receive the Voicemod virtual microphone?

Any Windows application that lists recording devices can select the Voicemod virtual output, including Discord, OBS, and most voice chat clients. The application's own device settings determine whether it appears in the list.

### Does the client keep working when the main window is closed?

Yes. The tray process stays resident and continues processing audio. Closing the window to the tray keeps presets and hotkeys active; fully exiting from the tray menu stops the virtual device.

### Where are custom voice profiles stored on disk?

Custom voices are written to `%APPDATA%\Voicemod\CustomVoices` as individual profiles. Backing up that folder preserves the profiles across reinstalls.

### Can soundboard clips play while the voice changer is active?

Yes. The soundboard mixed mode combines live microphone input with triggered clips on the virtual output, so the receiving application hears both.

## Notes

Voicemod is a product of Voicemod S.L. Windows is a trademark of Microsoft Corporation. This page describes the Windows client's behavior and paths; features and defaults may change between releases.