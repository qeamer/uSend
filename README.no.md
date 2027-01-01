<p align="center">
  <a href="README.md"><img src="bilder/en.svg" width="56" alt="English"></a>
  <a href="README.no.md"><img src="bilder/no-valgt.svg" width="56" alt="Norsk"></a>
  <a href="README.de.md"><img src="bilder/de.svg" width="56" alt="Deutsch"></a>
  <a href="README.es.md"><img src="bilder/es.svg" width="56" alt="Español"></a>
  <a href="README.fr.md"><img src="bilder/fr.svg" width="56" alt="Français"></a>
</p>

<p align="center"><img src="bilder/guide-no.webp" width="820" alt="uSend – enkel fildeling fra mobil til PC"></p>

<p align="center"><img src="bilder/guide-phones-no.webp" width="820" alt="uSend – mobil til mobil, uten PC"></p>

<p align="center">
  <a href="https://github.com/qeamer/uSend/releases/latest/download/uSend-Setup.exe"><img src="bilder/last-windows.svg" width="170" alt="Windows: uSend-Setup.exe"></a>
  <a href="https://github.com/qeamer/uSend/releases/latest/download/uSend.apk"><img src="bilder/last-android-no.svg" width="170" alt="Android: uSend.apk"></a>
  <br>
  <a href="#slik-virker-det"><img src="bilder/last-ios-no.svg" width="170" alt="iPhone: legg til på Hjem-skjerm"></a>
  <a href="https://github.com/qeamer/uSend/releases/latest/download/uSend-linux-x86_64.tar.gz"><img src="bilder/last-linux.svg" width="170" alt="Linux: Ubuntu and Arch"></a>
</p>

<p align="center"><sub>Omtrent 0,1 s oppstart · PC-program 1,5 MB · Android-app 33 kB · Kryptert med TLS</sub></p>

## Slik virker det

1. Start **uSend** på PC-en.
2. Skann QR-koden med mobilen, på samme Wi-Fi.
3. Trykk *Send bilder og filer*, eller dra filer inn i vinduet for å hente dem på mobilen.

Nettleseren varsler om sertifikatet første gang. Det er din egen PC sitt.

## Installer

- **Windows 10/11:** kjør `uSend-Setup.exe`. Den er ikke signert, så Windows kan advare.
- **Linux x86_64** (glibc 2.39+): pakk ut, og kjør `sh uSend/install.sh`.
- **iPhone:** åpne siden i Safari, *Del → Legg til på Hjem-skjerm*. Ikke testet ennå.
- **Android:** last ned `uSend.apk` på mobilen og tillat installasjonen. Ikke på Google Play ennå. Åpne den og trykk *Skann QR-kode*. Mobil til mobil: trykk *Min QR-kode* på den ene og skann med den andre.

## Trygt

Kryptert på ditt eget nett. Ingen konto, sky, reklame eller sporing. Alle med QR-koden kan sende filer til PC-en din, så ikke del den.

[Endringslogg](CHANGELOG.md) · [Privacy](PRIVACY.txt) · [Personvern](PERSONVERN.txt) · [Fontlisens](FONT-LICENSE.txt) · [ZXing](ZXING-LICENSE.txt) (logoen bygger på Lora)

© 2026 Kent Nygjerdet
