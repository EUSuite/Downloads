# EUSuite

Scriptum writes documents and Podium makes presentations. The EUSuite Installer fetches them, with the languages you want, and keeps them up to date. The complete installer has everything inside, for a computer without internet.

## Download

Nothing is released yet. There are only test versions.

## Test versions

These are for trying things out, and may have faults. In the installer, tick "Get test versions". The complete one has that ticked already.

| | Installer | Complete installer |
|---|---|---|
| Windows 10 and 11 | [Download](https://github.com/EUSuite/Downloads/releases/download/installer-0.4.0/EUSuite-Setup-0.4.0.exe) (1 MB) | [Download](https://github.com/EUSuite/Downloads/releases/download/complete-4/EUSuite-Setup-0.4.0-offline-test.exe) (132 MB) |
| Mac with Apple silicon | [Download](https://github.com/EUSuite/Downloads/releases/download/installer-0.4.0/EUSuite-Installer-0.4.0-mac-arm64.dmg) (6 MB) | [Download](https://github.com/EUSuite/Downloads/releases/download/complete-4/EUSuite-Installer-0.4.0-mac-arm64-offline-test.dmg) (147 MB) |
| Linux | [Download](https://github.com/EUSuite/Downloads/releases/download/installer-0.4.0/eusuite-installer-0.4.0-linux-amd64.tar.gz) (2 MB) | [Download](https://github.com/EUSuite/Downloads/releases/download/complete-4/eusuite-installer-0.4.0-linux-amd64-offline-test.tar.gz) (137 MB) |

On Linux, unpack the file and open `eusuite-installer` in the folder. Windows and macOS warn that they do not know who made the installer, because it has no certificate yet.

The programs work without a connection to the internet, and your documents stay on your computer.

This repository holds only what is handed out. The installer reads the file `manifest`, which is signed, and takes nothing that is not in it.
