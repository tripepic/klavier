# Klavier-Visualizer

Fallende Noten, virtuelle Hände mit automatischem Fingersatz, Lernmodus, Notenblatt und Live-Anbindung für das Roland FP-30X (Web MIDI). Alles läuft im Browser; Aufnahmen und Fortschritt bleiben auf deinem Gerät.

**Benutzen:** Seite in Chrome oder Edge öffnen, Klavier per USB-Kabel (Anschluss „USB Computer“) verbinden, im Bereich Live auf „Verbinden“ tippen und MIDI erlauben. Probleme? Dort auf „Prüfen“ tippen.

**Installieren:** In Chrome oder Edge in der Adresszeile auf „Installieren“ klicken. Danach läuft die App auch offline.

## Aufbau

Eine einzelne `index.html` (ca. 1,8 MB) mit allem Nötigen, dazu `manifest.json`, `sw.js` (Offline-Cache) und Icons. Kein Build auf GitHub nötig: Pages liefert die Dateien direkt aus.

## Veröffentlichen mit GitHub Pages

Settings → Pages → Branch `main`, Ordner `/ (root)`. Die Seite ist danach unter `https://<name>.github.io/<repository>/` erreichbar.

## Lizenzen von Bestandteilen

- VexFlow 4.2.5 (MIT), Notenblatt-Darstellung
- Optionale Instrumente laden bei Bedarf aus den FluidR3-GM-Soundfonts von `midi-js-soundfonts` (Lizenz des Soundfonts: MIT)
- Schriften Sora und Cinzel (SIL Open Font License) über Google Fonts, mit System-Fallback
