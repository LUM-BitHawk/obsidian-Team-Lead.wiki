← [Nutzung und Beispiele](Nutzung-und-Beispiele) · Weiter: [Kommandozeile und Automatisierung](Kommandozeile-und-Automatisierung)

Alle Daten sind Markdown-Dateien mit einem YAML-Kopfbereich (Frontmatter). **Feldnamen und gespeicherte Werte sind in allen sechs Sprachen gleich** (deutsch), damit ein Vault sprachunabhängig bleibt. Übersetzt werden nur Überschriften, Datei- und Ordnernamen.

## Allgemeine Regeln

| Regel | Grund |
|---|---|
| Datum immer `JJJJ-MM-TT` | Der Agent liest auch `TT.MM.JJJJ` und `TT/MM/JJJJ`, schreibt aber ISO |
| Frontmatter flach: `schlüssel: wert` | Eingerückte Listen und verschachtelte Werte werden ignoriert; mehrere Werte kommagetrennt (`teilnehmer: Anna, Max`), ausser `tags: [a, b]` |
| Wiki-Links im Frontmatter in Anführungszeichen | `kunde: "[[Muster AG]]"` – sonst kein gültiges Obsidian-Property |
| Dateinamen ohne `\ / : * ? " < > \| # ^ [ ]` | werden beim Anlegen entfernt; max. 120 Zeichen; bei Konflikt `_2`, `_3` … |
| `typ` bestimmt die Art der Notiz | `task`, `projekt`, `person`, `meeting`, `entscheidung`, `change`, `jourfixe` |

## Task

Erkennung: Dateiname beginnt mit `Task_` **oder** `typ: task`.

```markdown
---
typ: task
titel: Testkonzept abstimmen
projekt: ERP-Einführung
start: 2026-11-23
ende: 2026-11-27
status: offen
prioritaet: hoch
verantwortlich: AB
erstellt: 2026-11-22
tags: [task]
---
# Testkonzept abstimmen

## Beschreibung

## Checkliste
- [ ] Testfälle sammeln
- [x] Freigabe einholen

## Notizen
```

| Feld | Werte | Bemerkung |
|---|---|---|
| `status` | `offen` · `in_arbeit` · `wartend` · `erledigt` | Fehlt `status`, gilt ein Task als erledigt, wenn alle Checkboxen abgehakt sind. Auch `done`, `fertig`, `closed` u.a. werden als erledigt erkannt. |
| `prioritaet` | `hoch` · `mittel` · `niedrig` | Standard `mittel` |
| `start`, `ende` | Datum | fehlt eines, gilt das andere |
| `projekt` | Name des Projektordners als **Klartext** | kein `[[Link]]`; fehlt es, wird es aus dem Pfad abgeleitet |
| `verantwortlich` | Name oder Kürzel aus der Personennotiz | mehrere mit `,` `;` `/` oder `&` |
| `erledigt_am` | Datum | setzt der Agent beim Abhaken |
| `jourfixe` | Name der Serie | macht den Task zur Pendenz |

**Einordnung** (stichtagbezogen):

| Kategorie | Bedingung |
|---|---|
| heute | `start ≤ heute ≤ ende` |
| überfällig | `ende < heute` |
| geplant | `start > heute` |
| ohne Datum | weder `start` noch `ende` |
| erledigt | `status: erledigt` |

Aufgaben im Stil des Tasks-Plugins (`- [ ] … #task 📅 …`) werden **nicht** als Tasks erkannt; Checkboxen zählen nur als Checkliste innerhalb einer Task-Datei.

## Projekt

`<projekt_ordner>/<Name>/_Projekt_<Name>.md`

```markdown
---
typ: projekt
titel: ERP-Einführung
projekt: ERP-Einführung
kunde: "[[Muster AG]]"
lead: Anna Beispiel
deadline: 2027-03-31
status: aktiv
erstellt: 2026-11-22
tags: [projekt]
---
```

Ein Ordner gilt als Projekt, wenn er im Projektordner liegt (oder – bei leerem `projekt_ordner` – eine Übersichtsnotiz mit `typ: projekt` bzw. einen der Strukturordner enthält).

## Person

`<team_ordner>/<Vorname Nachname>.md`

```markdown
---
typ: person
titel: Anna Beispiel
kuerzel: AB
rolle: Projektleiterin
team: PMO
email: anna.beispiel@beispiel.ch
telefon:
standort:
vertretung: Lea Test
skills: Scrum, PRINCE2
status: aktiv
tags: [team]
---
```

`typ: person` ist Pflicht – sonst fehlt die Person in der Teamansicht. Zuordnung der Tasks über `titel` oder `kuerzel` (Gross-/Kleinschreibung egal).

## Protokolle

| `typ` | Zusatzfelder |
|---|---|
| `meeting` | `datum`, `teilnehmende` |
| `entscheidung` | `datum`, `status: vorgeschlagen` |
| `change` | `datum`, `status: beantragt`, `antragsteller` |

## Jour Fixe

Sitzung: `<jourfixe_ordner>/<Serie>/JF_<JJJJ-MM-TT>_<Serie>.md`

```markdown
---
typ: jourfixe
titel: Jour Fixe Projektteam ERP 22.11.2026
serie: Projektteam ERP
datum: 2026-11-22
projekt: ERP-Einführung
moderation: Anna Beispiel
teilnehmer: Lea Test, Tom Demo, Max Muster
naechster_termin: 2026-11-29
tags: [jourfixe]
---
```

Pendenz: ein Task in `<jourfixe_ordner>/<Serie>/Pendenzen/` mit

```yaml
jourfixe: Projektteam ERP
jf_sitzung: "[[JourFixe/Projektteam ERP/JF_2026-11-22_Projektteam_ERP]]"
```

Turnus für `naechster_termin`: wöchentlich +7 Tage, alle 2 Wochen +14, alle 4 Wochen +28, monatlich gleicher Tag im Folgemonat.

## Tagesübersicht

`<planer_ordner>/Heute.md` und `<planer_ordner>/Archiv/Tagesuebersicht_<Datum>.md` (`typ: planer`) werden bei jedem Sync überschrieben – nicht von Hand bearbeiten.

## Dataview-Abfragen

Offene Tasks eines Projekts (steht in jeder Projektübersicht):

````markdown
```dataview
TABLE start, ende, status, prioritaet, verantwortlich
FROM "Projekte/ERP-Einführung"
WHERE typ = "task" AND status != "erledigt"
SORT ende ASC
```
````

Alle Projekte eines Kunden (in der Kundennotiz `Muster AG.md`):

````markdown
```dataview
TABLE status AS "Status", deadline AS "Deadline", lead AS "Projektleitung"
FROM "Projekte"
WHERE typ = "projekt" AND contains(string(kunde), this.file.name)
```
````

Überfällige Tasks im ganzen Vault:

````markdown
```dataview
TABLE ende AS "Fällig", verantwortlich AS "Wer", projekt AS "Projekt"
FROM ""
WHERE typ = "task" AND status != "erledigt" AND date(ende) < date(today)
SORT ende ASC
```
````

Offene Pendenzen einer Jour-Fixe-Serie:

````markdown
```dataview
TABLE ende AS "Fällig", verantwortlich AS "Wer", status
FROM ""
WHERE typ = "task" AND jourfixe = "Projektteam ERP" AND status != "erledigt"
```
````
