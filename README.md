![uSend – files between phone and PC over Wi-Fi](bilder/topp.svg)

**Send photos, videos and files between your phone and PC.** Scan the QR code, tap send. Nothing goes over the internet.

![Key figures](bilder/tall.svg)

## Install

Click a tile to download from the [latest release](https://github.com/qeamer/uSend/releases/latest). iPhone needs no download.

<p align="center">
  <a href="https://github.com/qeamer/uSend/releases/latest/download/uSend-Setup.exe"><img src="bilder/last-windows.svg" width="240" alt="Windows: uSend-Setup.exe"></a>
  <a href="https://github.com/qeamer/uSend/releases/latest/download/uSend.apk"><img src="bilder/last-android.svg" width="240" alt="Android: uSend.apk"></a>
  <br>
  <a href="#how-it-works"><img src="bilder/last-ios.svg" width="240" alt="iPhone: Add to Home Screen"></a>
  <a href="https://github.com/qeamer/uSend/releases/latest/download/uSend-linux-x86_64.tar.gz"><img src="bilder/last-linux.svg" width="240" alt="Linux: Ubuntu and Arch"></a>
</p>

<img align="right" src="bilder/installer.png" width="216" alt="Install screen with language, folder choice and an Install button">

- **Windows:** run `uSend-Setup.exe`, pick English or Norwegian and a folder, then click *Install*. You get shortcuts on the desktop and in the Start menu. Remove it under *Installed apps*.
- **Android:** open `uSend.apk` on the phone and allow the installation. The app follows the phone's language.
- **iPhone:** scan the QR code, open the page in Safari and choose *Share → Add to Home Screen*. Not tested yet.
- **Linux (x86_64):** unpack `uSend-linux-x86_64.tar.gz` and run `sh uSend/install.sh`. No `sudo`. Remove with `--remove`. Needs glibc 2.39 or newer (Ubuntu 24.04+, Arch). Uses port 8443. Tested on Ubuntu 26.04 in WSL, not on Arch.

The program is not signed, so Windows may warn about an unknown publisher.

<br clear="right">

## What it looks like

| PC | Phone: get from PC | Phone: send to PC |
| :---: | :---: | :---: |
| <img src="bilder/pc.png" width="216" alt="uSend on the PC with a QR code"> | <img src="bilder/mobil-hent.png" width="220" alt="Files ready to download, with Get all and Remove all"> | <img src="bilder/mobil-mappe.png" width="220" alt="Folder choice and the Send photos and files button"> |

*The QR code in the picture is an example.*

## How it works

1. Start **uSend** on the PC.
2. Scan the QR code with the phone. Both must be on the same network.
3. **To the PC:** tap *Send photos and files*. **To the phone:** drag files into the window, then tap *Get* or *Get all*.

The browser warns about an unknown certificate the first time. It is your own PC's certificate.

**Android app (optional):** install `uSend.apk`, open the link from the QR code, tap *Share → uSend → Connect*. After that you can share straight from the gallery, without warnings.

- **Direct transfer** on: files go straight to `Documents\uSend Files`.
- **Direct transfer** off: pick or type a subfolder first.

## Encryption and security

- All traffic uses **HTTPS (TLS)**. Plain `http` is not available.
- The PC creates its **own certificate**. The Android app accepts only that one (its fingerprint is part of the QR code).
- The private key is locked to your Windows user (DPAPI). On Linux it is kept in a folder only you can read.
- The link contains a **random code** of 12 characters. Only devices on the local network get in.
- The phone can only download files you have dragged in, and only save inside the receive folder. Nothing is overwritten.

In an ordinary browser you accept the certificate yourself, so it cannot confirm that it is your PC. Anyone with the QR code has access. To change the code, delete `nokkel.txt` and restart.

## Privacy

uSend sends files between your phone and PC over your own local network, encrypted. No account, cloud service, ads or tracking. uSend does not connect to the internet, and the developer receives no data.

The PC stores: the files you receive, the chosen folder and language, the code in the link, the certificate and the private key. Installing creates shortcuts, and on Windows an entry under Installed apps. A temporary file exists while a transfer is running.

The phone stores: the Android app keeps the link to your PC, the files you download (in Downloads) and ordinary web view data. A temporary copy is deleted after sending, but may remain if the app is interrupted. A browser may keep the link in its history, the certificate exception, your direct transfer setting and folder names you have typed.

Who has access: anyone on the same network who has the QR code or link can send files to the PC, see the names of the subfolders in the receive folder, and see, download or remove the files you have dragged in. Do not share the code.

Files are sent unchanged, so photos may contain location and time. Uninstalling removes uSend's settings, not the files you have received.

Your browser, Windows, Android and Linux have their own settings and logging that uSend does not control. Norwegian version: [PERSONVERN.txt](PERSONVERN.txt).

## Speed

Written in **Rust**, with no UI framework.

| Measured on one PC | |
| :--- | :--- |
| Startup to drawn window (Windows) | about 30 ms |
| PC sending (internal, encrypted) | about 900 MB/s |
| PC receiving (internal, encrypted) | about 560 MB/s |
| 7 GB video, PC → phone over Wi-Fi | 1 min 19 s |
| 7 GB video, phone → PC over Wi-Fi | 3 min 28 s |

In practice the network and the phone set the pace.

## Stress tested

Run on the same machine as the server, on Windows and on Ubuntu in WSL: 500 files with 16 at a time, 100 files with the same name, a 1 GB file, 1000 page views, hostile file names and interrupted transfers. All passed. With 300 stalled connections, new ones are refused for up to 15 seconds before it works again. Memory use stayed under 25 MB.

## Specs

| | |
| :--- | :--- |
| PC | Windows 10/11, x64. Tested on Windows 11. |
| Linux | X11, or Wayland through XWayland. `zenity` or `kdialog` to choose a folder. |
| Android app | Android 8 or newer. *Get* in the app needs Android 10. |
| iPhone | Through the browser (not tested yet) |
| Languages | English and Norwegian |
| Sizes | `uSend.exe` 1.4 MB · `uSend.apk` 29 kB · Linux package 1 MB |
| File types | All. Windows shortcuts such as `.lnk` get `_` after the name. |
| Limits | 50 GB per file to the PC. 5 GB of disk is always kept free. |
| Port | 443, otherwise 8443–8462 |

---

The logo, and the text in the Linux version, use a font based on Lora by The Lora Project Authors, under the [SIL Open Font License](FONT-LICENSE.txt).

© 2026 Kent Nygjerdet
