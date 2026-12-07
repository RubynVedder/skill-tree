# Skill Tree – Claude Code & opencode

Alle Skills mit Erklärung · every skill explained (DE/EN)

## Teil 1: Claude Code

### Code & Qualität

- **code-review** – Prüft Änderungen auf echte Fehler – Stufen low bis max. *Reviews changes for real bugs – levels low to max.*  
  So schreibst du es: `/code-review` · Beispiel: „Prüf meine Änderungen auf Fehler.“
- **simplify** – Räumt geänderten Code auf: einfacher, weniger doppelt. *Cleans up changed code: simpler, less duplication.*  
  So schreibst du es: `/simplify` · Beispiel: „Mach den neuen Code einfacher.“
- **security-review** – Sicherheits-Check der offenen Änderungen im Branch. *Security check of pending branch changes.*  
  So schreibst du es: `/security-review` · Beispiel: „Ist mein Code sicher?“
- **init** – Legt eine CLAUDE.md mit Projektwissen an. *Creates a CLAUDE.md with project knowledge.*  
  So schreibst du es: `/init` · Beispiel: „Lern mein Projekt kennen.“
- **run** – Startet die App und zeigt, dass die Änderung läuft. *Launches the app to prove a change works.*  
  So schreibst du es: `/run` · Beispiel: „Starte die App und zeig, dass es läuft.“

### GitHub & Abläufe

- **ship** – Commit, Push, Pull Request – und betreut ihn bis zum Ende. *Commit, push, pull request – and tends it to the end.*  
  So schreibst du es: `/ship` · Beispiel: „Lade alles auf GitHub hoch.“
- **steward** – Wacht über einen offenen PR: CI-Fehler, Konflikte, Kommentare. *Watches an open PR: CI failures, conflicts, comments.*  
  So schreibst du es: `/steward` · Beispiel: „Pass auf meinen Pull Request auf.“
- **loop** – Wiederholt eine Aufgabe im Takt, z. B. alle 5 Minuten. *Repeats a task on an interval, e.g. every 5 minutes.*  
  So schreibst du es: `/loop 5m <Aufgabe>` · Beispiel: „Prüf alle 5 Minuten den Download.“
- **schedule** – Plant Cloud-Aufgaben per Zeitplan oder einmalig. *Schedules cloud tasks on cron or once.*  
  So schreibst du es: `/schedule` · Beispiel: „Mach das jeden Montag um 9 Uhr.“
- **claude-approvals** – Regeln, welche Änderungen ohne Review durchgehen. *Rules for which changes may merge unreviewed.*  
  So schreibst du es: `/claude-approvals` · Beispiel: „Welche Änderungen brauchen ein Review?“

### Einstellungen & Erweiterung

- **update-config** – Ändert settings.json: Rechte, Hooks, Variablen. *Edits settings.json: permissions, hooks, env vars.*  
  So schreibst du es: `/update-config` · Beispiel: „Erlaube npm-Befehle ohne Nachfrage.“
- **fewer-permission-prompts** – Erlaubt häufige harmlose Befehle – weniger Rückfragen. *Allow-lists common safe commands – fewer prompts.*  
  So schreibst du es: `/fewer-permission-prompts` · Beispiel: „Frag mich nicht so oft.“
- **keybindings-help** – Eigene Tastenkürzel einrichten. *Customise keyboard shortcuts.*  
  So schreibst du es: `/keybindings-help` · Beispiel: „Leg Speichern auf Strg+S.“
- **plugin-authoring** – Baut Mods: Themes, Panels, Statuszeile, Hooks. *Builds mods: themes, panels, status line, hooks.*  
  So schreibst du es: `/plugin-authoring` · Beispiel: „Bau mir ein dunkles Theme.“
- **skill-creator** – Neue Skills bauen, testen und verbessern. *Create, test and improve skills.*  
  So schreibst du es: `/skill-creator` · Beispiel: „Bau mir einen Skill für Rechnungen.“
- **claude-api** – Nachschlagewerk für Claude-API und SDK. *Reference for the Claude API and SDK.*  
  So schreibst du es: `/claude-api` · Beispiel: „Wie nutze ich Claude in meiner App?“

### Browser & Computer

- **claude-in-chrome / chrome-browser** – Steuert dein Chrome: klicken, tippen, Screenshots. *Drives your Chrome: click, type, screenshots.*  
  So schreibst du es: `/claude-in-chrome` · Beispiel: „Öffne die Seite und füll das Formular aus.“
- **built-in-browser** – Browser-Fenster direkt in der Claude-Desktop-App. *Browser pane inside the Claude desktop app.*  
  So schreibst du es: `einfach beschreiben` · Beispiel: „Zeig mir die Seite im Browser-Fenster.“
