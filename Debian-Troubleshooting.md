## Frozen Login Screen (Wayland)

When logging in (not using recovery mode), cursor will blink once in the login screen and then will freeze. Can always get into system using recovery mode, and do not have issues once booted. I think it's an SDDM issue.

### System
- Debian 13
- KDE Plasma 6.3.6
- Wayland
- Polybooting with Windows 11 and NixOS
- Dell XPS 15 9530
- NVIDIA driver version 580.95.05

### Steps Taken
1. Run journalctl in tty