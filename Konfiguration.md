← [Installation](Installation) · Weiter: [Nutzung und Beispiele](Nutzung-und-Beispiele)

Alle Einstellungen stehen in **`config.json`** im Programmordner (nicht im Vault). Die meisten lassen sich unter **Einstellungen** in der Oberfläche ändern; nach dem Speichern liest der Agent den Vault neu ein.

## Beispiel

```json
{
  "sprache": "de",
  "vault_path": "D:\\Obsidian\\Projekte",
  "db_path": "planer.db",
  "port": 5055,
  "sync_zeit": "04:00",
  "demnaechst_tage": 7,
  "projekt_ordner": "Projekte",
  "task_ordner": "Tasks",
  "notiz_ordner": "Protokolle",
  "team_ordner": "Team",
  "jourfixe_ordner": "JourFixe",
  "vorlagen_ordner": "_Vorlagen",
  "planer_ordner": "Planer",
  "task_standard_ordner": "",
  "projekt_struktur": {
    "auftrag": "01_Auftrag_und_Vertraege",
    "planung": "02_Planung",
    "kontakte": "03_Kontakte",
    "protokolle": "04_Protokolle",
    "entscheidungen": "05_Entscheidungen",
    "berichte": "06_Berichte",
    "dokumente": "07_Dokumente"
  }
}
```

## Alle Schlüssel

| Schlüssel | Standard | In der Oberfläche | Bedeutung |
|---|---|:---:|---|
| `sprache` | Sprache der Installation | ✅ | `de`, `en`, `fr`, `it`, `es`, `ro` – Oberfläche, Meldungen, neue Notizen |
| `vault_path` | `~/Documents/Obsidian` | ✅ | Pfad zum Obsidian-Vault |
| `db_path` | `planer.db` | – | SQLite-Datei, relativ zum Programmordner oder absolut |
| `port` | `5055` | – | Port der Weboberfläche (nach Änderung den Agent neu starten) |
| `sync_zeit` | `04:00` | ✅ | Zeit des täglichen Syncs (nach Änderung Installation erneut ausführen, damit die geplante Aufgabe angepasst wird) |
| `demnaechst_tage` | `7` | ✅ | Zeitraum für „Demnächst“ |
| `projekt_ordner` | `Projekte` ¹ | ✅ | Projekte; leer = Projekte direkt im Vault-Hauptordner |
| `task_ordner` | `Tasks` ¹ | ✅ | Tasks ohne Projekt |
| `notiz_ordner` | `Protokolle` ¹ | ✅ | Protokolle ohne Projekt |
| `team_ordner` | `Team` ¹ | ✅ | Personennotizen |
| `jourfixe_ordner` | `JourFixe` ¹ | ✅ | Jour-Fixe-Serien (je Serie ein Unterordner) |
| `vorlagen_ordner` | `_Vorlagen` ¹ | ✅ | Vorlagen, die der Agent verwendet |
| `planer_ordner` | `Planer` ¹ | ✅ | Tagesübersicht `Heute.md` und Archiv |
| `task_standard_ordner` | leer | ✅ | Vorgewählter Unterordner für neue Tasks im Projekt, z.B. `02_Planung` |
| `projekt_struktur` | siehe oben ¹ | – | Unterordner je Projekt, zugeordnet nach Rolle |
| `obsidian_vault_name` | – | – | Optional: erzeugt Links `obsidian://open?vault=<Name>&file=…` statt mit absolutem Pfad |

¹ Die Standardnamen hängen von der Sprache der **Erstinstallation** ab, z.B. `Projects`, `Minutes`, `_Templates` auf Englisch. Ein späterer Sprachwechsel benennt nichts um.

### Rollen in `projekt_struktur`

Die Schlüssel (`auftrag`, `planung` …) sind fest; die Ordnernamen frei. Protokolle landen in der Rolle `protokolle`, Entscheidungen und Änderungsanträge in `entscheidungen`.

```json
"projekt_struktur": {
  "auftrag": "01_Mandat",
  "planung": "02_Plan",
  "kontakte": "03_Stakeholder",
  "protokolle": "04_Meetings",
  "entscheidungen": "05_Decisions",
  "berichte": "06_Reporting",
  "dokumente": "07_Deliverables"
}
```

Bestehende Projekte ergänzt du unter **Projekte → Alle ergänzen**; vorhandene Ordner und Dateien werden nie überschrieben.

## Sprache wechseln

*Einstellungen → Sprache* oder auf der Kommandozeile:

```bash
python agent.py init --sprache fr
```

Gibt es schon eine `config.json`, wird nur die Sprache umgestellt. Feldnamen und Werte im Vault (`status: offen` …) bleiben in allen Sprachen gleich – Details unter [Mehrsprachigkeit](Mehrsprachigkeit).

## Vorlagen anpassen

Beim ersten Sync legt der Agent im Vorlagen-Ordner sechs Vorlagen an (Task, Meeting, Entscheidung, Change, Teammitglied, Jour Fixe). Du kannst sie in Obsidian frei bearbeiten – der Agent verwendet danach deine Version. Gelöschte Vorlagen werden beim nächsten Sync neu angelegt.

Verfügbare Platzhalter: `{{title}}`, `{{date}}`, `{{projekt}}` sowie je Typ die Felder aus [Datenformat](Datenformat). Pflichtfelder im Kopfbereich (`typ`, `titel`, bei Tasks `start`, `ende`, `status` …) setzt der Agent immer selbst, auch wenn sie in der Vorlage fehlen.

## Empfohlene Obsidian-Plugins

| Plugin | Wozu |
|---|---|
| **Dataview** (Community) | Abfragen in Projekt- und Personennotizen: offene Tasks pro Projekt bzw. Person |
| **Vorlagen** (Kern) | dieselben Vorlagen auch in Obsidian nutzen; `{{title}}` und `{{date}}` sind kompatibel |
| **Templater** (Community, optional) | erweiterte Vorlagen |

Das Community-Plugin *Tasks* ist nicht nötig: Aufgaben im Stil `- [ ] … #task 📅 …` erkennt der Agent bewusst nicht – nachverfolgte Aufgaben sind eigene Dateien.

## Mehrere Vaults

Pro Installation ein Vault. Für einen zweiten Vault eine zweite Kopie des Programms mit eigener `config.json` (anderer `port`, anderer `db_path`) betreiben.
