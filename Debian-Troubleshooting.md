## Frozen Login Screen (SDDM, Wayland, Nvidia, KDE Plasma)

- Problem Started: 2025
- Problem Solved: 2025-12-16

When logging in (not using recovery mode), cursor will blink once in the login screen and then will freeze. Cursor still moves, but page is not interactive. Can always get into system using recovery mode, and do not have issues once booted. I think it's an SDDM issue.

### Solution
- Installed [this](https://github.com/Keyitdev/sddm-astronaut-theme/tree/master) theme and the problem went away. My guess is that this has some check-and-wait logic for GPU initialization that the default themes don't

### System
- Debian 13
- KDE Plasma 6.3.6
- Wayland
- Polybooting with Windows 11 and NixOS
- Dell XPS 15 9530
- NVIDIA driver version 580.95.05

### Notes
- After booting normally, then running TTY, then quitting and booting normally, did not have freeze.