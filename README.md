<p align="center"><img src="assets/pittit-logo.png" width="128" alt="PittIT"></p>

# PittIT YubiKey PIV Manager

Verwaltet **alle 24 PIV-Zertifikats-Slots** Ihres YubiKey 5 – auch die 20 Retired-Slots (82–95), die der YubiKey Manager nicht anbietet.
Mit eingebauter **Sicherheitsprüfung** und eigener **Mini-CA**, z. B. um externe Laufwerke mit BitLocker und dem YubiKey zu verschlüsseln.

Kostenlos · Windows 10/11 (64 Bit) · © 2026 Stephan Pitt (PittIT)

**[➜ Neueste Version herunterladen](../../releases/latest)**

---

## Funktionen

- **Alle 24 Slots auf einen Blick:** Zertifikat, Aussteller, Ablaufdatum, Schlüsseltyp und Schlüsselstatus
- **Importieren, exportieren, löschen:** PFX/P12, PEM, CER/DER – löschen inklusive privatem Schlüssel
- **Zertifikate erstellen:** selbstsigniert oder über Ihre eigene Mini-CA, für BitLocker, EFS, S/MIME (E-Mail), VPN/WLAN/Web/SSH, PDF-/Office-Signatur, Code-Signatur und TLS-Server
- **Exportierbare Schlüssel:** Jeder Schlüssel wird als passwortgeschützte Sicherung (PFX, AES-256) gespeichert – damit lässt er sich jederzeit auf einen Ersatz-Stick übertragen
- **BitLocker mit dem YubiKey:** Anleitung und Einrichtungshilfe im Programm; entsperren an jedem Windows-PC mit Stick und PIN
- **Sicherheitsprüfung:** Werkseinstellungen von PIN/PUK/Management-Key, bekannte Firmware-Schwachstellen, ablaufende oder schwache Zertifikate – als HTML-Bericht
- **Verwaltung:** PIN/PUK ändern, PIN entsperren, Management-Key (AES), PIV-Reset
- **Aktualisiert sich selbst:** sucht einmal pro Woche hier nach einer neuen Version
- **Hilfe direkt im Programm**

## Installation

1. Unter **[Releases](../../releases/latest)** die Datei `PittIT.YubiKeyPivManager-<Version>-x64.msi` herunterladen.
2. Doppelklick auf die Datei, die Installation braucht Administratorrechte.
3. Fertig – das Programm liegt im Startmenü unter **PittIT → YubiKey PIV Manager**.

> **Hinweis zu Windows SmartScreen:** Das Installationsprogramm ist nicht digital signiert. Windows zeigt deshalb ggf.
> „Der Computer wurde durch Windows geschützt“ an. Mit **Weitere Informationen → Trotzdem ausführen** geht es weiter.
> Prüfen können Sie die Datei vorher mit der Prüfsumme aus dem Release (Datei `.sha256`):
> `Get-FileHash .\PittIT.YubiKeyPivManager-<Version>-x64.msi -Algorithm SHA256`

Für die Retired-Slots (82–95) unter Windows wird zusätzlich der [Yubico Smart Card Minidriver](https://www.yubico.com/support/download/smart-card-drivers-tools/) benötigt.

## Updates des Programms

Das Programm sucht einmal pro Woche in den [Releases](../../releases) dieses Repositorys nach einer neuen Version und bietet sie zur
Installation an (manuell: **Verwaltung → Nach Programm-Update suchen**). Vor jeder Installation wird die **SHA-256-Prüfsumme** aus dem
Release geprüft. Stimmt sie nicht, wird nichts installiert.

## Datenschutz

- Das Programm verbindet sich nur mit der **GitHub-API** (Suche nach neuen Versionen) und – bei der Sicherheitsprüfung – mit den
  Sperrlisten-Adressen, die in Ihren Zertifikaten stehen.
- Es sendet **keine Daten** an PittIT oder Dritte. Keine Telemetrie.
- Änderungen am Stick werden lokal protokolliert (ohne PIN, PUK, Passwörter oder Schlüssel): `%LOCALAPPDATA%\PittIT\YubiKey PIV Manager\audit.log`

## Unterstützung

Fragen und Fehlermeldungen bitte als [Issue](../../issues) oder per Mail an **StephanPitt@pittit.de**.

## Lizenz und Hinweise

Kostenlos nutzbar unter der [MIT-Lizenz](LICENSE). Drittanbieter-Komponenten und Markenhinweise: [NOTICE.md](NOTICE.md),
vollständige Lizenztexte: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

Hinweis zum Quellcode: Die von GitHub automatisch angebotenen Archive „Source code (zip/tar.gz)“ enthalten nur den Inhalt dieses
Veröffentlichungs-Repositorys (Dokumentation und Lizenzen), nicht den Programmquellcode.
YubiKey und Yubico sind Marken der Yubico AB. Dieses Projekt steht in keiner Verbindung zu Yubico.
Die Nutzung erfolgt auf eigene Verantwortung. Bewahren Sie Sicherungsdateien, Passwörter und BitLocker-Wiederherstellungsschlüssel sorgfältig auf.
