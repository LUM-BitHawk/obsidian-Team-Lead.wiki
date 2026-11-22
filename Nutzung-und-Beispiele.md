← [Konfiguration](Konfiguration) · Weiter: [Datenformat](Datenformat)

Die Oberfläche hat acht Bereiche. Dieses Kapitel zeigt sie an typischen Abläufen aus dem Projektalltag.

| Bereich | Wofür |
|---|---|
| **Heute** | Heute fällig, überfällig, demnächst, nächste Jour Fixes, neuer Task |
| **Tasks** | Alle Tasks nach Dringlichkeit, Filter nach Projekt, Status ändern, „+1 Tag“ |
| **Projekte** | Projekte mit Kunde, Projektleitung, Deadline, offenen Tasks; neues Projekt |
| **Protokolle** | Meeting-Protokoll, Entscheidung, Änderungsantrag aus Vorlagen |
| **Jour Fixe** | Serien mit Turnus, Sitzungen und Pendenzen |
| **Team** | Personenkarten mit offenen und überfälligen Tasks |
| **Suche** | Volltextsuche über den Vault |
| **Einstellungen** | Sprache, Pfade, Sync-Zeit, Sync-Protokoll |

Jeder Titel in der Oberfläche ist ein `obsidian://`-Link und öffnet die Notiz direkt in Obsidian.

---

## 1. Morgenroutine: Was steht heute an?

1. `http://127.0.0.1:5055` öffnen → **Heute**.
2. Oben die Kennzahlen: heute · überfällig · demnächst · Projekte · offene Pendenzen.
3. **Heutige Tasks** abarbeiten: Kästchen anklicken = erledigt. Klappt etwas heute nicht: **+1 Tag** verschiebt Start und Ende um einen Tag und behält die Dauer bei.
4. **Überfällig** (rot umrandet) zuerst klären – verschieben, delegieren oder erledigen.

Dieselbe Übersicht schreibt der Agent jeden Morgen um 04:00 nach `Planer/Heute.md` – eingebettet in deine Daily Note siehst du sie auch auf dem Handy:

```markdown
## Heute
![[Planer/Heute]]
```

## 2. Ein neues Projekt starten

**Projekte → Neues Projekt**: Name `ERP-Einführung`, Kunde `Muster AG`, Projektleitung `Anna Beispiel`, Deadline `31/03/2027`.

Ergebnis im Vault:

```
Projekte/ERP-Einführung/
├── _Projekt_ERP-Einführung.md      ← Übersicht mit Kunde, Lead, Deadline, Dataview-Abfrage
├── 01_Auftrag_und_Vertraege/
├── 02_Planung/
├── 03_Kontakte/
├── 04_Protokolle/
├── 05_Entscheidungen/
├── 06_Berichte/
└── 07_Dokumente/                    ← jeweils mit readme_<Ordner>.md
```

