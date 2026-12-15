# Synthwave 1 Labor – ACID RAIN

Experimentier-Tool aus dem Kurs **Audio-visuelle Gestaltung** (HfG Schwäbisch Gmünd).

Der Song *ACID RAIN* wurde in Tonspuren zerlegt. Dieses Labor zeigt die Spur **Synthwave 1** als Störbalken wie auf einem alten Röhrenfernseher: Der Balken erscheint nur, solange die Spur zu hören ist, und sitzt umso höher im Bild, je höher der Ton ist. Timing und Tonhöhen stammen aus unserer Analyse (0:00 bis 1:10).

## Benutzen

- **Abspielen** startet den Song, die Regler verändern den Balken live.
- **Varianten**: V1 Weißer Balken, V2 Rauschbalken, V3 Kastig. Eigene Einstellungen lassen sich unter einem Namen merken (bleiben im Browser gespeichert).
- **Aufnehmen** nimmt die Vorschau mit Ton als Video auf (Chrome und Safari meist MP4, Firefox WebM).
- **Leertaste** = Abspielen/Pause, Klick in die Timeline = springen.

## Lokal öffnen

Wegen der Audio-Datei am besten über einen kleinen Server statt per Doppelklick:

```
python3 -m http.server
```

dann http://localhost:8000 öffnen.

## Online stellen (GitHub Pages)

Repository → Settings → Pages → Branch `main`, Ordner `/ (root)` → Save. Nach ein bis zwei Minuten ist das Labor unter `https://<name>.github.io/<repo>/` erreichbar.

## Dateien

- `index.html` – das komplette Labor (HTML, CSS, JavaScript in einer Datei)
- `02_ACID_RAIN.mp3` – der Song. Fehlt die Datei, zeigt die Seite ein Feld, über das man die MP3 selbst laden kann.
