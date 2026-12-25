# Kassenbuch

WebApp für ein Kassenbuch mit mehreren Bankkonten (CSV-Import) und einer Handkasse.
Alles steckt in `index.html`: keine Installation, kein Server.

## Nutzung

1. Mit **+ Konto** jedes Bankkonto anlegen und den Anfangsbestand eintragen.
2. CSV aus dem Online-Banking importieren, Spalten und Vorzeichen in der Vorschau prüfen.
3. Barbuchungen in der Handkasse erfassen, Abhebungen mit **→ Kasse** übernehmen.
4. Nach Jahr oder Monat filtern, als CSV oder Druckansicht speichern.

## Daten und Sicherheit

- Die Daten liegen nur im `localStorage` des Browsers. Regelmäßig **Sicherung speichern**.
- Alle Seiten unter derselben Adresse `NAME.github.io` teilen sich diesen Speicher.
- Niemals CSV-Auszüge oder Sicherungsdateien ins Repository hochladen.

## Hinweis

Nicht GoBD-konform: Buchungen können geändert und gelöscht werden.

## Veröffentlichen mit GitHub Pages

1. Repository anlegen und `index.html` sowie `README.md` hochladen.
2. **Settings → Pages** öffnen.
3. Bei **Source** "Deploy from a branch" wählen, Branch `main`, Ordner `/ (root)`, dann **Save**.
4. Nach wenigen Minuten läuft die App unter `https://NAME.github.io/REPOSITORY/`.
