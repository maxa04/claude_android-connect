---
description: adb prüfen und das Handy für Debugging einrichten
---
Führe den Nutzer auf Deutsch Schritt für Schritt durch die Einrichtung und warte nach jedem Schritt auf Rückmeldung.

1. Prüfe `adb version` (Fundorte siehe Skill `android-device`). Fehlt adb, nenne den Installationsweg für das erkannte Betriebssystem und installiere erst nach Zustimmung:
   - Windows: `winget install Google.PlatformTools`
   - macOS: `brew install --cask android-platform-tools`
   - Linux (Debian/Ubuntu): `sudo apt install adb`
2. Am Handy: Einstellungen > Über das Telefon > 7-mal auf „Build-Nummer“ tippen.
3. Einstellungen > System > Entwickleroptionen > „USB-Debugging“ einschalten. Die Menüs heißen je nach Hersteller etwas anders.
4. Frage, ob per Kabel (`/android-connect:android-usb`) oder WLAN (`/android-connect:android-wlan`) verbunden werden soll.
