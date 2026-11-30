# Latein-Vokabeln hören

Der Wortschatz von Lateinlektionen zum Anhören: lateinisches Wort mit Stammformen, dann die deutsche Bedeutung.
Die Liste läuft beim Hören mit.

**App:** https://luperttrading-lab.github.io/vokabeln/ – auf dem iPhone über „Teilen → Zum Home-Bildschirm“ ablegen.

- Wort antippen springt dorthin; Tempo 0,8 bis 1,5; Denkpause an oder aus; alle, zwei oder drei Bedeutungen;
  „Verdecken“ zum Selbstabfragen. Nach dem ersten Hören läuft die App auch ohne Netz.
- Startseite mit Lektionsauswahl; Stand: Lektion 9 (59 Wörter), 13 (59) und 18 (54). Stimme: Helmut Stieglbauer
  (ElevenLabs, KI-Stimme), Latein in deutscher Schulaussprache.
- Die Versionsnummer oben rechts antippen prüft auf Updates.

## Aufbau

| Datei | Inhalt |
|---|---|
| `index.html` | die ganze App: Lektionsauswahl, Spieler, Wortlisten, Zeitmarken und `APP_VERSION` |
| `lektion09/`, `lektion13/`, `lektion18/` | je sechs Tonspuren (alle, 2 oder 3 Bedeutungen, je mit und ohne Denkpause) |
| `sw.js` | Service Worker „Netz zuerst“, damit Updates ankommen und die App offline läuft |
| `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png` | Name und Symbol der App |

Der Inhalt wird **gebaut, nicht von Hand geändert**: Wortliste, Aufnahmen und Bauanleitung liegen im privaten Repo
`fragen-allgemein`, Ordner `latein/` (`spuren.sh`, `seite.py`, `app.py`). Bei jeder Änderung dort `VERSION` in `app.py`
um eins hochzählen (2.1 → 2.2 → 2.3), neu bauen und den Ordner hierher kopieren.
