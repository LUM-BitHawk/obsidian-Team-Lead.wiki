← [Architektur](Architektur) · Weiter: [Mehrsprachigkeit](Mehrsprachigkeit)

Die Weboberfläche (`app.py`) ist zugleich die Schnittstelle. Basis-URL: `http://127.0.0.1:5055` (Port in `config.json`).

- **Seiten** (`GET`) liefern HTML.
- **Aktionen** (`POST`) erwarten Formulardaten (`application/x-www-form-urlencoded`) und antworten mit einer Weiterleitung (`302`) zurück auf die aufrufende Seite. Erfolg oder Fehler steht als Meldung auf der Zielseite.
- **JSON** liefert derzeit eine Route: `/api/projektordner`.
- Pfadangaben (`pfad`) sind immer relativ zum Vault, z.B. `Projekte/ERP-Einführung/Task_Review.md`.
- Datumswerte: `JJJJ-MM-TT` (auch `TT.MM.JJJJ` wird akzeptiert).

Ist der Vault-Ordner nicht erreichbar, leiten alle Routen ausser `/einstellungen` dorthin um.

## Seiten (GET)

| Route | Parameter | Inhalt |
|---|---|---|
| `/` | – | Heute: Kennzahlen, heutige/überfällige/demnächst fällige Tasks, nächste Jour Fixes |
| `/tasks` | `projekt` (optional) | alle Tasks nach Kategorie, gefiltert nach Projekt |
| `/projekte` | – | Projekte mit Kunde, Lead, Deadline, offenen Tasks |
| `/protokolle` | `projekt` (optional, vorgewählt) | zuletzt geänderte Protokolle, Formular |
| `/jourfixe` | `serie`, `erledigte=1` | Serien, Pendenzen, Sitzungen |
| `/team` | – | Personenkarten mit offenen Tasks |
| `/suche` | `q` | Volltextsuche |
| `/einstellungen` | – | Einstellungen und Sync-Protokoll |

## Aktionen (POST)

### `POST /sync`
Vault vollständig einlesen.

```bash
curl -s -o /dev/null -X POST http://127.0.0.1:5055/sync
```

### `POST /tasks/neu`

| Feld | Pflicht | Beschreibung |
|---|:---:|---|
| `titel` | ✅ | Titel des Tasks |
| `start`, `ende` | | Datum; fehlt `start`, gilt heute; fehlt `ende`, gilt `start` |
| `projekt` | | Name des Projektordners |
| `unterordner` | | Unterordner im Projekt, z.B. `02_Planung` |
| `prioritaet` | | `hoch`, `mittel` (Standard), `niedrig` |
| `verantwortlich` | | Name oder Kürzel |
| `beschreibung` | | Freitext |
| `checkliste` | | eine Zeile pro Punkt |

```bash
curl -s -o /dev/null -X POST http://127.0.0.1:5055/tasks/neu \
  --data-urlencode "titel=Testkonzept abstimmen" \
  -d start=2026-11-23 -d ende=2026-11-27 \
  --data-urlencode "projekt=ERP-Einführung" -d unterordner=02_Planung \
  -d prioritaet=hoch -d verantwortlich=AB \
  --data-urlencode $'checkliste=Testfälle sammeln\nFreigabe einholen'
```

### `POST /tasks/status`

| Feld | Pflicht | Beschreibung |
|---|:---:|---|
| `pfad` | ✅ | Pfad der Task-Datei |
| `status` | ✅ | `offen`, `in_arbeit`, `wartend`, `erledigt` |

```bash
curl -s -o /dev/null -X POST http://127.0.0.1:5055/tasks/status \
  --data-urlencode "pfad=Projekte/ERP-Einführung/Task_Testkonzept_abstimmen.md" -d status=erledigt
```

### `POST /tasks/verschieben`

| Feld | Pflicht | Beschreibung |
|---|:---:|---|
| `pfad` | ✅ | Pfad der Task-Datei |
| `tage` | | Anzahl Tage (Standard 1); Dauer bleibt erhalten, Start frühestens heute |

### `POST /projekte/neu`

| Feld | Pflicht | Beschreibung |
|---|:---:|---|
| `name` | ✅ | Projektname = Ordnername |
| `kunde` | | wird als `"[[Kunde]]"` gespeichert |
| `lead` | | Projektleitung |
| `deadline` | | Datum |
| `beschreibung` | | Ziel und Umfang |

Existiert das Projekt schon, werden nur fehlende Unterordner ergänzt.

### `POST /projekte/ergaenzen`
Fehlende Standardordner in allen Projekten anlegen. Keine Felder.

### `POST /protokolle/neu`

| Feld | Pflicht | Beschreibung |
|---|:---:|---|
| `typ` | ✅ | `meeting`, `entscheidung`, `change` |
| `titel` | ✅ | Titel |
| `projekt` | | Projekt; sonst Ablage im Protokoll-Ordner |

### `POST /team/neu`

Felder: `titel` (Name, Pflicht), `kuerzel`, `rolle`, `team`, `email`, `telefon`, `standort`, `vertretung`, `skills`.

### `POST /jourfixe/sitzung`

| Feld | Pflicht | Beschreibung |
|---|:---:|---|
| `serie` | ✅ | Name der Serie, oder `__neu__` zusammen mit `serie_neu` |
| `datum` | | Standard heute |
| `turnus` | | `woechentlich`, `zweiwoechentlich`, `vierwoechentlich`, `monatlich` |
| `naechster_termin` | | überschreibt den aus dem Turnus berechneten Termin |
| `moderation`, `teilnehmer`, `projekt` | | |
| `agenda` | | eine Zeile pro Traktandum |

### `POST /jourfixe/pendenz`

| Feld | Pflicht | Beschreibung |
|---|:---:|---|
| `serie` | ✅ | bestehende Serie |
| `titel` | ✅ | Pendenz |
| `verantwortlich`, `prioritaet`, `projekt`, `beschreibung` | | |
| `ende` | | ohne Angabe: nächster Termin der Serie |

### `POST /einstellungen`

Felder: `sprache`, `vault_path`, `projekt_ordner`, `task_ordner`, `notiz_ordner`, `team_ordner`, `jourfixe_ordner`, `vorlagen_ordner`, `planer_ordner`, `task_standard_ordner`, `sync_zeit`, `demnaechst_tage`. Speichert `config.json` und liest den Vault neu ein.

## JSON

### `GET /api/projektordner?projekt=<Name>`

Unterordner eines Projekts (bis drei Ebenen), live aus dem Vault gelesen – verwendet von der Ordnerauswahl im Task-Formular.

```bash
curl -s "http://127.0.0.1:5055/api/projektordner?projekt=ERP-Einf%C3%BChrung"
```

```json
{
  "ordner": [
    {"name": "01_Auftrag_und_Vertraege", "pfad": "01_Auftrag_und_Vertraege", "tiefe": 0},
    {"name": "02_Planung", "pfad": "02_Planung", "tiefe": 0}
  ],
  "standard": ""
}
```

`standard` ist der vorgewählte Ordner aus `task_standard_ordner`.

## Hinweise

- Keine Authentifizierung, kein CSRF-Schutz – siehe [Sicherheitsmodell](Architektur#sicherheitsmodell).
- Für Skripte ist die [Python-API](Kommandozeile-und-Automatisierung#python-api) meist bequemer, weil sie Rückgabewerte und Fehler direkt liefert.
- Eine JSON-API für alle Bereiche wäre ein willkommener Beitrag ([Entwicklung und Beitragen](Entwicklung-und-Beitragen#ideen-für-beiträge)).
