# Dead Node downloads

Dead Node is the Windows helper for [Dead Studio](https://dead-studio.com). It runs AI work on your own PC.

**[Download Dead Node 0.6.1 for Windows](https://github.com/oryxeleven/dead-node-releases/raw/main/Dead-Node-Setup-0.6.1.exe)** (x64 and ARM64)

- Run the installer. It installs for your Windows user only and needs no administrator rights.
- Dead Node is code-signed by Christopher Barrett (Dead Pixel Crew). While the signature is new, Windows may still show "Windows protected your PC" for a while: choose **More info**, then **Run anyway**.
- After that it lives as an icon near the clock. Open it from there or from the Start menu.
- From 0.5.0 on, Dead Node tells you when an update is ready and can install it for you. Version 0.4.0 cannot update itself: install 0.5.0 over it once.
- To link a PC to your studio: in Dead Studio open Dead Node and choose Connect a PC, then type the code in Dead Node under Setup, Dead Studio.

## Files

| File | What it is |
| --- | --- |
| `Dead-Node-Setup.exe` | The latest installer. |
| `Dead-Node-Setup-<version>.exe` | The same installer under its version, which the updater downloads. |
| `SHA256SUMS.txt` | SHA-256 of each installer. |
| `update.json` | What installed copies read to find a newer version. |

This repository holds released installers only. Each one was built and tested on Windows x64 and ARM64 before it was put here.
