<p align="center">
  <a href="README.md"><img src="bilder/en.svg" width="80" alt="English"></a>
  <a href="README.no.md"><img src="bilder/no-valgt.svg" width="80" alt="Norsk"></a>
  <a href="README.sv.md"><img src="bilder/sv.svg" width="80" alt="Svenska"></a>
  <a href="README.da.md"><img src="bilder/da.svg" width="80" alt="Dansk"></a>
  <br>
  <a href="README.de.md"><img src="bilder/de.svg" width="80" alt="Deutsch"></a>
  <a href="README.es.md"><img src="bilder/es.svg" width="80" alt="Español"></a>
  <a href="README.fr.md"><img src="bilder/fr.svg" width="80" alt="Français"></a>
</p>

<p align="center"><img src="bilder/topp-no.svg" alt="uSend – enkel fildeling fra mobil til PC"></p>

<p align="center"><img src="bilder/tall-no.svg" alt="Omtrent 30 ms oppstart, PC-program 1,4 MB, Android-app 29 kB, kryptert med TLS"></p>

<p align="center">
  <a href="https://github.com/qeamer/uSend/releases/latest/download/uSend-Setup.exe"><img src="bilder/last-windows.svg" width="42%" alt="Windows: uSend-Setup.exe"></a>
  <img src="bilder/last-android-no.svg" width="42%" alt="Android: kommer på Google Play">
  <br>
  <a href="#slik-virker-det"><img src="bilder/last-ios-no.svg" width="42%" alt="iPhone: legg til på Hjem-skjerm"></a>
  <a href="https://github.com/qeamer/uSend/releases/latest/download/uSend-linux-x86_64.tar.gz"><img src="bilder/last-linux.svg" width="42%" alt="Linux: Ubuntu and Arch"></a>
</p>

<p align="center">
  <img src="bilder/pc.png" width="31%" alt="uSend på PC-en med en QR-kode (eksempel)">
  <img src="bilder/mobil-hent.png" width="31%" alt="Filer klare til å hentes på mobilen">
  <img src="bilder/mobil-mappe.png" width="31%" alt="Mappevalg og send-knappen på mobilen">
</p>

## Slik virker det

1. Start **uSend** på PC-en.
2. Skann QR-koden med mobilen, på samme Wi-Fi.
3. Trykk *Send bilder og filer*, eller dra filer inn i vinduet for å hente dem på mobilen.

Nettleseren varsler om sertifikatet første gang. Det er din egen PC sitt.

## Installer

- **Windows 10/11:** kjør `uSend-Setup.exe`. Den er ikke signert, så Windows kan advare.
- **Linux x86_64** (glibc 2.39+): pakk ut, og kjør `sh uSend/install.sh`.
- **iPhone:** åpne siden i Safari, *Del → Legg til på Hjem-skjerm*. Ikke testet ennå.
- **Android:** bruk nettleseren til appen ligger på Google Play.

## Trygt

Kryptert på ditt eget nett. Ingen konto, sky, reklame eller sporing. Alle med QR-koden kan sende filer til PC-en din, så ikke del den.

[Endringslogg](CHANGELOG.md) · [Privacy](PRIVACY.txt) · [Personvern](PERSONVERN.txt) · [Fontlisens](FONT-LICENSE.txt) (logoen bygger på Lora)

© 2026 Kent Nygjerdet
