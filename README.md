<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/logo.svg">
  <source media="(prefers-color-scheme: light)" srcset=".github/logo.svg">
  <img alt="android-connect" src=".github/logo.svg" width="440">
</picture>

<p><strong>Lass Claude direkt auf deinem Android-Gerät arbeiten, statt adb-Befehle selbst zusammenzusuchen.</strong></p>

[![License: MIT][license-shield]][license-url]
[![Version][version-shield]][version-url]
[![Claude Code Plugin][plugin-shield]][plugin-url]
[![Android][android-shield]][android-url]

<a href="#schnellstart">Schnellstart</a> &middot;
<a href="#nutzung">Nutzung</a> &middot;
<a href="#sicherheit">Sicherheit</a>

</div>

---

## Wozu

USB- und WLAN-Debugging haben viele Stolperstellen: fehlendes `adb`, nicht bestätigte Dialoge am Handy, zwei verschiedene Ports beim Koppeln. `android-connect` ist ein Plugin für Claude Code, das dich durch die Verbindung führt und Claude zeigt, wie es das Gerät danach bedient.

## Funktionen

- **Geführte Einrichtung:** prüft `adb` und begleitet dich Schritt für Schritt am Handy.
- **Kabel oder WLAN:** verbindet per USB oder koppelt kabellos.
- **Fehler verstehen:** nennt bei `unauthorized`, `offline` oder leerer Geräteliste den nächsten Schritt.
- **Normale Sprache:** Screenshots, Logs, APK-Installation, Tippen und Dateiübertragung ohne eigene Befehle.
- **Rückfrage vor Eingriffen:** Claude ist angewiesen, vor Löschen, Deinstallieren oder Zurücksetzen zu fragen.

## Wann es passt

Nutze das Plugin, wenn du eine App auf einem echten Gerät testest, Logs untersuchst oder Claude zeigen willst, was auf deinem Bildschirm passiert.

Es funktioniert nicht in Cloud- und WSL-Sitzungen. Es ist nicht dafür gedacht, fremde Geräte zu erreichen oder Sperrbildschirme zu umgehen.

## Schnellstart

Du brauchst:

- die Claude-Desktop-App (Code-Tab, **lokale** Sitzung) oder Claude Code im Terminal
- die Kommandozeile `claude` für die Installation
- die Android-Platform-Tools (`adb`); falls sie fehlen, hilft `/android-connect:android-setup`

Repository klonen:

```bash
git clone https://github.com/maxa04/claude_android-connect
```

Im selben Ordner den Marketplace hinzufügen:

```bash
claude plugin marketplace add ./claude_android-connect
```

Plugin installieren:

```bash
claude plugin install android-connect@claude-android-connect
```

Starte danach eine neue lokale Sitzung und gib ein:

```text
/android-connect:android-setup
```

## Nutzung

| Befehl | Funktion |
|---|---|
| `/android-connect:android-setup` | `adb` prüfen, Handy einrichten |
| `/android-connect:android-usb` | per Kabel verbinden |
| `/android-connect:android-wlan` | kabellos koppeln und verbinden |
| `/android-connect:android-status` | Status und Fehlerursachen anzeigen |

Ist das Gerät verbunden, schreib einfach, was du willst:

```text
Mach einen Screenshot von meinem Handy.
Zeig mir die letzten Fehler aus dem Log.
Installiere die APK aus diesem Projekt auf meinem Gerät.
```

Für WLAN müssen Rechner und Handy im selben, vertrauenswürdigen Netz sein. Ab Android 11 koppelst du mit einem Code. Bei älteren Versionen ist einmal ein USB-Kabel nötig.

## Sicherheit

- Screenshots und Logs, die Claude liest, werden an das Modell übertragen.
- Schalte USB- und WLAN-Debugging aus, wenn du es nicht brauchst.
- Die Rückfragen vor Eingriffen sind eine Anweisung an Claude, keine technische Sperre. Prüfe die Berechtigungsabfragen, bevor du sie bestätigst.

## Stand

Version 0.1.0. Das Plugin wurde validiert und testweise installiert, aber noch nicht mit einem echten Gerät erprobt.

## Lizenz

Open Source unter der [MIT-Lizenz](LICENSE).

---

<div align="center"><sub>Crafted with Readme Craft</sub></div>

[license-shield]: https://img.shields.io/badge/license-MIT-green
[license-url]: LICENSE
[version-shield]: https://img.shields.io/badge/version-0.1.0-blue
[version-url]: .claude-plugin/plugin.json
[plugin-shield]: https://img.shields.io/badge/Claude_Code-Plugin-d97757
[plugin-url]: https://code.claude.com/docs/en/plugins/install
[android-shield]: https://img.shields.io/badge/Android-adb-3ddc84
[android-url]: https://developer.android.com/tools/adb
