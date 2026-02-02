# PokéSQL Trainer 🎮

Ein interaktives Lernmodul zu SQL-Teilsprachen (DDL, DML, DQL, DCL) im Pokémon-Stil.

## 🌐 Live Demo

Diese Seite ist auf GitHub Pages verfügbar:
`https://[DEIN-USERNAME].github.io/[REPOSITORY-NAME]/`

## 📚 Lernziele

- Unterscheidung der SQL-Teilsprachen (DDL, DML, DQL, DCL)
- Zuordnung von SQL-Befehlen zu den richtigen Kategorien
- Praktische Anwendung durch interaktive Übungen

## 🚀 GitHub Pages Deployment

### Option 1: Über GitHub Webinterface

1. Erstelle ein neues Repository auf GitHub
2. Pushe dieses Repository:
   ```bash
   git remote add origin https://github.com/[DEIN-USERNAME]/[REPOSITORY-NAME].git
   git branch -M main
   git push -u origin main
   ```
3. Gehe zu **Settings** → **Pages**
4. Unter "Source" wähle **Deploy from a branch**
5. Wähle **main** Branch und **/ (root)** Ordner
6. Klicke **Save**

Die Seite ist nach wenigen Minuten unter `https://[DEIN-USERNAME].github.io/[REPOSITORY-NAME]/` verfügbar.

### Option 2: Mit GitHub CLI

```bash
# Repository erstellen und pushen
gh repo create SQL-Teilsprachen --public --source=. --remote=origin --push

# GitHub Pages aktivieren
gh repo edit --enable-pages --pages-branch=main --pages-path=/
```

## 🛠️ Lokale Entwicklung

Einfach die `index.html` im Browser öffnen oder einen lokalen Server starten:

```bash
# Mit Python
python3 -m http.server 8000

# Mit Node.js (npx)
npx serve
```

## 📁 Projektstruktur

```
SQL-Teilsprachen/
├── index.html    # Hauptanwendung (single-file)
└── README.md     # Diese Datei
```

## 📝 Lizenz

Für Unterrichtszwecke erstellt.
