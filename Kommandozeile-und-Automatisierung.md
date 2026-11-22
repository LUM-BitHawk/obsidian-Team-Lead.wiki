← [Datenformat](Datenformat) · Weiter: [Architektur](Architektur)

Alles, was die Oberfläche kann, geht auch per Kommandozeile, Python-Skript oder HTTP. Die Beispiele gehen davon aus, dass du im Programmordner stehst und die Python-Umgebung `.venv` verwendest:

| System | Python-Aufruf |
|---|---|
| Windows | `.venv\Scripts\python.exe` |
| macOS / Linux | `.venv/bin/python` |

## Kommandozeile (`agent.py`)

```bash
python agent.py sync               # Vault einlesen, Tagesübersicht schreiben
python agent.py sync --geplant     # wie oben, zählt als geplanter Tageslauf
python agent.py heute              # heutige und überfällige Tasks ausgeben
python agent.py projekt "Name"     # Projekt mit Standardstruktur anlegen
python agent.py init --sprache en  # Konfiguration anlegen bzw. Sprache umstellen
```

Beispielausgabe:

```text
$ python agent.py sync
Sync OK – 42 Dateien, 6 Tasks heute, 12 offen, 18 ms

$ python agent.py heute

== HEUTE (2) ==
  [H] Lastenheft Schnittstellen finalisieren  (ERP-Einführung, 21.11.2026)
  [M] Statusbericht für Lenkungsausschuss  (ERP-Einführung, 21.11.2026)

== ÜBERFÄLLIG (1) ==
  [H] Testkonzept mit Fachbereich abstimmen  (ERP-Einführung, 20.11.2026)
```

Die Ausgaben folgen der eingestellten Sprache.

## Weboberfläche starten

```bash
python app.py                                    # startet und öffnet den Browser
OBSIDIAN_AGENT_NO_BROWSER=1 python app.py        # ohne Browser (Autostart, Server)
```

Unter Windows startet `hintergrund.pyw` die Oberfläche ohne Konsolenfenster und schreibt nach `%LOCALAPPDATA%\obsidian-agent\gui.log`.

## Python-API

`agent.py` ist eine normale Python-Bibliothek. Damit lassen sich eigene Skripte schreiben, z.B. Importe aus anderen Systemen.

```python
import agent

a = agent.Agent()                       # liest config.json

# Projekt anlegen
a.projekt_anlegen("ERP-Einführung", kunde="Muster AG",
                  lead="Anna Beispiel", deadline="31.03.2027")

# Task anlegen
pfad = a.task_anlegen("Testkonzept abstimmen",
                      start="2026-11-23", ende="2026-11-27",
                      projekt="ERP-Einführung", prioritaet="hoch",
                      verantwortlich="AB",
                      checkliste="Testfälle sammeln\nFreigabe einholen")
print(a.rel(pfad))   # Projekte/ERP-Einführung/Task_Testkonzept_abstimmen.md

# Vault einlesen und auswerten
a.sync()
gruppen = a.tasks()                     # heute, ueberfaellig, geplant, ohne_datum, erledigt
for t in gruppen["ueberfaellig"]:
    print(t["titel"], t["verantwortlich"], t["ende"])

for p in a.projekte():
    print(p["name"], p["offen"], p["deadline"])
```

Wichtige Methoden:

| Methode | Zweck |
|---|---|
| `sync(art="manuell")` | Vault einlesen, Index neu aufbauen, Tagesübersicht schreiben; liefert Statistik |
| `tasks(heute=None, projekt="")` | Tasks gruppiert nach `heute`, `ueberfaellig`, `geplant`, `ohne_datum`, `erledigt` |
| `task_anlegen(titel, start, ende, projekt, prioritaet, verantwortlich, beschreibung, checkliste, unterordner=…)` | neue Task-Datei |
| `task_status_setzen(pfad, status)` | Status ändern (`pfad` relativ zum Vault) |
| `task_verschieben(pfad, tage)` | Start/Ende verschieben |
| `projekt_anlegen(name, kunde, beschreibung, lead, deadline)` | Projektordner mit Struktur |
| `projekte()` | Projekte mit Kunde, Lead, Deadline, offenen Tasks |
| `protokoll_anlegen(typ, titel, projekt)` | `meeting`, `entscheidung`, `change` |
| `person_anlegen({"titel": …, "kuerzel": …, …})` | Teammitglied |
| `team()` | Personen inkl. offener Tasks |
| `jf_sitzung_anlegen({...})`, `jf_pendenz_anlegen({...})` | Jour Fixe |
| `jf_serien()`, `jf_pendenzen(serie)`, `jf_sitzungen(serie)` | Jour-Fixe-Auswertung |
| `suche(q)` | Volltextsuche im Index |

