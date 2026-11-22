
← [Kommandozeile und Automatisierung](Kommandozeile-und-Automatisierung) · Weiter: [HTTP-Schnittstelle](HTTP-Schnittstelle)

## Überblick

```mermaid
flowchart LR
    subgraph Rechner["Dein Rechner"]
        B["Browser<br/>http://127.0.0.1:5055"]
        O["Obsidian"]
        subgraph Agent["Obsidian-Agent (Python)"]
            APP["app.py<br/>Flask-Weboberfläche"]
            CORE["agent.py<br/>Kernlogik"]
            I18N["i18n.py<br/>+ lang/*.json"]
            SCH["Scheduler<br/>(Thread, 1×/min)"]
        end
        V[("Obsidian-Vault<br/>Markdown-Dateien")]
        DB[("planer.db<br/>SQLite-Index")]
        OS["Aufgabenplanung / launchd / cron<br/>agent.py sync --geplant"]
    end
    B -- "HTTP GET/POST" --> APP
    APP --> CORE
    APP --> I18N
    CORE --> I18N
    SCH --> CORE
    OS --> CORE
    CORE -- "liest & schreibt .md" --> V
    CORE -- "Index, Tagesverlauf" --> DB
    O -- "liest & schreibt .md" --> V
    APP -. "obsidian://open-Links" .-> O
```

Es gibt **eine Quelle der Wahrheit: die Markdown-Dateien im Vault.** Die Datenbank ist ein Index, der bei jedem Sync aus dem Vault neu aufgebaut wird. Obsidian und der Agent arbeiten auf denselben Dateien, ohne voneinander zu wissen.

## Komponenten

| Datei / Ordner | Aufgabe |
|---|---|
| `agent.py` | Kernlogik: Konfiguration, Frontmatter lesen/schreiben, Tasks, Projekte, Protokolle, Team, Jour Fixe, Suche, Sync, Tagesübersicht, Scheduler, CLI. Keine Abhängigkeit zu Flask. |
| `app.py` | Flask-Anwendung: Routen, Formulare, Fehlermeldungen; rendert Jinja-Templates. Hält eine `Agent`-Instanz. |
| `i18n.py` | Lädt `lang/<code>.json`, liefert Texte mit Platzhaltern, Fallback auf Deutsch. |
| `lang/*.json` | Alle Texte: Oberfläche, Meldungen, Vorlagen, Ordnernamen, Installer (≈ 400 Schlüssel je Sprache). |
| `templates/` | Jinja-Templates (`base.html` mit Navigation, `_macros.html` mit Task-Tabelle und Formularen, eine Seite je Bereich). |
| `static/` | `style.css` (Design-Tokens, Hell/Dunkel), `datum.js` (Datumsfelder TT/MM/JJJJ), Symbol. |
| `hintergrund.pyw` | Windows: startet `app.py` ohne Konsole, Protokoll nach `%LOCALAPPDATA%`. |
| `installieren.ps1`, `start.bat`, `deinstallieren.ps1` | Windows-Einrichtung, Start, Deinstallation. |
| `mac/*.command`, `Obsidian-Agent.command` | macOS-Einrichtung, Start, Deinstallation; Texte in `mac/texte/*.sh`. |
| `config.json`, `planer.db` | Laufzeitdaten (nicht im Paket, werden angelegt). |

Abhängigkeiten zur Laufzeit: **nur Flask** (plus Python-Standardbibliothek: `sqlite3`, `json`, `re`, `threading` …).

## Datenfluss: Sync

```mermaid
sequenceDiagram
    participant T as Auslöser<br/>(Knopf, Scheduler, CLI)
    participant A as agent.py
    participant V as Vault
    participant D as planer.db
    T->>A: sync()
    A->>V: ensure_basics(): fehlende Ordner + Vorlagen anlegen
    A->>D: tasks.aktiv = 0, notizen leeren
    loop jede *.md (ohne .obsidian, .trash, .git)
        A->>V: Datei lesen
        A->>A: Frontmatter parsen, Typ bestimmen
        alt Task_*.md oder typ: task
            A->>D: UPSERT tasks (Status, Daten, Checklisten-Fortschritt)
        end
        A->>D: INSERT notizen (Titel, Typ, Projekt, Inhalt, Metadaten)
    end
    A->>D: inaktive Tasks löschen
    A->>D: tagesuebersicht für heute neu schreiben
    A->>V: Planer/Heute.md + Archiv schreiben
    A->>D: sync_log eintragen
    A-->>T: Statistik (Dateien, heute, offen, ms)
```

Ein Sync dauert bei einigen hundert Notizen typischerweise nur Millisekunden bis wenige Sekunden. Eine defekte Datei stoppt den Sync nicht; sie wird übersprungen und protokolliert.

## Datenfluss: Task anlegen

```mermaid
sequenceDiagram
    participant U as Browser
    participant F as app.py
    participant A as agent.py
    participant V as Vault
    participant D as planer.db
    U->>F: POST /tasks/neu (titel, start, ende, projekt …)
    F->>A: task_anlegen(...)
    A->>A: Validieren (Titel, Datum, Projekt, Unterordner im Projekt)
    A->>V: Vorlage lesen (_Vorlagen/Vorlage_Task.md)
    A->>A: Platzhalter ersetzen, Pflichtfelder setzen
    A->>V: Task_<Titel>.md schreiben (eindeutiger Name)
    A->>D: Datei sofort indexieren
    F-->>U: Redirect + Meldung „Task angelegt: …“
```

Schreibende Aktionen aktualisieren nur die betroffene Datei im Index; der vollständige Sync ist dafür nicht nötig.

## Datenbank (`planer.db`)

