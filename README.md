<h1 align="center">NVIDIA Broadcast 2 - AI Audio and Video Effects on Windows 10/11</h1>

<p align="center"><i>NVIDIA Broadcast 2 applies RTX-accelerated noise removal, room echo cancellation, and webcam background effects to any microphone or camera on Windows 10/11. This page documents system requirements, configuration paths, CLI flags, shortcuts, and fixes for streamers, remote workers, and admins deploying it on RTX workstations.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-7c3aed?style=flat" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="NVIDIA Broadcast 2 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://veronika-xu-03.github.io/nvidia-broadcast-2/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#mode-comparison">Mode Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

NVIDIA Broadcast 2 is a Windows application that runs AI effects on the Tensor Cores of an NVIDIA RTX GPU and exposes the processed result as virtual audio and video devices that any conferencing or streaming app can select.

### What It Does

It creates virtual microphones and cameras. Audio effects remove background noise, suppress room echo and reverb, and normalize voice level. Video effects blur, replace, or remove the background, auto-frame the subject, and reduce video noise.

### Who It Is For

Streamers, podcasters, remote workers, and IT administrators who need consistent audio and video quality across OBS, Teams, Zoom, Discord, and Webex without external hardware.

### What Ships in the Build

The installer deploys the Broadcast host application, the virtual device drivers (NVIDIA Broadcast Audio and NVIDIA Broadcast Video), and the effect runtime that binds to the installed NVIDIA display driver.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 64-bit (21H2) | Windows 11 64-bit (23H2 or later) |
| CPU | Intel Core i5 or AMD Ryzen 5 | Intel Core i7 or AMD Ryzen 7 |
| RAM | 8 GB | 16 GB |
| GPU | NVIDIA GeForce RTX 2060 | NVIDIA GeForce RTX 4070 or higher |
| Display driver | NVIDIA Studio or Game Ready 551.xx | Current Studio Driver branch |
| Storage | 1 GB free for app and models | 2 GB free on an SSD |

## Key Features

* **Noise Removal** , strips fans, keyboards, and HVAC hum from the microphone using an RTX inference pass.
* **Room Echo Removal** , subtracts reverb and echo from untreated rooms without acoustic panels.
* **Background Blur** , applies a selectable blur strength to the camera feed at up to 4K.
* **Background Replacement** , swaps the webcam background for an image or removes it entirely.
* **Auto Frame** , tracks and centers the speaker inside the camera frame.
* **Video Noise Removal** , reduces sensor grain on low-light webcams.
* **Virtual Devices** , publishes processed audio and video to any DirectShow or WASAPI consumer.
* **Per-App Device Routing** , lets each conferencing app pick the virtual mic and camera independently.

## Configuration

