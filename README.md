# Mobile Device Battery & Energy Report

![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5.1-5391FE)
![Version](https://img.shields.io/badge/Version-1.7-0D9488)
![License](https://img.shields.io/badge/Lizenz-Freeware%20privat%20%2F%20Verein%20%2F%20Schule-8A6D00)

[Deutsch](#deutsch) · [English](#english)

![Battery & Energy Report](main.png)

Tool-Seite und Download: https://alpha10.de/tools/battery-and-energy-report.php

## Deutsch

Zeigt den Zustand des Laptop-Akkus, misst Laufzeit und Standby-Verlust und erstellt die Windows-Diagnoseberichte per Klick. Das Bild zeigt Beispielwerte.

### Funktionen

- Ladestand, Leistung, Restlaufzeit, Verschleiß, Ladezyklen, Alter, Spannung und Temperatur
- mehrere Akkus werden zusammengerechnet und einzeln angezeigt
- Entladetest: misst die echte Laufzeit und rechnet sie auf 100 % hoch
- Standby-Verlust der letzten 7 Tage
- Akkubericht, Energieanalyse, Sleep Study über 3 und 28 Tage
- Standby-Blocker und Weckquellen; Weck-Geräte einzeln sperren und wieder erlauben
- Ruhezustand ein und aus, Energiesparplan wechseln
- Ladestand als Zahl in der Taskleiste, auf Wunsch Start mit Windows
- Verlauf als CSV, Zusammenfassung als HTML für Garantie oder Support
- Oberfläche auf Deutsch und Englisch

### Start

`BatteryReport.exe` starten, eine Installation ist nicht nötig. Für einzelne Berichte und Änderungen fragt Windows nach Administratorrechten. Die Datei ist nicht signiert, SmartScreen kann beim ersten Start warnen.

Voraussetzung: Windows 10 oder 11. Welche Akkuwerte erscheinen, hängt vom Treiber des Geräteherstellers ab.

### Datenschutz

Das Programm stellt keine Internetverbindung her. Berichte und Verlauf liegen unter `Dokumente\Battery and Energy Report`, Einstellungen und der letzte Entladetest unter `%APPDATA%\Alpha10\BatteryReport`. Berichte enthalten Gerätedaten und Seriennummern.

### Haftung

Nutzung auf eigene Verantwortung. Der Entladetest entlädt den Akku bis auf 15 %!

### Lizenz

Freeware: kostenlos für Privatpersonen, gemeinnützige Vereine und Schulen. Kommerzielle Nutzung nur mit schriftlicher Genehmigung.

## English

Shows the condition of the laptop battery, measures runtime and standby drain and creates the Windows diagnostic reports with one click. The picture shows sample values.

![Battery & Energy Report in English](main_en.png)

Tool-Website and Download: https://alpha10.de/tools/battery-and-energy-report.php

### Features

- charge level, power, remaining time, wear, charge cycles, age, voltage and temperature
- several batteries are combined and also listed one by one
- discharge test: measures the real runtime and projects it to 100%
- standby drain of the last 7 days
- battery report, energy analysis, sleep study over 3 and 28 days
- sleep blockers and wake sources; block single wake devices and allow them again
- hibernate on and off, switch the power plan
- charge level as a number in the taskbar, optional start with Windows
- history as CSV, summary as HTML for warranty or support
- interface in German and English

### Getting started

Run `BatteryReport.exe`, no installation needed. Windows asks for administrator rights for some reports and changes. The file is not signed, so SmartScreen may warn on first start.

Requires Windows 10 or 11. Which battery values appear depends on the device manufacturer's driver.

### Privacy

The program makes no internet connection. Reports and history are stored under `Documents\Battery and Energy Report`, settings and the last discharge test under `%APPDATA%\Alpha10\BatteryReport`. Reports contain device data and serial numbers.

### Liability

Use at your own risk. The discharge test drains the battery down to 15%!

### License

Freeware: free for private individuals, non-profit associations and schools. Commercial use only with written permission!

---

© 2026 Alpha10.de · [♥ Entwickler unterstützen / Support the developer](https://ko-fi.com/alpha10)
