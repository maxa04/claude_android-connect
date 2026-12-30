---
description: Android-Gerät kabellos koppeln und verbinden
argument-hint: "[IP:Port]"
---
Verbinde das Gerät per WLAN, nach dem Skill `android-device`. Übergebene Adresse: $ARGUMENTS

Rechner und Handy müssen im selben, vertrauenswürdigen WLAN sein.

## Ab Android 11
1. Am Handy: Entwickleroptionen > „Debugging über WLAN“ einschalten.
2. Falls schon gekoppelt: `adb mdns services` ausführen oder die Adresse unter „Debugging über WLAN“ erfragen, dann `adb connect IP:PORT`.
3. Sonst „Gerät mit Kopplungscode koppeln“ antippen lassen und die dort gezeigte IP:Port und den 6-stelligen Code erfragen. Dann `adb pair IP:KOPPELPORT CODE`.
4. Danach `adb connect IP:PORT` mit der Adresse vom Hauptbildschirm „Debugging über WLAN“. Dieser Port ist ein anderer als der Koppelport.
5. Mit `adb devices -l` prüfen.

## Bis Android 10
Sag dem Nutzer vorher: Dabei bleibt ein Debug-Port im WLAN offen, bis er wieder geschlossen wird.
1. Per USB verbinden, dann `adb tcpip 5555`.
2. IP erfragen oder mit `adb shell ip -f inet addr show wlan0` lesen, dann Kabel ziehen und `adb connect IP:5555`.
3. Zum Schließen: `adb usb`.

## Trennen
`adb disconnect`, am Handy „Debugging über WLAN“ ausschalten.