- **computer-use** – Bedient Desktop-Programme per Bildschirm und Maus. *Operates desktop apps via screen and mouse.*  
  So schreibst du es: `einfach beschreiben` · Beispiel: „Öffne die Einstellungen am PC.“

### Dokumente & Daten

- **pdf** – PDFs lesen, zusammenfügen, ausfüllen, erstellen. *Read, merge, fill and create PDFs.*  
  So schreibst du es: `/pdf` · Beispiel: „Mach aus 3 PDFs eins.“
- **docx** – Word-Dateien erstellen und bearbeiten. *Create and edit Word files.*  
  So schreibst du es: `/docx` · Beispiel: „Schreib mir einen Brief als Word-Datei.“
- **xlsx** – Tabellen: Formeln, Diagramme, Daten aufräumen. *Spreadsheets: formulas, charts, data cleanup.*  
  So schreibst du es: `/xlsx` · Beispiel: „Mach eine Tabelle mit Diagramm.“
- **pptx** – PowerPoint-Folien bauen und auslesen. *Build and read PowerPoint decks.*  
  So schreibst du es: `/pptx` · Beispiel: „Bau mir 5 Folien zum Thema KI.“
- **docs** – Teilbare Online-Dokumente mit Kommentaren. *Shareable online docs with comments.*  
  So schreibst du es: `/docs` · Beispiel: „Schreib einen Bericht zum Teilen.“
- **google-workspace** – Google Docs, Sheets, Slides bearbeiten. *Edit Google Docs, Sheets, Slides.*  
  So schreibst du es: `/google-workspace` · Beispiel: „Ändere mein Google Sheet.“
- **dataviz** – Saubere Diagramme und Dashboards. *Clean charts and dashboards.*  
  So schreibst du es: `/dataviz` · Beispiel: „Zeig die Zahlen als Diagramm.“

### Recherche & Medien

- **deep-research** – Recherche über viele Quellen, fertiger Bericht. *Multi-source research, finished report.*  
  So schreibst du es: `/deep-research` · Beispiel: „Vergleich die 5 besten Laptops.“
- **watch-video** – „Schaut“ Videos: Standbilder + Transkript. *"Watches" videos: keyframes + transcript.*  
  So schreibst du es: `/watch-video <Datei/Link>` · Beispiel: „Was passiert in diesem Video?“
- **morning** – Morgen-Briefing als Seite. *Morning brief as a page.*  
  So schreibst du es: `/morning` · Beispiel: „Zeig mein Morgen-Briefing.“
- **import-memory** – Übernimmt Gedächtnis aus anderen KI-Assistenten. *Imports memory from other AI assistants.*  
  So schreibst du es: `/import-memory` · Beispiel: „Übernimm mein ChatGPT-Gedächtnis.“

### Reverse Engineering

- **reverse-engineer-anything** – REA: Programme, Apps, Firmware zerlegen und erklären. *REA: take apart and explain apps, binaries, firmware.*  
  So schreibst du es: `/reverse-engineer-anything` · Beispiel: „Wie funktioniert diese App innen?“

## Teil 2: opencode

### Reverse Engineering

- **reverse-engineer-anything** – REA: Programme, Apps, Firmware zerlegen und erklären. *REA: take apart and explain apps, binaries, firmware.*  
  So schreibst du es: `/reverse-engineer-anything` · Beispiel: „Wie funktioniert diese App innen?“

### opencode – eingebaut

- **build (Agent)** – Standard-Agent: liest, schreibt, führt Befehle aus. *Default agent: reads, writes, runs commands.*  
  So schreibst du es: `Tab-Taste → build` · Beispiel: „Bau die Funktion ein.“
- **plan (Agent)** – Nur planen und analysieren, ändert nichts. *Plan and analyse only, changes nothing.*  
  So schreibst du es: `Tab-Taste → plan` · Beispiel: „Plan erst, ändere noch nichts.“
- **general / explore** – Unter-Agenten für Suche und Teilaufgaben. *Sub-agents for search and sub-tasks.*  
  So schreibst du es: `@general  @explore` · Beispiel: „@explore such alle Login-Stellen.“
- **/init  /compact  /undo** – AGENTS.md anlegen, Chat verdichten, rückgängig. *Create AGENTS.md, compact chat, undo.*  
  So schreibst du es: `/init  /compact  /undo` · Beispiel: /undo = letzte Änderung zurück
- **skill-Werkzeug** – Lädt SKILL.md aus ~/.agents/skills – wie Claude Code. *Loads SKILL.md from ~/.agents/skills – like Claude Code.*  
  So schreibst du es: `einfach beschreiben` · Beispiel: Datei: ~/.agents/skills/<name>/SKILL.md

---
Ideen, Konzeptionen und Umsetzungen in Zusammenarbeit mit Richel Vedder.

github.com/RubynVedder · YouTube: R&R Vedder AI