Fehler werden als `agent.AgentFehler` geworfen; `fehler.text("en")` liefert die Meldung in einer Sprache.

## Beispiele für Skripte

### Wochenbericht als Markdown

```python
import agent, datetime as dt

a = agent.Agent(); a.sync()
g = a.tasks()
woche = dt.date.today().isocalendar().week
zeilen = [f"# Wochenbericht KW {woche}", ""]
for p in a.projekte():
    zeilen.append(f"## {p['name']} – {p['offen']} offen, Deadline {p['deadline'] or '–'}")
    for t in g["ueberfaellig"]:
        if t["projekt"] == p["name"]:
            zeilen.append(f"- ⚠️ {t['titel']} ({t['verantwortlich']}, fällig {t['ende']})")
ziel = a.vault / "Berichte" / f"Wochenbericht_KW{woche}.md"
ziel.parent.mkdir(exist_ok=True)
ziel.write_text("\n".join(zeilen), encoding="utf-8")
```

### Tasks aus einer CSV importieren

```python
import csv, agent

a = agent.Agent()
with open("import.csv", encoding="utf-8") as f:       # Titel;Ende;Projekt;Verantwortlich
    for z in csv.DictReader(f, delimiter=";"):
        a.task_anlegen(z["Titel"], ende=z["Ende"], projekt=z["Projekt"],
                       verantwortlich=z["Verantwortlich"])
a.sync()
```

### Überfällige Tasks per Mail melden (Ausgangspunkt)

```python
import agent, smtplib
from email.message import EmailMessage

a = agent.Agent(); a.sync()
offen = a.tasks()["ueberfaellig"]
if offen:
    m = EmailMessage()
    m["Subject"] = f"{len(offen)} überfällige Tasks"
    m["From"] = m["To"] = "anna.beispiel@beispiel.ch"
    m.set_content("\n".join(f"- {t['titel']} ({t['verantwortlich']}, {t['ende']})" for t in offen))
    with smtplib.SMTP("smtp.beispiel.ch") as s:
        s.send_message(m)
```

## Geplante Läufe

| System | Eingerichtet durch | Befehl |
|---|---|---|
| Windows | Setup / `installieren.ps1` | Aufgabe „Obsidian-Agent Tages-Sync“: `pythonw.exe agent.py sync --geplant` |
| macOS | `installieren_mac.command` | launchd `ch.obsidian-agent.sync` |
| Linux | manuell | `cron` oder systemd-Timer (siehe [Installation](Installation#linux)) |

Zusätzlich prüft die laufende Weboberfläche jede Minute, ob der geplante Lauf des Tages fehlt, und holt ihn nach.

Eigene Aufgabe unter Windows, z.B. Wochenbericht jeden Freitag 16:00:

```powershell
$py = "$env:LOCALAPPDATA\Programs\Obsidian-Agent\.venv\Scripts\pythonw.exe"
$act = New-ScheduledTaskAction -Execute $py -Argument "C:\Skripte\wochenbericht.py" `
       -WorkingDirectory "$env:LOCALAPPDATA\Programs\Obsidian-Agent"
$trg = New-ScheduledTaskTrigger -Weekly -DaysOfWeek Friday -At 16:00
Register-ScheduledTask -TaskName "Obsidian-Agent Wochenbericht" -Action $act -Trigger $trg
```

## HTTP

Die Oberfläche nimmt Formulardaten per `POST` entgegen – praktisch für Shortcuts oder Launcher-Tools:

```bash
curl -s -o /dev/null -X POST http://127.0.0.1:5055/tasks/neu \
  -d titel="Rückruf Muster AG" -d ende=2026-11-24 -d projekt="ERP-Einführung" -d prioritaet=hoch
```

Alle Routen: [HTTP-Schnittstelle](HTTP-Schnittstelle).
