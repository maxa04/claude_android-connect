# claude_android-connect

Plugin `android-connect`: verbindet Claude Code mit deinem Android-Gerät per USB oder WLAN über `adb`.

## Voraussetzungen
- Claude-Desktop-App (Code-Tab, **lokale** Sitzung) oder Claude Code im Terminal. Cloud- und WSL-Sitzungen gehen nicht.
- Android-Platform-Tools (`adb`), siehe `/android-connect:android-setup`.

## Installation
Repository klonen:

```bash
git clone https://github.com/maxa04/claude_android-connect
```

Im selben Ordner den Marketplace hinzufügen (benötigt die `claude`-Kommandozeile):

```bash
claude plugin marketplace add ./claude_android-connect
```

```bash
claude plugin install android-connect@claude-android-connect
```

Danach in der Desktop-App eine neue lokale Sitzung starten.

## Befehle
| Befehl | Funktion |
|---|---|
| `/android-connect:android-setup` | `adb` prüfen, Handy einrichten |
| `/android-connect:android-usb` | per Kabel verbinden |
| `/android-connect:android-wlan` | kabellos koppeln und verbinden |
| `/android-connect:android-status` | Status und Fehlerursachen |

Du kannst auch einfach schreiben: „Mach einen Screenshot von meinem Handy“.

## Sicherheit
- Screenshots und Logs, die Claude liest, werden an das Modell übertragen.
- Schalte USB- bzw. WLAN-Debugging aus, wenn du es nicht brauchst.
