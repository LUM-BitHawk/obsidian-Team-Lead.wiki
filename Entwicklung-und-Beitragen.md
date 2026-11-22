← [Mehrsprachigkeit](Mehrsprachigkeit) · Weiter: [Fehlerbehebung](Fehlerbehebung)

Der Obsidian-Agent ist Open Source: Der Quellcode kann von allen mit Vorschlägen ergänzt werden. Beiträge sind willkommen – Fehlermeldungen, Ideen, Übersetzungen, Dokumentation und Code.

## Projektstruktur

```
obsidian-Team-Lead/
├── obsidian-agent/            ← Programm (das, was installiert wird)
│   ├── agent.py               ← Kernlogik + CLI
│   ├── app.py                 ← Flask-Weboberfläche
│   ├── i18n.py                ← Sprachen
│   ├── lang/*.json            ← Texte in 6 Sprachen
│   ├── templates/  static/    ← Oberfläche
│   ├── installieren.ps1 …     ← Windows-Einrichtung
│   ├── mac/                   ← macOS-Einrichtung
│   └── README*.md             ← Anleitung in 6 Sprachen
├── tools/
│   ├── build.py               ← baut ZIP, Windows-Setup und macOS-Paket
│   ├── gen_mac_texte.py       ← erzeugt mac/texte/*.sh aus lang/*.json
│   ├── setup-windows/         ← Setup-Assistent: main.go, assistent.ps1, Grafiken, winres.py
│   ├── macos/                 ← macpkg.py (BOM, cpio, xar), pkgcheck.py, postinstall
│   └── signieren/             ← Signier-Skripte für Windows und macOS
├── tests/test_smoke.py        ← Rauchtest aller Sprachen
├── obsidian-agent-readme/     ← Marketing-Seiten, Doku-Index, Screenshots
└── dist/                      ← Build-Ergebnis (nicht im Repository)
```

## Entwicklungsumgebung

```bash
git clone https://github.com/Lugi-Geek/obsidian-Team-Lead.git
cd obsidian-Team-Lead/obsidian-agent
python3 -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python agent.py init --sprache de
# in config.json "vault_path" auf einen Test-Vault setzen – nicht auf deinen echten Vault!
python app.py                        # http://127.0.0.1:5055
```

> **Tipp:** Arbeite mit einem eigenen Test-Vault. Ein leerer Ordner genügt; die Struktur legt der Agent beim ersten Sync an.

Änderungen an Templates und CSS siehst du nach einem Neuladen im Browser; Änderungen an Python-Dateien erfordern einen Neustart von `app.py`.

## Tests

```bash
python tests/test_smoke.py           # oder: python -m pytest tests
```

Der Rauchtest legt in jeder der sechs Sprachen einen temporären Vault an, erzeugt Projekte, Tasks, Protokolle und Jour Fixes, ruft alle Seiten der Oberfläche auf und prüft, dass keine unübersetzten Schlüssel sichtbar sind und alle Sprachdateien dieselben Schlüssel haben.

## Release bauen

```bash
python tools/build.py                # ZIP + Windows-Setup + macOS-Paket nach dist/
python tools/build.py --ohne-exe     # ohne Go
python tools/macos/pkgcheck.py dist/Obsidian-Agent.pkg   # Paketstruktur prüfen
```

| Benötigt | Wofür |
|---|---|
| Python 3.10+ | Build-Skript, macOS-Paket |
| Go 1.21+ | Windows-Setup (Cross-Compile, läuft auch unter Linux/macOS) |
| pandoc (optional) | Anleitung als HTML für „Anleitung anzeigen“ |

**Wie die Installer entstehen:**

