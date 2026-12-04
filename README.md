# Lernkompass Reflexion

Mobiles Reflexionstool für selbstreguliertes Lernen. Lernende planen eine Lernsession, lernen (außerhalb der App) und blicken danach zurück.

## Ablauf

1. **Wie lernst du normalerweise?** – wird gespeichert und beim nächsten Mal vorausgefüllt
2. **Lernziel** formulieren (Thema + Ziel der Session)
3. **Vier Lernstrategien** als Wischkarten: Elaboration, Organisation, Monitoring, Regulation
4. **Erste Antwort erneut anzeigen** – welche Strategien stecken schon drin?
5. **Nachdenken & planen** – Strategien bewusst auswählen, optionale Notizen (Wenn-dann-Pläne)
6. **Lernen** – App kann geschlossen werden, der Plan bleibt gespeichert
7. **Rückblick** – Hat's geklappt? Wie war's? Was hat geholfen? Was nächstes Mal anders?

## Technik

- Reines HTML/CSS/JavaScript in einer Datei (`index.html`), kein Build-Schritt
- Daten liegen per `localStorage` nur im Browser des jeweiligen Geräts (kein Server, kein Login)
- Installierbar als Web-App (PWA) mit Offline-Cache (`manifest.webmanifest`, `sw.js`)

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | Die komplette App |
| `manifest.webmanifest` | Name, Farben, Icons für „Zum Startbildschirm hinzufügen“ |
| `sw.js` | Service Worker: App funktioniert auch offline |
| `icon.svg`, `icon-192.png`, `icon-512.png` | App-Icons |

## Lokal starten

Einfach `index.html` im Browser öffnen. Für den Service Worker braucht es einen lokalen Server, z. B.:

```bash
npx serve .
# oder
python3 -m http.server 8000
```

## Veröffentlichen mit GitHub Pages

1. Dateien ins Repository pushen
2. Auf GitHub: **Settings → Pages → Build and deployment**
3. Source: **Deploy from a branch**, Branch: `main`, Ordner: `/ (root)` → **Save**
4. Nach ca. 1 Minute ist die App unter `https://<benutzername>.github.io/<repo-name>/` erreichbar

Auf dem Handy die URL öffnen und über das Teilen- bzw. Browser-Menü **„Zum Home-Bildschirm“** wählen.

## Updates

Nach Änderungen in `sw.js` die Konstante `VERSION` hochzählen (z. B. `lernkompass-v2`), damit installierte Geräte die neue Fassung laden.

## Daten & Datenschutz

Alle Eingaben bleiben auf dem Gerät. Über „Als JSON kopieren“ auf der Startseite lassen sich die eigenen Daten exportieren (z. B. für eine freiwillige Auswertung). Browserdaten löschen oder „Alles löschen“ entfernt sie vollständig.
