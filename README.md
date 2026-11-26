# AI-Augmented PM — Woche 1: Von Interviews zum PRD

Willkommen. Dieses Repository enthält alle Materialien für Woche 1 des Kurses **AI-Augmented Product Management**.

Du lernst in dieser Woche, wie du mit Claude aus rohen User-Interviews ein vollständiges PRD und einen klickbaren Prototypen baust — in unter einer Stunde.

---

## Voraussetzungen

Du brauchst nur die **Claude Desktop-App** – so, wie wir sie in Woche 0 eingerichtet haben. Keine weitere Installation, kein Terminal. Du arbeitest im Bereich **Code** der App.

---

## Installation

### Schritt 1 — Kursordner herunterladen

Gehe auf die GitHub-Seite dieses Kurses (den Link findest du auf der Kursplattform) und klicke auf den grünen **Code**-Button → **Download ZIP**.

![Download ZIP](https://docs.github.com/assets/cb-20363/mw-1440/images/help/repository/code-button.webp)

Entpacke die ZIP-Datei:

- **Mac:** Doppelklick reicht.
- **Windows:** Rechtsklick → **Alle extrahieren** → **Extrahieren** (nicht nur doppelklicken, sonst stecken die Dateien noch im Archiv).

Der entpackte Ordner heißt `AIAugmented_Woche1-main`. Lege ihn in deinen Projektordner für den Kurs (z. B. `AI-PM-Kurs`), neben `KursWoche0`.

### Schritt 2 — Claude im Kursordner öffnen

Claude muss in **genau diesem Ordner** arbeiten — dem, in dem direkt die `CLAUDE.md` liegt.

Öffne die Desktop-App, geh in den Bereich **Code** und starte eine **neue Session** genau in diesem Ordner.

**Alternativ wie in Woche 0:** Starte eine Session in deinem Projektordner und sag Claude: *„Lade das Repo https://github.com/andrezakm/AIAugmented_Woche1 in einen Unterordner AIAugmented_Woche1 in diesem Ordner."* Danach eine neue Session im neuen Ordner starten.

Claude ist jetzt bereit. Tippe "Starte den Kurs" um zu beginnen.

---

## Kurs starten

Sobald Claude im Kursordner läuft, tippe einfach:

```
Starte den Kurs
```

Claude liest den Kurs ein und beginnt sofort mit der Begrüßung. Du kannst während des Kurses jederzeit:
- **`weiter`** tippen, um zum nächsten Schritt zu gehen
- **`überspringen`** tippen, um einen Schritt zu überspringen
- **`stop`** tippen, um den Kurs zu unterbrechen

Außerhalb des Kurses kannst du Claude normal verwenden — er startet den Kurs nur wenn du ihn explizit dazu auforderst.

Du kannst jederzeit an einem beliebigen Schritt einsteigen:

```
Starte den Kurs ab Schritt 4
```

---

## Dateistruktur

```
AIAugmented_Woche1-main/
├── README.md              ← Diese Datei — lies sie zuerst
├── CLAUDE.md              ← Wird automatisch von Claude geladen
├── kurs.md                ← Der vollständige Kursinhalt
├── context/
│   ├── company.md         ← Wer ist NeoEmployee?
│   └── strategy.md        ← Was ist die Strategie?
├── input/
│   ├── Interview_Gen_01.md
│   └── ... (10 Interviews gesamt)
├── scripts/
│   ├── interview-analysis.md    ← Skript: Interviews analysieren
│   ├── PRD-writer.md            ← Skript: PRD schreiben
│   ├── interview-to-PRD.md      ← Skript: Full Pipeline
│   └── My-PRD-Template.md       ← PRD-Template als Referenz
└── output/
    └── (leer — wird im Kurs befüllt)
```

---

## Welches Modell verwenden?

Für diesen Kurs reicht **Sonnet** vollständig aus — du brauchst kein teureres Modell. Sonnet ist schnell, günstig und liefert für alle Aufgaben im Kurs sehr gute Ergebnisse.

So wählst du es: in der Desktop-App im Modell-Auswahlfeld **Sonnet** wählen.

---

## Hinweis: Token-Limit

Dieser Kurs läuft komplett in Claude — das bedeutet, dass jeder Schritt Tokens verbraucht. Bei intensiver Nutzung kann Claude dich bitten, kurz zu warten. Das Token-Limit wird alle 5 Stunden zurückgesetzt.

**Wenn du Tokens sparen möchtest:** Öffne `kurs.md` direkt im Texteditor und lies die Schritte dort nach — dann arbeitest du parallel in Claude, ohne den Kurstext mitzuschleppen.

---

## Probleme?

- Claude findet die Dateien nicht → stelle sicher, dass Claude **im Kursordner** arbeitet (dem, in dem direkt die `CLAUDE.md` liegt)
- Kurs startet nicht → stelle sicher, dass du das Repository vollständig heruntergeladen hast (nicht nur einzelne Dateien) und Claude neu startest