- **Windows:** `tools/setup-windows/main.go` bettet das Programm (`app.zip`) und den Assistenten (`gui.zip`) ein, entpackt beides in einen temporären Ordner und startet `assistent.ps1` (Windows Forms) mit PowerShell. `winres.py` erzeugt die Ressourcen-Datei mit Programmsymbol und Manifest (`asInvoker`, keine Adminrechte). Der Assistent kopiert die Dateien und ruft `installieren.ps1 -Still` auf, dessen Fortschrittszeilen (`##<Prozent>`) den Balken steuern.
- **macOS:** `tools/macos/macpkg.py` erzeugt ein Flat-Package (Distribution, PackageInfo, Bom, Payload, Scripts) ohne Apple-Werkzeuge. Installiert wird ins Benutzerverzeichnis (`enable_currentUserHome`), danach öffnet `postinstall` die Einrichtung im Terminal.

**Signieren** (empfohlen für Veröffentlichungen): siehe `tools/signieren/` mit Skripten für `signtool`/`osslsigncode` (Windows) und `productsign` + `notarytool` (macOS). Ohne Signatur zeigen Windows und macOS beim ersten Start eine Warnung.

## Konventionen

- **Sprache im Code:** Bezeichner und Kommentare sind deutsch (`task_anlegen`, `projekt_struktur`). Bitte beibehalten.
- **Keine neuen Laufzeit-Abhängigkeiten** ohne guten Grund – heute braucht der Agent nur Flask.
- **Markdown bleibt die Wahrheit:** Neue Funktionen speichern ihre Daten im Vault (Frontmatter), nicht nur in der Datenbank.
- **Sprachneutrale Werte:** Neue Felder und Werte im Frontmatter deutsch und in allen Sprachen gleich; Anzeige über `lang/*.json`.
- **Jeder sichtbare Text** kommt aus `lang/*.json` – in allen sechs Sprachen (notfalls zunächst Englisch in den übrigen und im PR vermerken).
- **Nichts überschreiben, nichts löschen** im Vault des Benutzers.
- **Farben nur über CSS-Variablen** aus `static/style.css` (Hell- und Dunkelmodus, Kontraste nach WCAG AA).
- Python: lesbar vor clever, Typ-Hinweise wo sinnvoll, Zeilenlänge ~120.

## Beitragen: so geht's

1. **Issue** eröffnen oder einen bestehenden kommentieren – kurz beschreiben, was du ändern willst.
2. Repository **forken**, Branch anlegen: `git checkout -b feature/kurze-beschreibung`.
3. Ändern, `python tests/test_smoke.py` laufen lassen, Oberfläche in mindestens zwei Sprachen ansehen.
4. **Pull Request** stellen mit: Was, warum, Screenshots bei Oberflächenänderungen, betroffene Sprachen.

### Gute Fehlermeldung

- Version (`obsidian-agent/VERSION`), Betriebssystem, Python-Version
- Was du gemacht hast, was passiert ist, was du erwartet hast
- Protokoll: `setup.log` (Windows-Setup), `%LOCALAPPDATA%\obsidian-agent\gui.log` (Windows) bzw. `~/Library/Logs/obsidian-agent/` (macOS)
- **Keine** echten Vault-Inhalte, Namen oder Kundendaten anhängen

## Ideen für Beiträge

| Idee | Aufwand |
|---|---|
| Token- bzw. CSRF-Schutz für die Weboberfläche | mittel |
| JSON-API für Tasks, Projekte, Team (`/api/...`) | mittel |
| Weitere Sprachen (z.B. Niederländisch, Portugiesisch) | klein – siehe [Mehrsprachigkeit](Mehrsprachigkeit) |
| Kalenderexport (iCal) für Deadlines und Jour Fixes | mittel |
| Gantt- oder Zeitachsenansicht pro Projekt | gross |
| Inkrementeller Sync (nur geänderte Dateien) für grosse Vaults | mittel |
| Unit-Tests für Frontmatter-Parser und Task-Einordnung | klein |
| Linux-Paket (AppImage, .deb) | mittel |

## Lizenz

Die Lizenz steht in der Datei `LICENSE` im Repository. Mit einem Beitrag erklärst du dich einverstanden, dass er unter dieser Lizenz veröffentlicht wird.
