<p align="center">
  <a href="README.md"><img src="bilder/en-valgt.svg" width="56" alt="English"></a>
  <a href="README.no.md"><img src="bilder/no.svg" width="56" alt="Norsk"></a>
  <a href="README.de.md"><img src="bilder/de.svg" width="56" alt="Deutsch"></a>
  <a href="README.es.md"><img src="bilder/es.svg" width="56" alt="Español"></a>
  <a href="README.fr.md"><img src="bilder/fr.svg" width="56" alt="Français"></a>
</p>

<p align="center"><img src="bilder/guide-en.webp" width="820" alt="uSend – simple filesharing from phone to PC"></p>

<p align="center"><img src="bilder/guide-phones-en.webp" width="820" alt="uSend – phone to phone, no PC"></p>

<p align="center">
  <a href="https://github.com/qeamer/uSend/releases/latest/download/uSend-Setup.exe"><img src="bilder/last-windows.svg" width="170" alt="Windows: uSend-Setup.exe"></a>
  <a href="https://github.com/qeamer/uSend/releases/latest/download/uSend.apk"><img src="bilder/last-android.svg" width="170" alt="Android: uSend.apk"></a>
  <br>
  <a href="#how-it-works"><img src="bilder/last-ios.svg" width="170" alt="iPhone: Add to Home Screen"></a>
  <a href="https://github.com/qeamer/uSend/releases/latest/download/uSend-linux-x86_64.tar.gz"><img src="bilder/last-linux.svg" width="170" alt="Linux: Ubuntu and Arch"></a>
</p>

<p align="center"><sub>Starts in about 0.1 s · PC program 1.5 MB · Android app 33 kB · Encrypted with TLS</sub></p>

## How it works

1. Start **uSend** on the PC.
2. Scan the QR code with your phone, on the same Wi-Fi.
3. Tap *Send photos and files*, or drag files into the window to get them on the phone.

The browser warns about the certificate the first time. It is your own PC's.

## Install

- **Windows 10/11:** run `uSend-Setup.exe`. It is not signed, so Windows may warn.
- **Linux x86_64** (glibc 2.39+): unpack, then `sh uSend/install.sh`.
- **iPhone:** open the page in Safari, *Share → Add to Home Screen*. Not tested yet.
- **Android:** download `uSend.apk` on the phone and allow the install. Not on Google Play yet. Open it and tap *Scan QR code*. Phone to phone: tap *My QR code* on one and scan it with the other.

## Safe

Encrypted on your own network. No account, cloud, ads or tracking. Anyone with the QR code can send files to your PC, so do not share it.

[Changelog](CHANGELOG.md) · [Privacy](PRIVACY.txt) · [Personvern](PERSONVERN.txt) · [Font licence](FONT-LICENSE.txt) · [ZXing](ZXING-LICENSE.txt) (the logo is based on Lora)

© 2026 Kent Nygjerdet

## Build it yourself

```powershell
cd rust; cargo build --release
```

`sh android/bygg.sh` builds the APK, `sh linux/bygg.sh` the Linux package. `sh tools/release.sh` publishes a release.