```mermaid
erDiagram
    tasks {
        TEXT pfad PK
        TEXT titel
        TEXT projekt
        TEXT start
        TEXT ende
        TEXT status
        TEXT prioritaet
        TEXT verantwortlich
        INTEGER checks_total
        INTEGER checks_done
        TEXT erledigt_am
        TEXT geaendert
        INTEGER aktiv
        TEXT jourfixe
    }
    notizen {
        TEXT pfad PK
        TEXT titel
        TEXT typ
        TEXT projekt
        TEXT tags
        TEXT kategorie
        TEXT geaendert
        TEXT inhalt
        TEXT meta
    }
    tagesuebersicht {
        TEXT datum PK
        TEXT pfad PK
        TEXT titel
        TEXT projekt
        TEXT kategorie
        TEXT status
        TEXT ende
        TEXT prioritaet
    }
    sync_log {
        INTEGER id PK
        TEXT zeitpunkt
        TEXT art
        INTEGER dateien
        INTEGER tasks_offen
        INTEGER tasks_heute
        INTEGER tasks_erledigt
        INTEGER dauer_ms
    }
    tasks ||--|| notizen : "gleicher pfad"
    tasks ||--o{ tagesuebersicht : "Snapshot pro Tag"
```

| Tabelle | Inhalt | Lebensdauer |
|---|---|---|
| `tasks` | alle Tasks mit Status und Fortschritt | bei jedem Sync neu |
| `notizen` | alle Notizen für Suche und Listen; `meta` = Frontmatter als JSON | bei jedem Sync neu |
| `tagesuebersicht` | Snapshot je Tag: welcher Task war heute/überfällig/geplant/erledigt | **bleibt erhalten** – die Historie |
| `sync_log` | Protokoll aller Syncs | bleibt erhalten |

`pfad` ist immer relativ zum Vault (mit `/`). Nur `tagesuebersicht` und `sync_log` enthalten Informationen, die nicht aus dem Vault wiederherstellbar sind.

## Typerkennung beim Einlesen

| Bedingung | Typ |
|---|---|
| Datei liegt im Vorlagen-Ordner | `vorlage` (wird nie als Task gezählt) |
| Name beginnt mit `Task_` oder `typ: task` | `task` |
| `typ` im Frontmatter gesetzt | dieser Typ |
| liegt im Team-Ordner, ohne `typ` | `person` |
| liegt im Jour-Fixe-Ordner, ohne `typ` | `jourfixe` |
| sonst | `notiz` |

`projekt` kommt aus dem Frontmatter oder wird aus dem Pfad (`<projekt_ordner>/<Projekt>/…`) abgeleitet.

## Zeitplanung

```mermaid
flowchart TD
    A["04:00 (sync_zeit)"] --> B{"Wer läuft?"}
    B -->|"Aufgabenplanung / launchd / cron"| C["agent.py sync --geplant"]
    B -->|"Weboberfläche läuft"| D["Scheduler-Thread prüft jede Minute:<br/>geplanter Lauf seit letztem 04:00?"]
    D -->|"nein"| C
    C --> E["sync_log: art = geplant"]
```

Ist der Rechner um 04:00 aus, holen Windows-Aufgabenplanung (`StartWhenAvailable`), launchd und der Scheduler-Thread den Lauf beim nächsten Start nach. Ein doppelter Lauf wird über `sync_log` erkannt.

## Mehrsprachigkeit

Texte kommen ausschliesslich aus `lang/<code>.json`. Der Kern speichert aber **sprachneutrale Werte** (`status: offen`, `prioritaet: hoch`, `typ: task`) und übersetzt erst bei der Anzeige. Ordnernamen werden bei der Erstkonfiguration in der gewählten Sprache in `config.json` geschrieben und danach nicht mehr verändert. Details: [Mehrsprachigkeit](Mehrsprachigkeit).

## Sicherheitsmodell

| Thema | Umsetzung |
|---|---|
| Netzwerk | Flask lauscht nur auf `127.0.0.1`; von anderen Rechnern nicht erreichbar. |
| Pfade | Jeder Pfad aus einem Formular wird mit `abs_in_vault()` geprüft; Pfade ausserhalb des Vaults werden abgelehnt. Unterordner beim Task-Anlegen müssen im Projekt liegen. |
| Dateinamen | `safe_name()` entfernt Pfad- und Sonderzeichen. |
| Überschreiben | Neue Dateien bekommen bei Namenskonflikt `_2`, `_3` …; bestehende Notizen werden nur in einzelnen Frontmatter-Feldern geändert (Status, Datum). |
| Löschen | Der Agent löscht keine Notizen im Vault. |
| Rechte | Läuft als normaler Benutzer, keine Administratorrechte. |
| Daten | Keine Telemetrie, keine Verbindungen nach aussen (ausser `pip`/`winget` bei der Installation). |

**Bekannte Einschränkung:** Die Oberfläche hat keine Anmeldung und keinen CSRF-Schutz. Jedes Programm auf demselben Rechner – und grundsätzlich auch eine präparierte Webseite im Browser – kann Anfragen an `127.0.0.1:5055` senden, z.B. Tasks anlegen oder Status ändern. Lesender Zugriff von fremden Webseiten wird durch die Same-Origin-Policy des Browsers verhindert. Für Mehrbenutzer-Rechner oder sensible Umgebungen ist ein Token-Schutz ein sinnvoller Beitrag (siehe [Entwicklung und Beitragen](Entwicklung-und-Beitragen#ideen-für-beiträge)).

## Grenzen des Designs

- Ein Vault pro Installation.
- Frontmatter-Parser für flache `schlüssel: wert`-Paare (kein vollständiges YAML).
- Vollständiger Sync liest alle Markdown-Dateien; bei sehr grossen Vaults (viele tausend Notizen) dauert er entsprechend länger.
- Die Weboberfläche ist für einen Benutzer gedacht.
