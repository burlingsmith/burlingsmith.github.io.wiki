## Shared Syncthing Database on Polyboot Setup

### TL;DR

Requirements:
- Shared partition accessible to all OS's 

Steps:

1. Make sure everything is done syncing on your device before proceeding
2. Install Syncthing on each OS. Must be version 1.X or 2.X on all OS's (either is fine, they just can't mix)
3. On a Linux setup, shut down Syncthing and move all configuration files (usually in `~/.local/state/syncthing/`) to the shared partition
4. Create a symlink where the configuration files originally were to the moved files
5. On your other OS's, in their syncthing config folder, replace all `*.pem` files and `index-v2` (or v1.X equivalent) with symlinks to those on the shared partition

### Notes
- I used `mklink` for Windows symlinks 
- NixOS is weird. I recommend setting `overrideDevices = false; overrideFolders = false;` to make it behave more in-line with other distros

### Journal

#### 2025-12-16

- Uninstalled Ubuntu a few weeks ago. System was configured back then for dual-boot Syncthing with Windows. Windows is still configured for Syncthing using the same file layout. Goal is to setup Syncthing using same file structure on Debian.
- Files are all on shared storage drive 
- Done with Syncthing 2.0.12 on both Windows and Debian

1. Login to Windows, ensure Syncthing is all sync'd up, pause everything
2. Login to Debian, [install Syncthing](https://apt.syncthing.net)
3. `ln -s /path/to/common/syncthing/XYZ /home/myusername/.local/state/syncthing/XYZ` where common syncthing is directory on shared drive containing cert.pem, index-v2, etc (using symlinks on Windows side) and XYZ are the files EXCEPT config.xml
4. Start syncthing (and configure to start on boot)
5. Update paths from what they were when I was using Ubuntu

Final setup is like this:
- Drive shared between OS's contains the files as dictated by Debian
- Debian symlinks the whole directory to ~/.local/state/syncthing
- Windows symlinks ONLY index-v2/ and *.pem files (not sure if all), not the config (since drive mappings are different)