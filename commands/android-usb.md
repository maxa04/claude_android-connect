---
description: Android-Gerät per USB-Kabel verbinden
---
Verbinde das Gerät per USB, nach dem Skill `android-device`.

1. Bitte den Nutzer, das Handy mit einem Datenkabel anzuschließen und zu entsperren.
2. `adb devices -l` ausführen.
3. Bei `unauthorized`, leerer Liste oder `no permissions` die Abhilfe aus dem Skill nennen und danach erneut prüfen.
4. Bei Erfolg Modell und Android-Version melden (`adb -s <serial> shell getprop ro.product.model` und `ro.build.version.release`).
