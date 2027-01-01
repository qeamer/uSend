<p align="center">
  <a href="README.md"><img src="bilder/en.svg" width="56" alt="English"></a>
  <a href="README.no.md"><img src="bilder/no.svg" width="56" alt="Norsk"></a>
  <a href="README.de.md"><img src="bilder/de.svg" width="56" alt="Deutsch"></a>
  <a href="README.es.md"><img src="bilder/es.svg" width="56" alt="Español"></a>
  <a href="README.fr.md"><img src="bilder/fr-valgt.svg" width="56" alt="Français"></a>
</p>

<p align="center"><img src="bilder/guide-fr.webp" width="820" alt="uSend – vos fichiers du mobile au PC"></p>

<p align="center"><img src="bilder/guide-phones-fr.webp" width="820" alt="uSend – mobile à mobile, sans PC"></p>

<p align="center">
  <a href="https://github.com/qeamer/uSend/releases/latest/download/uSend-Setup.exe"><img src="bilder/last-windows.svg" width="170" alt="Windows: uSend-Setup.exe"></a>
  <a href="https://github.com/qeamer/uSend/releases/latest/download/uSend.apk"><img src="bilder/last-android-fr.svg" width="170" alt="Android: uSend.apk"></a>
  <br>
  <a href="#comment-ça-marche"><img src="bilder/last-ios-fr.svg" width="170" alt="iPhone: Add to Home Screen"></a>
  <a href="https://github.com/qeamer/uSend/releases/latest/download/uSend-linux-x86_64.tar.gz"><img src="bilder/last-linux.svg" width="170" alt="Linux: Ubuntu and Arch"></a>
</p>

<p align="center"><sub>≈ 0,1 s · 1,5 MB · 33 kB · TLS</sub></p>

## Comment ça marche

1. Lancez **uSend** sur le PC.
2. Scannez le code QR avec le mobile, sur le même Wi-Fi.
3. Touchez *Envoyer*, ou glissez des fichiers dans la fenêtre pour les récupérer sur le mobile.

Le navigateur signale le certificat la première fois. C’est celui de votre PC.

## Installer

- **Windows 10/11:** lancez `uSend-Setup.exe`. Il n’est pas signé, Windows peut donc avertir.
- **Linux x86_64** (glibc 2.39+) : décompressez, puis `sh uSend/install.sh`.
- **iPhone:** ouvrez la page dans Safari, *Partager → Sur l’écran d’accueil*. Pas encore testé.
- **Android :** téléchargez `uSend.apk` sur le téléphone et autorisez l’installation. Pas encore sur Google Play. Ouvrez-la et touchez *Scanner le code QR*. Mobile à mobile : touchez *Mon code QR* sur l’un et scannez-le avec l’autre.

## Sûr

Chiffré sur votre propre réseau. Ni compte, ni cloud, ni publicité, ni pistage. Toute personne ayant le code QR peut envoyer des fichiers à votre PC : ne le partagez pas.

[Journal des versions](CHANGELOG.md) · [Confidentialité](PRIVACY.fr.txt) · [Licence de police](FONT-LICENSE.txt) · [ZXing](ZXING-LICENSE.txt) (le logo s’inspire de Lora)

© 2026 Kent Nygjerdet