| Path | Purpose |
|------|---------|
| `%LOCALAPPDATA%\NVIDIA Corporation\NVIDIA Broadcast\` | Per-user settings, effect presets, and cached model files |
| `%LOCALAPPDATA%\NVIDIA Corporation\NVIDIA Broadcast\logs\` | Runtime logs for the host and effect processors |
| `%APPDATA%\NVIDIA Corporation\NVIDIA Broadcast\` | Roaming profiles and user-level UI state |
| `%PROGRAMDATA%\NVIDIA Corporation\NVIDIA Broadcast\` | Machine-wide defaults and driver registration data |
| `%PROGRAMDATA%\NVIDIA Corporation\NVIDIA Broadcast\Presets\` | Shared effect presets available to all users |
| `%PROGRAMFILES%\NVIDIA Corporation\NVIDIA Broadcast\` | Application binaries and helper executables |

| Setting | Default | Notes |
|---------|---------|-------|
| Start with Windows | Off | Enables tray launch and preloads virtual devices at login |
| Start minimized to tray | Off | Hides the main window on launch |
| Active microphone | System default | Selects which physical device the virtual mic maps to |
| Active camera | System default | Selects the source device for video effects |
| Noise Removal strength | 100% | Range 0 to 100; lower values preserve ambient character |
| Background effect | None | Options: None, Blur, Replace, Remove |
| Check for updates | On | Toggles the automatic update check against NVIDIA servers |

## Mode Comparison

| Video Effect | GPU Cost (RTX 4070, 1080p30) | Latency Added | Best For |
|--------------|------------------------------|---------------|----------|
| None (passthrough) | Under 1% | Under 1 ms | Baseline, verify virtual camera is wired correctly |
| Background Blur | 3 to 5% | 4 to 6 ms | Casual calls where real background must stay hidden |
| Background Replace | 4 to 6% | 5 to 8 ms | Branded streams and presentations |
| Background Remove | 4 to 7% | 6 to 9 ms | Green-screen-free compositing in OBS |
| Auto Frame | 5 to 8% | 8 to 12 ms | Solo presenters moving around a room |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Open main window | `Ctrl+Shift+B` |
| Toggle Background Blur on or off | `Ctrl+Shift+K` |
| Toggle Noise Removal on or off | `Ctrl+Shift+M` |
| Toggle Room Echo Removal | `Ctrl+Shift+E` |
| Cycle background effect modes | `Ctrl+Shift+N` |
| Mute virtual microphone | `Ctrl+Shift+X` |
| Show tray context menu | `Win+B` then `Down` then `Enter` |
| Copy current effect preset name | `Ctrl+Shift+C` |
| Restore minimized window | `Ctrl+Shift+R` |
| Quit application | `Ctrl+Q` |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `--minimized` | none | Launch the host directly to the system tray |
| `--device-list` | none | Print all physical and virtual devices to stdout |
| `--set-mic` | device name | Bind the virtual microphone to a named capture device |
| `--set-camera` | device name | Bind the virtual camera to a named video source |
| `--effect` | `blur`, `replace`, `remove`, `none` | Set the active video effect on launch |
| `--preset` | preset name | Load a saved preset from the shared Presets folder |
| `--log-level` | `error`, `warn`, `info`, `debug` | Override the log verbosity for the session |
| `--no-autostart` | none | Ignore the Start with Windows setting for this run |

```
NVIDIA_Broadcast.exe --minimized --effect blur --log-level info
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | Clean shutdown |
| 1 | Generic runtime failure |
| 2 | GPU or driver not supported |
| 3 | Virtual device driver failed to register |
| 4 | Invalid command-line argument |

## Troubleshooting

### Virtual Camera Not Listed in App

The conferencing app does not show "NVIDIA Broadcast" in its camera dropdown.

1. Confirm the host is running and the virtual camera toggle is enabled.
2. Open Windows Settings, Privacy and security, Camera, and confirm desktop app access is on.
3. Restart the target app after the virtual camera has been enabled.
4. Re-register the device by running the installer's Repair option.

### Microphone Produces Static or Dropouts

The virtual microphone works but the audio contains clicks or periodic gaps.

1. Set the virtual mic sample rate to 48 kHz and 16-bit in the Windows sound control panel.
2. Disable audio enhancements on the physical microphone in Device Properties.
3. Lower Noise Removal strength below 80% to reduce inference stalls.
4. Confirm the GPU is not saturated by another CUDA workload.

### Effects Do Not Engage at 4K

Background Blur or Replace fails when the webcam is set to 4K.

1. Drop the source camera to 1080p in the camera's control panel or in NVIDIA Broadcast.
2. Verify VRAM headroom in Task Manager; close other GPU-accelerated apps.
3. Update to the current NVIDIA Studio Driver.
4. Re-enable the effect and confirm the mode indicator turns active.

### High GPU Usage on Idle

The host consumes 20% or more GPU time while no app is capturing.

1. Turn off Start with Windows if the virtual devices are not needed constantly.
2. Disable effects on unused audio and video devices.
3. Set the app to exit from the tray when done, rather than minimizing.
4. Check for a pending application update, which may include inference fixes.

## FAQ

### Does NVIDIA Broadcast 2 work with non-RTX GPUs?

No. The effect pipeline requires an RTX GPU with Tensor Cores; GTX, MX, and Quadro non-RTX parts are rejected at launch with exit code 2.

### Can two conferencing apps use the virtual camera simultaneously?

Yes. The virtual camera is a shared DirectShow source and can be consumed by multiple clients at once, though the host applies the same effect stack to all consumers.

### Does it capture audio from a virtual audio cable?

The microphone pipeline accepts any WASAPI capture endpoint, including virtual cables like VB-Cable, so routing through a mixer before Broadcast is supported.

## Notes

NVIDIA, GeForce RTX, and NVIDIA Broadcast are trademarks of NVIDIA Corporation. This page documents configuration and usage of the official NVIDIA Broadcast 2 release for Windows 10/11; refer to NVIDIA's own release notes for driver-specific behavior.