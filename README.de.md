# WeChat Daily Report Checker

[English](README.md) · [简体中文](README.zh-CN.md) · Deutsch

Ein Fail-closed-Werkzeug zur Desktop-Automatisierung unter Windows, das bildbasierte Tagesberichte in einer ausgewählten WeChat-Gruppe prüft, fehlende oder verspätete Abgaben erkennt und eine strukturierte Zusammenfassung erstellt. Es nutzt nur das bereits angemeldete WeChat-Desktopfenster; WeChat-Datenbanken werden weder gelesen noch entschlüsselt.

Ein Programm zur Prüfung von Tagesberichten in WeChat-Gruppen unter Windows: Es liest jeden Tag die als Bilder eingereichten Tagesberichte einer festgelegten Gruppe im eingestellten Zeitraum, zählt eingereichte, fehlende, verspätete und doppelte Abgaben und erstellt eine Zusammenfassung auf Chinesisch.

Das ist ein unabhängiges, inoffizielles Projekt und steht in keiner Verbindung zu Tencent oder WeChat.

## Standardeinstellungen für Sicherheit und Datenschutz

- Das echte Senden an die Gruppe ist **standardmäßig aus**.
- Zum Senden müssen alle drei Sperren geöffnet sein: `send_report_to_group: true`, `runtime.dry_run: false` und das ausdrückliche CLI-Flag `--send`.
- Das Installationsskript für die geplante Aufgabe legt nur eine Vorschau-Aufgabe an, solange `-EnableSend` nicht angegeben wird.
- Echte Mitarbeiterkonfiguration, Gruppennamen, Screenshots, OCR-Belege, Berichte und Logs sind von Git ausgeschlossen.
- Die Anwendung arbeitet über die sichtbare Windows-Oberfläche und umgeht weder Anmeldung noch Verschlüsselung noch Zugriffskontrollen.

## Was es macht

- Öffnet eine konfigurierte WeChat-Gruppe im angemeldeten Windows-Client
- Erfasst eine begrenzte Anzahl sichtbarer Nachrichtenseiten
- Nutzt lokales Tesseract-OCR, um Zeitstempel, Absender und Bildmarkierungen auszulesen
- Gleicht konfigurierte Mitarbeiternamen und Aliase ab
- Markiert fehlende, verspätete und doppelte Abgaben
- Extrahiert anhand konfigurierter Schlüsselwörter eine begrenzte arbeitsbezogene Textzusammenfassung
- Schreibt Rohbeobachtungen, Analyse, Belege und einen Markdown-Bericht lokal
- Fügt nach ausdrücklicher Freischaltung optional den fertigen Bericht wieder in die Gruppe ein

## Voraussetzungen

- Windows 10 oder 11
- Python 3.11+
- WeChat-Desktop, bereits angemeldet
- Tesseract OCR mit chinesischen (`chi_sim`) und englischen Sprachdaten
- Eine entsperrte interaktive Desktop-Sitzung, solange die Erfassung läuft

## Installation

```powershell
git clone https://github.com/<your-account>/wechat-daily-report.git
cd wechat-daily-report
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
copy employees.example.yaml employees.yaml
copy settings.example.yaml settings.yaml
```

Wenn Tesseract nicht im `PATH` liegt, den lokalen Pfad in `settings.yaml` setzen:

```yaml
runtime:
  tesseract_cmd: "C:\\Program Files\\Tesseract-OCR\\tesseract.exe"
```

## Konfiguration

`employees.yaml` enthält echte Namen und Aliase und muss lokal bleiben:

```yaml
employees:
  - name: 张三
    aliases: ["张三", "Zhang San"]
    active: true
```

`settings.yaml` legt die Gruppe, das Erfassungszeitfenster, die Ausgabepfade und die Sende-Sperren fest. Am besten vom mitgelieferten Beispiel ausgehen, das absichtlich auf Dry-Run steht.

## Vorschau-Lauf

Für den sicheren Vorschau-Modus ist kein Flag nötig:

```powershell
python -m wechat_daily_report --settings settings.yaml --employees employees.yaml
```

Der Bericht wird ausgegeben und lokal gespeichert, aber nicht an WeChat gesendet. `--dry-run` steht außerdem als ausdrückliche Übersteuerung zur Verfügung.

## Senden an die Gruppe aktivieren

Zuerst mehrere Vorschau-Läufe prüfen. Dann beide lokalen Konfigurationssperren setzen:

```yaml
wechat:
  send_report_to_group: true

runtime:
  dry_run: false
```

Echtes Senden erfordert weiterhin die Sperre auf der Kommandozeile:

```powershell
python -m wechat_daily_report --settings settings.yaml --employees employees.yaml --send
```

## Geplante Aufgabe unter Windows

Installation nur mit Vorschau:

```powershell
.\install_windows_task.ps1 -ProjectDir (Get-Location).Path
```

Erst nach geprüfter Vorschau ausdrücklich eine Aufgabe mit Senden installieren:

```powershell
.\install_windows_task.ps1 -ProjectDir (Get-Location).Path -EnableSend
```

Die Aufgabe läuft unter dem aktuellen Windows-Benutzer, braucht einen interaktiven Desktop und läuft mit minimalen Rechten.

## Lokale Ausgabe

Jeder Lauf schreibt nach `reports/YYYY-MM-DD/`:

- `messages.json`: aus OCR gewonnene Beobachtungen
- `analysis.json`: Abgabestatus pro Mitarbeiter
- `report.md`: gerenderter Gruppenbericht
- `error.md`: Fehlerbericht, wenn die Erfassung nicht abgeschlossen werden kann

Screenshots, die als Belege dienen, werden unter `evidence/` abgelegt. Diese Verzeichnisse können personenbezogene Daten enthalten und werden von Git ignoriert.

## Tests

```powershell
python -m pytest -q
```

Die Unit-Tests decken die Berichtsanalyse, das Rendern, sichere Standardkonfigurationen und die Sendeentscheidung über mehrere Sperren ab. GitHub Actions führt sie unter Windows mit Python 3.11 und 3.12 aus.

## Bekannte Grenzen

- Änderungen an der WeChat-Oberfläche können die Fenstersuche oder die Layout-Annahmen der OCR kaputt machen.
- OCR kann Absendernamen, Zeitstempel oder Bildmarkierungen falsch lesen; während der Einführung müssen die Berichte von Menschen geprüft werden.
- Der Rechner muss wach, entsperrt und bei WeChat angemeldet bleiben.
- Die erste Version erkennt Bildabgaben; sie beurteilt weder die Bildqualität noch, ob der Inhalt eines Berichts wahr ist.
- Die Nutzung unterliegt den Richtlinien der Organisation, Einwilligungspflichten, den WeChat-Bedingungen und dem geltenden Datenschutzrecht.

## Lizenz

Copyright (c) 2026. All rights reserved. Der Quellcode ist zur Ansicht als Portfolio und zur persönlichen Referenz veröffentlicht; eine Lizenz zur Wiederverwendung wird nicht erteilt.