Der Kunde wird als Link `"[[Muster AG]]"` gespeichert. Legst du in Obsidian eine Kundennotiz `Muster AG.md` an, findet eine Dataview-Abfrage dort alle Projekte des Kunden (siehe [Datenformat](Datenformat#dataview-abfragen)).

## 3. Eine Aufgabe delegieren

**Heute** oder **Tasks → Neuer Task**:

| Feld | Beispiel |
|---|---|
| Titel | Testkonzept mit Fachbereich abstimmen |
| Start / Ende | 23/11/2026 – 27/11/2026 |
| Projekt | ERP-Einführung |
| Ordner im Projekt | 02_Planung |
| Priorität | hoch |
| Verantwortlich | `AB` (Kürzel aus dem Team) |
| Checkliste | eine Zeile pro Punkt |

Der Task erscheint sofort unter **Heute/Tasks**, beim Teammitglied unter **Team** und in der Projektübersicht. Die Checkliste wird als Fortschrittsbalken angezeigt (z.B. 1/3).

> **Tipp:** Verantwortliche immer mit dem Namen oder Kürzel aus der Personennotiz eintragen – nur dann ordnet der Agent den Task der Person zu. Mehrere Personen mit Komma trennen: `AB, MM`.

## 4. 1:1-Gespräch vorbereiten

1. **Team** öffnen – jede Karte zeigt die offenen und überfälligen Tasks der Person.
2. Auf den Namen klicken → die Personennotiz öffnet sich in Obsidian.
3. Im Abschnitt *1:1-Gespräche* unter dem Datum protokollieren; vereinbarte Aufgaben als Task anlegen und verlinken.

Die Vorlage für Teammitglieder enthält bereits eine Dataview-Abfrage mit allen offenen Tasks der Person.

## 5. Jour Fixe mit Pendenzen

**Erste Sitzung anlegen:** *Jour Fixe → Neue Sitzung* → Serie „+ Neue Serie …“ → Name `Projektteam ERP`, Turnus *wöchentlich*, Moderation, Teilnehmende, Traktanden.

**Während oder nach der Sitzung:** *Neue Pendenz* → z.B. „Offerte Testumgebung einholen“, verantwortlich `MM`. Ohne Fälligkeit gilt automatisch der nächste Termin der Serie.

**Nächste Woche:** *Neue Sitzung* in derselben Serie – die neue Sitzungsnotiz enthält automatisch eine Tabelle aller **offenen Pendenzen**:

```markdown
## Offene Pendenzen (Stand vor der Sitzung)
| Pendenz | Verantwortlich | Fällig | Status |
|---|---|---|---|
| [[JourFixe/Projektteam ERP/Pendenzen/Task_Offerte_Testumgebung_einholen\|Offerte Testumgebung einholen]] | MM | 24.11.2026 | offen |
```

Pendenzen sind normale Tasks mit dem Zusatzfeld `jourfixe` – sie erscheinen auch unter Heute, Tasks und Team.

![Jour Fixe](https://raw.githubusercontent.com/Lugi-Geek/obsidian-Team-Lead/main/obsidian-agent-readme/docs/screenshots/jourfixe.png)

## 6. Protokoll, Entscheidung, Änderungsantrag

**Protokolle → Neues Protokoll** → Typ wählen, Titel, Projekt.

| Typ | Landet in | Dateiname |
|---|---|---|
| Meeting-Protokoll | `<Projekt>/04_Protokolle/` | `2026-11-22_Meeting_Kickoff.md` |
| Entscheidung | `<Projekt>/05_Entscheidungen/` | `Entscheidung_2026-11-22_Cloud_statt_On-Premises.md` |
| Änderungsantrag | `<Projekt>/05_Entscheidungen/` | `Change_2026-11-22_Zusatzsprache.md` |

Ohne Projekt landen sie unter `Protokolle/<Typ>/`. Aktionspunkte aus Protokollen immer zusätzlich als Task anlegen.

## 7. Aufgaben direkt in Obsidian anlegen

Du musst nicht über die Oberfläche gehen. Jede Datei, deren Name mit `Task_` beginnt oder die `typ: task` im Kopfbereich hat, ist ein Task:

```markdown
---
typ: task
titel: Lieferantenvertrag prüfen
projekt: ERP-Einführung
start: 2026-11-24
ende: 2026-11-26
status: offen
prioritaet: mittel
verantwortlich: Anna Beispiel
---
- [ ] Kündigungsfristen
- [ ] Haftung
```

Nach dem nächsten Sync (**↻ Jetzt aktualisieren** oder automatisch um 04:00) erscheint er in der Oberfläche.

## 8. Suchen

**Suche** durchsucht Titel, Inhalt und Pfad aller Notizen; alle Wörter müssen vorkommen. Treffer im Titel stehen oben.

---

## Häufige Fragen im Alltag

**Ich habe in Obsidian etwas geändert, sehe es aber nicht.** → **↻ Jetzt aktualisieren** klicken. Änderungen über die Oberfläche (abhaken, +1 Tag, neue Notiz) sind sofort sichtbar.

**Ein Task gehört niemandem im Team.** → Feld `verantwortlich` prüfen: Es muss exakt dem Namen (`titel`) oder `kuerzel` der Personennotiz entsprechen.

**Kann ich erledigte Tasks wieder öffnen?** → Ja: unter *Tasks → Erledigt* das grüne Kästchen anklicken.

Mehr unter [Fehlerbehebung](Fehlerbehebung).
