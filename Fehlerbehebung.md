
← [Entwicklung und Beitragen](Entwicklung-und-Beitragen) · [Home](Home)

## Protokolle – wo finde ich was?

| Was | Windows | macOS |
|---|---|---|
| Setup / Einrichtung | `%LOCALAPPDATA%\Programs\Obsidian-Agent\setup.log`, `%TEMP%\Obsidian-Agent-Setup.log` | Ausgabe im Terminal-Fenster |
| Weboberfläche | `%LOCALAPPDATA%\obsidian-agent\gui.log` | `~/Library/Logs/obsidian-agent/gui.log` |
| Tages-Sync | Aufgabenplanung → „Obsidian-Agent Tages-Sync“ → Verlauf | `~/Library/Logs/obsidian-agent/sync.log` |
| Sync-Läufe | *Einstellungen → Sync-Protokoll* | *Einstellungen → Sync-Protokoll* |

## Installation

**Windows meldet „Der Computer wurde durch Windows geschützt“.**
Das Setup ist nicht signiert. *Weitere Informationen → Trotzdem ausführen.*

**Das Setup startet, aber kein Fenster erscheint.**
Ältere Testversionen öffneten den Assistenten unsichtbar. Im Task-Manager unter *Details* `powershell.exe` und `Obsidian-Agent-Setup.exe` beenden und die aktuelle Version verwenden. Bricht das Setup ab, erscheint jetzt eine Meldung mit Verweis auf das Protokoll.

**„Ausführung von Skripts ist auf diesem System deaktiviert.“**
Eine Gruppenrichtlinie erzwingt eine strenge Ausführungsrichtlinie für PowerShell, die das Setup nicht übersteuern kann. Die IT muss die Ausführung erlauben (z.B. `RemoteSigned` für den Benutzer) oder die Skripte signieren.

**Es wurden keine Verknüpfungen angelegt.**
1. `setup.log` öffnen und nach „Verknüpfung“ suchen – dort steht der Pfad bzw. der Fehler.
2. Wurde das Setup mit „Als Administrator ausführen“ gestartet? Dann liegen Programm und Verknüpfungen im Profil des Administrators. Deinstallieren und per Doppelklick neu installieren.

**Python fehlt und `winget` ist nicht verfügbar.**
Python 3.12 von [python.org](https://www.python.org/downloads/windows/) installieren (Häkchen „Add python.exe to PATH“) und das Setup erneut starten.

**„Installation von Flask fehlgeschlagen“.**
Keine Internetverbindung oder ein Proxy blockiert `pypi.org`. Proxy für pip setzen (`pip config set global.proxy http://proxy:8080`) und die Einrichtung wiederholen.

**macOS: „kann nicht geöffnet werden, da der Entwickler nicht verifiziert werden kann“.**
Rechtsklick → *Öffnen* → *Öffnen*; ab macOS 15 *Systemeinstellungen → Datenschutz & Sicherheit → Trotzdem öffnen*.

## Betrieb

**Die Seite `127.0.0.1:5055` lädt nicht.**
- Windows: Startmenü → *Obsidian-Agent* (startet den Agent, falls er nicht läuft).
- macOS: `Obsidian-Agent.command` doppelklicken.
- Port belegt? In `config.json` einen anderen `port` setzen und den Agent neu starten.
- `gui.log` prüfen.

**„Vault-Ordner nicht gefunden“.**
Unter *Einstellungen* den Pfad korrigieren. Bei Netzlaufwerken: ist das Laufwerk verbunden?

**macOS: Tages-Sync läuft nicht, im `sync.log` steht „Operation not permitted“.**
macOS schützt *Dokumente*, *Schreibtisch* und *iCloud Drive*. Unter *Systemeinstellungen → Datenschutz & Sicherheit → Festplattenvollzugriff* die Python-Datei hinzufügen, die die Einrichtung anzeigt (`…/.venv/bin/python` → reale Datei).

## Daten

**Ein Task erscheint nicht.**
- Heisst die Datei `Task_….md` oder steht `typ: task` im Kopfbereich?
- Aufgaben als Checkbox mit `#task 📅` in einer anderen Notiz werden bewusst nicht erkannt.
- Liegt die Datei im Vorlagen-Ordner? Dort wird nichts als Task gezählt.
- **↻ Jetzt aktualisieren** klicken.

**Ein Task ist niemandem zugeordnet.**
`verantwortlich` muss exakt dem Namen (`titel`) oder dem `kuerzel` der Personennotiz entsprechen (Gross-/Kleinschreibung egal). Kein `[[Link]]`, kein `@`.

**Eine Person fehlt unter Team.**
In der Personennotiz muss `typ: person` stehen (nicht z.B. `typ: mitarbeiter`).

**Ein Projekt zeigt 0 offene Tasks, obwohl es welche gibt.**
`projekt` im Task muss genau dem Ordnernamen entsprechen und Klartext sein (kein `[[Link]]`).

**Ein Datum wird falsch eingeordnet.**
Im Kopfbereich `JJJJ-MM-TT` verwenden. „Heute“ heisst `start ≤ heute ≤ ende`; ein Task mit Start in der Zukunft steht unter „Demnächst“.

**Ich habe die Sprache gewechselt, die Ordner heissen aber noch deutsch.**
Gewollt: Bestehende Ordner werden nie umbenannt. Namen bei Bedarf unter *Einstellungen* anpassen und die Ordner im Vault selbst umbenennen.

**Die Datenbank ist beschädigt.**
Agent beenden, `planer.db` löschen und neu starten – sie wird aus dem Vault neu aufgebaut. Nur die Tageshistorie geht verloren.

## Immer noch ein Problem?

[Issue eröffnen](https://github.com/Lugi-Geek/obsidian-Team-Lead/issues) mit Version, Betriebssystem, Schritten und dem passenden Protokoll – siehe [Gute Fehlermeldung](Entwicklung-und-Beitragen#gute-fehlermeldung).
