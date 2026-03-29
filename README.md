# Wizard Punktezähler

Eine einfache Web-App zum Erfassen und Berechnen der Punkte beim Kartenspiel **Wizard**.

---

## Funktionen

- **Spieleranzahl wählbar** (3–6 Spieler) mit individuellen Namen
- **Automatische Rundenberechnung** (60 Karten ÷ Spieleranzahl)
- **Ansage-Phase** mit Eingabe der Stiche pro Spieler
- **Auswertungs-Phase** mit Stich-Erfassung und automatischer Punkteberechnung
- **Sonderregel-Schalter**: Gesamtansagen dürfen nicht gleich der Rundenanzahl sein (der Geber ist eingeschränkt)
- **Zwischenstand** nach jeder Runde mit Rundenpunkten und Gesamtpunkten
- **Endauswertung** mit Podium und vollständiger Punkteübersicht
- Funktioniert **offline** – keine Internetverbindung nötig

---

## Punkteberechnung

| Ergebnis | Punkte |
|---|---|
| Ansage genau getroffen | `20 + (Ansage × 10)` |
| Ansage verfehlt | `−10 × |Ist − Soll|` |

**Beispiele:**
- 0 angesagt, 0 gemacht → **+20 Punkte**
- 3 angesagt, 3 gemacht → **+50 Punkte**
- 2 angesagt, 4 gemacht → **−20 Punkte**

---

## Sonderregel

Wenn die Sonderregel aktiviert ist, darf der **Geber** (letzter Bieter) keine Zahl ansagen, die die Summe aller Ansagen gleich der Rundenanzahl machen würde. Die App zeigt einen Hinweis, welche Zahl verboten ist, und verhindert die Eingabe bei Regelverstoß.

---

## Rundenanzahl

| Spieleranzahl | Runden |
|---|---|
| 3 Spieler | 20 Runden |
| 4 Spieler | 15 Runden |
| 5 Spieler | 12 Runden |
| 6 Spieler | 10 Runden |

---

## Installation & Verwendung

### Option 1 – Direkt im Browser öffnen

1. Die Datei `index.html` herunterladen
2. Doppelklick auf `index.html` → öffnet sich im Standard-Browser
3. Fertig – keine Installation nötig

### Option 2 – Als Web-App auf dem Smartphone speichern (iPhone/Android)

**iPhone (Safari):**
1. `index.html` auf einen Webserver hochladen (z. B. GitHub Pages, Netlify)
2. Die Seite in Safari öffnen
3. Unten auf das Teilen-Symbol tippen → **„Zum Home-Bildschirm"**
4. Die App erscheint als Icon auf dem Home-Bildschirm und läuft wie eine native App

**Android (Chrome):**
1. Seite in Chrome öffnen
2. Menü (drei Punkte) → **„Zum Startbildschirm hinzufügen"**

### Option 3 – Lokaler Webserver (empfohlen fürs Netzwerk)

Voraussetzung: Python ist installiert.

```bash
# Im Ordner mit index.html:
python3 -m http.server 8080
```

Dann im Browser öffnen: `http://localhost:8080`

Alle Geräte im selben WLAN können die App unter `http://<IP-des-Rechners>:8080` aufrufen.

### Option 4 – GitHub Pages (kostenlos hosten)

1. Repository auf GitHub erstellen (oder dieses verwenden)
2. In den Repository-**Settings** → **Pages** → Branch `main`, Ordner `/root` auswählen
3. Nach wenigen Minuten ist die App unter `https://<dein-nutzername>.github.io/<repo-name>/` erreichbar

---

## Spielablauf in der App

1. **Aufbau**: Spieleranzahl wählen, Namen eingeben, ggf. Sonderregel aktivieren → **Spiel starten**
2. **Ansage**: Jeder Spieler gibt seine Stichansage ein (Geber zuletzt). Bei aktiver Sonderregel wird der Geber auf gültige Werte hingewiesen.
3. **Auswertung**: Tatsächlich gemachte Stiche eintragen (Summe muss = Rundenanzahl sein)
4. **Ergebnis**: Punkte werden automatisch berechnet und der Zwischenstand angezeigt
5. Nach der letzten Runde erscheint das **Podium** mit dem Endergebnis

---

## Technische Details

- Reine HTML/CSS/JavaScript-Datei – **keine Abhängigkeiten**, kein Build-Schritt
- Funktioniert in allen modernen Browsern (Chrome, Firefox, Safari, Edge)
- Mobiloptimiertes, responsives Design
