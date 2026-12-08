# Stratego · Feldlager

Stratego im Browser: gegen eine menschlich wirkende KI mit 100 Stufen, mit Tutorial und Online-Mehrspieler.
Alles steckt in **einer Datei: `index.html`** – kein Server, keine Kosten.

## Spielen

**https://harryer46.github.io/Strageto/**

Privates Duell: Im Reiter **Mehrspieler** auf „Neuen Raum erstellen“ tippen und den Einladungslink
(z. B. `https://harryer46.github.io/Strageto/?room=WOLF7`) an den Gegner schicken.

## Auf GitHub Pages veröffentlichen

1. github.com → **+ → New repository**, Name `Strageto`, **Public**, **Create repository**.
2. „uploading an existing file“ → `index.html` und diese `README.md` hineinziehen → **Commit changes**.
3. **Settings → Pages** → Source: *Deploy from a branch*, Branch **main**, Ordner **/ (root)** → **Save**.
4. Nach 1–2 Minuten läuft das Spiel unter `https://harryer46.github.io/Strageto/`.

## Wie der Mehrspieler funktioniert

- Die beiden Spieler verbinden sich **direkt** (WebRTC über Trystero); zum Finden dienen öffentliche Nostr-Relays.
- Klappt keine Direktverbindung (Schul-/Firmennetz, manche Mobilfunknetze), läuft der Verkehr über den
  **Metered-TURN-Server** (Zugangsdaten stehen oben im Skript unter `TURN_CONFIG`).
- Datenmenge: Ein Zug sind ca. 150 Byte, eine ganze Partie meist unter 100 KB – auch über TURN.
- **Fair Play ohne Server:** Jeder Spieler kennt nur seine eigene Aufstellung. Beim Start wird ein Hash der
  Aufstellung ausgetauscht, am Ende werden beide Aufstellungen offengelegt und gegen alle Kampfangaben geprüft.
  Schummeln wird so am Spielende angezeigt.
- Beide Spieler brauchen dieselbe Version der Datei.
