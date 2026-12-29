# GitHub Lab — Repository Control Room

Ein kleines, responsives Dashboard zum Entdecken von GitHub: Issues, Pull Requests, Actions, Releases und der typische Weg vom Branch bis zum Merge.

## Direkt ausprobieren

Öffne [`index.html`](index.html) oder veröffentliche das Repository mit GitHub Pages. Das Dashboard startet mit klar gekennzeichneten Demo-Daten. Gib oben ein öffentliches Repository als `owner/name` ein und wähle **Live laden**, um echte Repository-Daten einzusehen.

Live-Modus nutzt ausschließlich lesende, öffentliche GitHub-API-Aufrufe. Es werden keine Anmeldung oder Tokens benötigt und keine Änderungen an GitHub vorgenommen. Private Repositories sind daher nicht sichtbar; außerdem gilt das öffentliche API-Ratenlimit.

In der Demo kannst du unter **Issues** ein Issue hinzufügen. Das ändert nur den lokalen Browserzustand. Im Live-Modus führt die Schaltfläche zum Issue-Formular auf GitHub.

## Mit GitHub Pages veröffentlichen

1. Öffne **Settings → Pages** in diesem Repository.
2. Wähle bei **Build and deployment → Source** die Option **GitHub Actions**.
3. Der Workflow in `.github/workflows/pages.yml` veröffentlicht `index.html` automatisch nach einem Push auf `main`.
4. Die Website findest du anschließend unter `https://alexanderovsjannikov-star.github.io/test/`.

Es gibt keine Build-Schritte oder externen Abhängigkeiten: Das Dashboard besteht aus einer statischen HTML-Datei mit CSS und JavaScript.
