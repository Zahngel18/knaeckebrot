# 🎲 Mini-Games

Kleine Online-Spiele für die Runde am Tisch – jeder spielt auf dem eigenen Handy, verbunden über einen Raum-Code oder einen geteilten Link. Kein Server, kein Login: jedes Spiel ist eine statische Seite auf GitHub Pages.

**Startseite mit allen Spielen:** https://zahngel18.github.io/knaeckebrot/ – zum Teilen gibt es dort „Link teilen" und einen QR-Code.

| Spiel | Link | Ordner |
|---|---|---|
| 🍞 **Knäckebrot** (Shithead) – 2 bis 12 Spieler | https://zahngel18.github.io/knaeckebrot/knaeckebrot/ | `knaeckebrot/` |
| 😈 **Niveaulimbo** – Lückentext-Partyspiel mit schwarzem Humor, ab 3 Spielern | https://zahngel18.github.io/knaeckebrot/niveaulimbo/ | `niveaulimbo/` |
| ❌⭕ **Tic Tac Tschüss** – Tic Tac Toe, bei dem dein ältestes Zeichen verschwindet | https://zahngel18.github.io/knaeckebrot/tictactschuess/ | `tictactschuess/` |

Alte Knäckebrot-Links mit Parametern (z. B. die VAMOS-Einbettung `?vamos=1&name=…&uid=…`) leitet die Startseite automatisch ins Spiel weiter.

## Knäckebrot

- Einer tippt „Neues Spiel starten" und teilt den 5-stelligen Code
- Die anderen geben den Code ein und treten bei
- Tutorial über den ❓-Button, Joker-Option in der Lobby
- **8 = aussetzen:** Jede 8 überspringt einen Mitspieler, zwei 8er zwei. Sind alle anderen übersprungen (z. B. zu zweit), ist man nochmal dran
- **Nachwerfen:** Wer gelegt hat, darf gleiche Karten hinterherwerfen, solange der nächste Spieler noch nichts gemacht hat – auch frisch nachgezogene. Passende Karten leuchten blau
- **Umdrehen:** Wer gelegt hat und nur noch verdeckte Karten besitzt, darf sofort eine davon aussuchen und umdrehen. Passt sie, kann er sie nachwerfen; sonst bleibt sie offen und ist sein nächster Zug
- Auf dem Stapel liegt der letzte Zug aufgefächert vorne, die Karten davor schauen dunkler heraus. Eine 3 ist durchsichtig, die Karte, die zählt, hat dann einen goldenen Rand

## Niveaulimbo

- Einer macht eine Runde auf und teilt den Link (AirDrop, WhatsApp) oder zeigt den QR-Code – wer den Link öffnet, sitzt direkt am Tisch
- Jede Runde ist jemand Boss, liest die Frage vor und krönt die beste (schlimmste) Antwortkarte
- In der Lobby: Punkte zum Sieg, „Kollege Zufall" als blinder Mitspieler, eigene Karten für Insider, das „Abgrund-Paket" mit den wirklich finsteren Karten und „Persönlich werden" – Karten mit den Namen der Mitspieler
- Karten stehen in `niveaulimbo/karten.js` und lassen sich dort einfach ergänzen
- **Teaser-Animationen:** Persönliche Karten haben in `karten.js` ein eigenes Animations-Kürzel, alle anderen bekommen es über Stichwörter (`NL_FXR`). Das Aussehen steht als `.tz-…` im CSS

## Tic Tac Tschüss

- Jeder hat höchstens drei Zeichen auf dem Feld – setzt du dein viertes, verschwindet dein ältestes (es wird vorher blass und winkt 👋). Remis nur bei dreifacher Stellungswiederholung
- Online-Raum per Link/QR: immer zwei spielen, der Rest schaut zu – wer gewinnt, bleibt drin, der Herausforderer fängt an
- Auf einem Handy: zu zweit oder gegen den Bot (Leicht, Mittel, Profi). Der Profi-Bot rechnet das Spiel komplett durch (~128.000 Stellungen) und spielt perfekt
- Fun Fact aus der Analyse: Wer anfängt, kann den Sieg erzwingen – mit dem ersten Zug in die Mitte einer Seite

## Neues Spiel hinzufügen

Eigener Ordner mit einer `index.html`, gemeinsame Bibliotheken und Schriften liegen in `vendor/`. Auf der Startseite (`index.html` im Hauptordner) eine Kachel ergänzen und im Spiel einen Link `../` „← Alle Spiele" einbauen. Alles auf `main` wird automatisch nach GitHub Pages veröffentlicht.
