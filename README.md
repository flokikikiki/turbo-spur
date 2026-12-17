# Turbo-Spur

Ein Arcade-Autorennen von oben für Jugendliche (11–14 Jahre), als installierbare Web-App.
Man weicht auf einer vierspurigen Straße dem Verkehr aus, sammelt Münzen, zündet Nitro und
schaltet in der Garage neue Autos frei.

## Spielen

- **Lenken:** blaue Tasten gedrückt halten, mit dem Finger über die Straße ziehen, oder Pfeiltasten / A und D
- **Nitro:** Nitro-Taste, Leertaste oder ↑
- **Pause:** P oder Esc

## Als App installieren

- **Android / Chrome / Edge:** Seite öffnen, dann „App installieren“ (Taste im Spiel oder Browser-Menü)
- **iPhone / iPad:** in Safari öffnen, Teilen-Symbol → „Zum Home-Bildschirm“

Nach dem ersten Öffnen läuft das Spiel auch ohne Internet.

## Aufbau

| Datei | Zweck |
| --- | --- |
| `index.html` | Das ganze Spiel (HTML, CSS, JavaScript, Canvas) |
| `manifest.webmanifest` | Name, Icons und Darstellung der App |
| `sw.js` | Service Worker für den Offline-Betrieb |
| `icons/` | App-Icons (Quelle: `icon.svg`) |
| `fonts/` | Schriften Russo One und Inter (SIL Open Font License) |

**Nach einer Änderung am Spiel** in `sw.js` die Versionsnummer in `CACHE` erhöhen
(z. B. `turbo-spur-v2`), damit installierte Apps das Update sicher bekommen.

## Lokal testen

```bash
python3 -m http.server 8000
# dann http://localhost:8000 öffnen
```

## Veröffentlichen

Über GitHub Pages: Repository → Settings → Pages → Source „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.
