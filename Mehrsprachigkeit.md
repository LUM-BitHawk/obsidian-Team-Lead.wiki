← [HTTP-Schnittstelle](HTTP-Schnittstelle) · Weiter: [Entwicklung und Beitragen](Entwicklung-und-Beitragen)

Der Obsidian-Agent unterstützt **Deutsch (Master), English, Français, Italiano, Español und Română**.

## Was übersetzt wird – und was nicht

| Übersetzt | Bleibt gleich (sprachneutral) |
|---|---|
| Oberfläche, Meldungen, Datumsformat, Wochentage | Feldnamen im Frontmatter: `typ`, `titel`, `start`, `ende`, `status`, `prioritaet`, `verantwortlich` … |
| Überschriften in Vorlagen und neuen Notizen | gespeicherte Werte: `offen`, `in_arbeit`, `wartend`, `erledigt`, `hoch`, `mittel`, `niedrig` |
| Ordner- und Dateinamen **bei der Erstinstallation** | `typ`-Werte: `task`, `projekt`, `person`, `meeting` … |
| Tagesübersicht `Heute.md` | Dateipräfixe `Task_`, `JF_` |
| Installer und Deinstallation (Windows, macOS) | |

So kann ein Team mit verschiedenen Sprachen im selben Vault arbeiten: Jede Person sieht die Oberfläche in ihrer Sprache, die Daten sind identisch.

## Aufbau

```
lang/
├── de.json   ← Master, ≈ 400 Schlüssel
├── en.json
├── fr.json
├── it.json
├── es.json
└── ro.json
mac/texte/<code>.sh   ← aus lang/*.json erzeugt (Installer-Texte für Bash)
```

Ausschnitt aus `lang/de.json`:

```json
{
  "nav.heute": "Heute",
  "task.tage_ueber": "{n} T. über",
  "meldung.task_angelegt": "Task angelegt: {pfad}",
  "struktur.planung.name": "02_Planung",
  "vorlage.task.text": ["---", "typ: task", "titel: {{title}}", "…"]
}
```

| Präfix | Verwendung |
|---|---|
| `nav.`, `feld.`, `kpi.`, `gruppe.`, `task.`, `projekt.`, `jf.`, `team.`, `einst.`, `suche.`, `allg.` | Oberfläche |
| `status.`, `prio.`, `typ.`, `turnus.`, `sync.` | Anzeige der sprachneutralen Werte |
| `meldung.`, `fehler.` | Erfolgs- und Fehlermeldungen |
| `ordner.`, `datei.`, `struktur.` | Standardnamen bei der Erstkonfiguration |
| `vorlage.<typ>.text/datei/label/dateiname` | Notizvorlagen |
| `planer.`, `readme.`, `cli.` | Tagesübersicht, Readme-Dateien, Kommandozeile |
| `inst.`, `deinst.`, `exe.`, `wiz.`, `pkg.` | Installer, Setup-Assistent, macOS-Paket |
| `format.datum`, `wochentage`, `datum.` | Datumsformat, Wochentage, Datumsfelder |

## Laufzeit

```python
import i18n
i18n.text("fr", "meldung.task_angelegt", pfad="Tasks/Task_X.md")
# 'Tâche créée : Tasks/Task_X.md'
```

- `{platzhalter}` werden mit `str.format` ersetzt; `{{title}}` in Vorlagen ersetzt der Agent selbst.
- Listen (z.B. Vorlagentexte) werden zeilenweise zusammengefügt.
- Fehlt ein Schlüssel, gilt der deutsche Text, sonst der Schlüssel selbst.
- In Templates: `{{ t('nav.heute') }}`, mit Werten `{{ t('team.offene_tasks', n=3) }}`.
- Fehlermeldungen aus dem Kern sind `AgentFehler(key, **werte)` und werden erst in der Oberfläche übersetzt.

## Eine neue Sprache hinzufügen

1. `lang/de.json` nach `lang/<code>.json` kopieren (zweistelliger ISO-Code, z.B. `nl`).
2. Alle Werte übersetzen. **Nicht** übersetzen:
   - die Schlüssel selbst,
   - Platzhalter wie `{n}`, `{pfad}`, `{{title}}`,
   - die Frontmatter-Zeilen in `vorlage.*.text` (alles zwischen den beiden `---`).
3. Ordner- und Dateinamen (`ordner.*`, `struktur.*.name`, `vorlage.*.datei`) am besten ohne Akzente und Sonderzeichen.
4. In `i18n.py` die Sprache in `SPRACHEN` eintragen, z.B. `"nl": "Nederlands"`.
5. Für die Installer: Sprache im Windows-Assistenten (`$Sprachen` in `assistent.ps1`), in `installieren.ps1`/`deinstallieren.ps1` (Liste der Codes) und in `mac/installieren_mac.command` (Auswahlliste) ergänzen; `mac/texte/<code>.sh` neu erzeugen.
6. Prüfen (siehe unten) und einen Pull Request stellen.

## Prüfen

Ein kurzer Test, ob alle Schlüssel und Platzhalter vorhanden sind:

```python
import json, re, sys
de = json.load(open("lang/de.json", encoding="utf-8"))
x = json.load(open(f"lang/{sys.argv[1]}.json", encoding="utf-8"))
ph = lambda v: sorted(set(re.findall(r"\{\{?[a-z_]+\}?\}", "\n".join(v) if isinstance(v, list) else v)))
print("fehlt:", sorted(set(de) - set(x)))
print("zuviel:", sorted(set(x) - set(de)))
print("Platzhalter:", [k for k in de if k in x and ph(de[k]) != ph(x[k])])
```

Danach die Oberfläche mit `python agent.py init --sprache <code>` umstellen und alle Seiten einmal öffnen.
