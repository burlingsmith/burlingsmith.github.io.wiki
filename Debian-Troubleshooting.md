## Frozen Login Screen (SDDM, Wayland, Nvidia, KDE Plasma)

When logging in (not using recovery mode), cursor will blink once in the login screen and then will freeze. Cursor still moves, but page is not interactive. Can always get into system using recovery mode, and do not have issues once booted. I think it's an SDDM issue.

### Solution
- Once in GUI, go to System Settings > Login Screen (SDDM) and set to "Debian Breeze"

### System
- Debian 13
- KDE Plasma 6.3.6
- Wayland
- Polybooting with Windows 11 and NixOS
- Dell XPS 15 9530
- NVIDIA driver version 580.95.05

### Steps Taken
1. Run journalctl in tty, lo
2. Run sudo dpkg-reconfigure sddm 
3. Create /etc/sddm.conf with [Theme]\nCurrent=breeze

### Notes
- After booting normally, then running TTY, then quitting and booting normally, did not have freeze.