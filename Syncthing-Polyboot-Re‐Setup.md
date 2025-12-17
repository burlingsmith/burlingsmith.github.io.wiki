2025-12-16:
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