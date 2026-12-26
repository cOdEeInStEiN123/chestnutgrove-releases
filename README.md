# ChestnutGrove installers

This repository holds only the **installers** of ChestnutGrove's desktop apps. Each installer is in the **Releases**
of this repository. The code is not here.

## ChestnutGrove Blockchain Lab

A free app that runs a small blockchain on your own computer: four validators that agree on every block. It goes with
the free course at https://chestnut.gincly.com/learn/blockchain-lab/ (English, Arabic and Spanish).

- **Windows 10 or 11, 64-bit.** One file installs everything, for your user only: no administrator rights, nothing
  else to set up first, and nothing goes to the internet once it is downloaded.
- **Development versions** (named `0.3.0.dev<build>`) are marked as pre-releases.
- **Check your download:** each release lists the file's SHA-256. In PowerShell:
  `Get-FileHash .\ChestnutGrove-Blockchain-Lab-Setup-<version>.exe -Algorithm SHA256`
- The installer is not yet signed with a paid certificate, so Windows may say "Windows protected your PC": click
  **More info**, check the file's name, then **Run anyway**.

Licence: Apache-2.0. Test network and practice coins only: nothing here is worth money.
