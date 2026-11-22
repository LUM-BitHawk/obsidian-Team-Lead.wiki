# ◆ Obsidian-Agent Wiki

**Projektmanagement mit Obsidian – lokal, ohne Cloud, Open Source.**

Der Obsidian-Agent ist eine schlanke Weboberfläche, die neben Obsidian läuft. Er liest deinen Vault, zeigt Tasks, Projekte, Protokolle, Jour Fixes und dein Team auf einen Blick und legt neue Notizen im richtigen Format an. Deine Notizen bleiben reines Markdown – du kannst jederzeit direkt in Obsidian weiterarbeiten.

![Tagesübersicht](https://raw.githubusercontent.com/Lugi-Geek/obsidian-Team-Lead/main/obsidian-agent-readme/docs/screenshots/heute.png)

## Auf einen Blick

| | |
|---|---|
| **Version** | 2.0.0 |
| **Plattformen** | Windows 10/11, macOS 10.13+, Linux |
| **Voraussetzung** | Python 3.10+ (Windows-Setup installiert es bei Bedarf), unter macOS 3.9+ |
| **Sprachen** | Deutsch, English, Français, Italiano, Español, Română |
| **Oberfläche** | Browser unter `http://127.0.0.1:5055` – nur auf deinem Rechner erreichbar |
| **Technik** | Python, Flask, SQLite, Jinja-Templates, ein CSS-File ohne Build-Schritt |
| **Daten** | Markdown im Obsidian-Vault; SQLite nur als Index |

> 💡 **Der Quellcode ist offen und kann von allen mit Vorschlägen ergänzt werden** – als [Issue](https://github.com/Lugi-Geek/obsidian-Team-Lead/issues) oder Pull Request. Wie das geht: [Entwicklung und Beitragen](Entwicklung-und-Beitragen).

## Inhalt dieses Wikis

### 🚀 Loslegen
- [Installation](Installation) – Voraussetzungen, Setup für Windows, macOS und Linux, Update, Deinstallation
- [Konfiguration](Konfiguration) – `config.json`, Ordnernamen, Sprache, Sync-Zeit, empfohlene Obsidian-Plugins

### 📋 Im Alltag
- [Nutzung und Beispiele](Nutzung-und-Beispiele) – typische Abläufe: Morgenroutine, Projekt starten, Aufgaben delegieren, 1:1, Jour Fixe
- [Datenformat](Datenformat) – wie Tasks, Projekte, Personen und Protokolle im Vault aussehen, Dataview-Abfragen
- [Kommandozeile und Automatisierung](Kommandozeile-und-Automatisierung) – CLI, Python-API, Skripte, geplante Läufe

### 🔧 Unter der Haube
- [Architektur](Architektur) – Komponenten, Datenflüsse, Datenbank, Sicherheitsmodell
- [HTTP-Schnittstelle](HTTP-Schnittstelle) – alle Routen mit Parametern und `curl`-Beispielen
- [Mehrsprachigkeit](Mehrsprachigkeit) – wie Übersetzungen funktionieren und wie du eine Sprache ergänzt

### 🤝 Mitmachen
- [Entwicklung und Beitragen](Entwicklung-und-Beitragen) – Entwicklungsumgebung, Projektstruktur, Installer bauen, Pull Requests
- [Fehlerbehebung](Fehlerbehebung) – häufige Probleme und ihre Lösung

## Grundprinzipien

1. **Markdown ist die Wahrheit.** Jede Aufgabe, jedes Projekt, jedes Protokoll ist eine normale Markdown-Datei mit YAML-Kopfbereich. Die Datenbank `planer.db` wird bei jedem Sync komplett aus dem Vault neu aufgebaut.
2. **Lokal und privat.** Der Server lauscht nur auf `127.0.0.1`. Es gibt keine Konten, keine Telemetrie, keine Cloud.
3. **Ergänzt Obsidian, ersetzt es nicht.** Jeder Titel ist ein `obsidian://`-Link; Dataview-Abfragen funktionieren weiter.
4. **Kein Lock-in.** Ohne den Agent bleiben alle Notizen vollständig lesbar und bearbeitbar.

## Downloads

| Plattform | Datei |
|---|---|
| 🪟 Windows | [Obsidian-Agent-Setup-2.0.0-Windows.zip](https://github.com/Lugi-Geek/obsidian-Team-Lead/raw/main/Obsidian-Agent-Setup-2.0.0-Windows.zip) |
| 🍎 macOS | [Obsidian-Agent-Mac.zip](https://github.com/Lugi-Geek/obsidian-Team-Lead/raw/main/Obsidian-Agent-Mac.zip) |
| 📦 Quellcode | [Repository](https://github.com/Lugi-Geek/obsidian-Team-Lead) |

