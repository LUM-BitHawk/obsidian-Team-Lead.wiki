
← [Home](Home) · Weiter: [Konfiguration](Konfiguration)

## Voraussetzungen

| | Windows | macOS | Linux |
|---|---|---|---|
| Betriebssystem | Windows 10 oder 11 (64 Bit) | macOS 10.13 oder neuer (Intel und Apple Silicon) | aktuelle Distribution |
| Python | 3.10+ – wird vom Setup per `winget` installiert, falls es fehlt | 3.9+ von [python.org](https://www.python.org/downloads/macos/) oder `brew install python` | 3.10+ aus dem Paketmanager |
| Rechte | keine Administratorrechte | kein Administratorpasswort | normaler Benutzer |
| Internet | einmalig für Python und Flask | einmalig für Flask | einmalig für Flask |
| Obsidian | empfohlen, nicht zwingend | empfohlen, nicht zwingend | empfohlen, nicht zwingend |

Einen Obsidian-Vault brauchst du schon – oder du lässt den Agent in einem leeren Ordner starten; die Struktur legt er selbst an.

---

## Windows: Setup-Assistent

1. **ZIP herunterladen und entpacken:** `Obsidian-Agent-Setup-2.0.0-Windows.zip` → Rechtsklick → *Alle extrahieren*.
2. **`Obsidian-Agent-Setup.exe` doppelklicken.**
   - Erscheint „Der Computer wurde durch Windows geschützt“: *Weitere Informationen* → *Trotzdem ausführen* (das Setup ist nicht signiert).
   - **Nicht** „Als Administrator ausführen“ – sonst installiert Windows alles im Profil des Administrators statt in deinem.
3. **Sprache wählen** – vorgewählt ist die Sprache von Windows.
4. **Zielverzeichnis und Optionen**
   - Standard: `%LOCALAPPDATA%\Programs\Obsidian-Agent`
   - ☑ Bei der Anmeldung automatisch im Hintergrund starten
   - ☑ Verknüpfung im Startmenü
   - ☐ Verknüpfung auf dem Desktop
5. **Obsidian-Vault wählen** oder „Später in den Einstellungen festlegen“.
6. **Installieren** – *Details anzeigen* zeigt das Protokoll.
7. **Fertigstellen** – optional „Obsidian-Agent öffnen“ und „Anleitung anzeigen“.

![Setup-Assistent](https://raw.githubusercontent.com/Lugi-Geek/obsidian-Team-Lead/main/obsidian-agent-readme/docs/screenshots/Setup-Assistent_Vorschau.png)

**Was das Setup einrichtet:**

| Was | Wo |
|---|---|
| Programmdateien | `%LOCALAPPDATA%\Programs\Obsidian-Agent\` |
| Python-Umgebung | `…\Obsidian-Agent\.venv\` |
| Geplante Aufgabe „Obsidian-Agent Weboberflaeche“ | startet die Oberfläche bei der Anmeldung (falls gewählt) |
| Geplante Aufgabe „Obsidian-Agent Tages-Sync“ | täglich um 04:00, verpasste Läufe werden nachgeholt |
| Verknüpfungen | Startmenü / Desktop (falls gewählt) |
| Eintrag zum Deinstallieren | *Einstellungen → Apps* |
| Protokoll | `…\Obsidian-Agent\setup.log` und `%TEMP%\Obsidian-Agent-Setup.log` |

### Windows ohne Setup (ZIP / manuell)

```bat
:: Obsidian-Agent-2.0.0.zip entpacken, z.B. nach C:\Tools\obsidian-agent
cd C:\Tools\obsidian-agent
installieren.bat          :: fragt Sprache und Vault interaktiv ab
installieren.bat en       :: Sprache vorgeben
```

Unbeaufsichtigt (z.B. für Softwareverteilung):

```powershell
powershell -ExecutionPolicy Bypass -File installieren.ps1 -Still -Sprache de `
  -Vault "D:\Obsidian\Projekte" -Autostart 1 -Startmenue 1 -Desktop 0
```

---

## macOS: Installationspaket

1. `Obsidian-Agent-Mac.zip` herunterladen und entpacken.
2. **`Obsidian-Agent.pkg` doppelklicken.** Beim ersten Mal: Rechtsklick → *Öffnen* → *Öffnen* (ab macOS 15: *Systemeinstellungen → Datenschutz & Sicherheit → Trotzdem öffnen*), weil das Paket nicht von Apple beglaubigt ist.
3. Das Paket installiert nach `~/Applications/Obsidian-Agent` – nur für dich, ohne Administratorpasswort.
4. Danach öffnet sich ein **Terminal-Fenster**: Sprache wählen, Vault wählen, Autostart ja/nein.
5. Starten: `~/Applications/Obsidian-Agent/Obsidian-Agent.command` doppelklicken oder `http://127.0.0.1:5055` öffnen.

| Was | Wo |
|---|---|
| Programm | `~/Applications/Obsidian-Agent/` |
| Tages-Sync (launchd) | `~/Library/LaunchAgents/ch.obsidian-agent.sync.plist` |
| Autostart (launchd, optional) | `~/Library/LaunchAgents/ch.obsidian-agent.gui.plist` |
| Protokolle | `~/Library/Logs/obsidian-agent/` |

> **Vault in Dokumente, Schreibtisch oder iCloud Drive?** macOS kann den Hintergrund-Sync blockieren. Die Einrichtung erkennt das und zeigt, welche Datei du unter *Systemeinstellungen → Datenschutz & Sicherheit → Festplattenvollzugriff* hinzufügen musst.

Die Einrichtung lässt sich jederzeit wiederholen: `~/Applications/Obsidian-Agent/mac/installieren_mac.command [de|en|fr|it|es|ro]`.

---

## Linux

```bash
unzip Obsidian-Agent-2.0.0.zip && cd obsidian-agent
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python agent.py init --sprache de      # Konfiguration in deiner Sprache
nano config.json                                  # "vault_path" setzen
./start.sh                                        # startet http://127.0.0.1:5055
```

Täglicher Sync per `crontab -e`:

```cron
0 4 * * * cd /home/anna/obsidian-agent && .venv/bin/python agent.py sync --geplant
```

Als systemd-User-Service (Autostart):

```ini
# ~/.config/systemd/user/obsidian-agent.service
[Unit]
Description=Obsidian-Agent

[Service]
WorkingDirectory=%h/obsidian-agent
Environment=OBSIDIAN_AGENT_NO_BROWSER=1
ExecStart=%h/obsidian-agent/.venv/bin/python app.py
Restart=on-failure

[Install]
WantedBy=default.target
```

```bash
systemctl --user enable --now obsidian-agent
```

---

## Erster Start

1. `http://127.0.0.1:5055` öffnen und als Lesezeichen speichern.
2. Unter **Einstellungen** prüfen: Sprache, Vault-Pfad, Ordnernamen.
3. **↻ Jetzt aktualisieren** liest den Vault ein und legt fehlende Ordner und Vorlagen an.
4. Unter **Team** die Teammitglieder erfassen (mit Kürzel), unter **Projekte** das erste Projekt anlegen.

Empfohlen in Obsidian: das Community-Plugin **Dataview** – die Projekt- und Personennotizen bringen fertige Abfragen mit. Siehe [Konfiguration](Konfiguration#empfohlene-obsidian-plugins).

---

## Update

Neues Setup bzw. Paket einfach über die bestehende Installation installieren. Programmdateien werden ersetzt; `config.json`, `planer.db` und `.venv` bleiben erhalten.

## Deinstallation

| | |
|---|---|
| Windows | *Einstellungen → Apps → Obsidian-Agent → Deinstallieren* oder `deinstallieren.bat` |
| macOS | `~/Applications/Obsidian-Agent/mac/deinstallieren_mac.command` |
| Linux | Service/Cron entfernen, Ordner löschen |

Die Deinstallation entfernt Autostart und Tages-Sync, sichert `config.json` und `planer.db` nach `Desktop/obsidian-agent-backup_<Datum>` und löscht auf Wunsch den Programmordner. **Der Vault wird nie verändert.**

## Umzug auf einen anderen Rechner

1. Auf dem alten Rechner deinstallieren (erstellt das Backup).
2. Auf dem neuen Rechner installieren.
3. `config.json` und `planer.db` aus dem Backup in den Programmordner kopieren. Ändert sich der Vault-Pfad (z.B. Windows → Mac), ihn unter *Einstellungen* anpassen.

`planer.db` ist optional – ohne sie fehlt nur die Tageshistorie, alles andere wird aus dem Vault neu aufgebaut.
