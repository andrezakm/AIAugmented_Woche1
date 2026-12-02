---
name: prd-zitat-loop
description: Baut einen PRD und korrigiert ihn in einer Prüfschleife, bis alle Zitate darin wörtlich aus den Interviews stammen. Ein separater Prüf-Agent (Skill zitat-check) kontrolliert jede Runde, der Schreiber bessert nach. Verwenden, wenn der Nutzer einen PRD mit geprüften Zitaten will ("PRD mit Zitat-Loop", "bau den PRD und prüf die Zitate, bis alles stimmt").
---

# PRD mit Zitat-Loop

Zwei Rollen, sauber getrennt:

- **Schreiber** (du): baut den PRD und bessert ihn nach.
- **Prüfer** (ein eigener Agent): prüft die Zitate nach `.claude/skills/zitat-check/SKILL.md`. Er bekommt nur den Pfad zum PRD, nicht deine Begründungen. So prüft er, was dasteht, und nicht, was du gemeint hast.

Arbeite alle Schritte durch, ohne zwischendurch nachzufragen.

## Schritt 1 — PRD bereitstellen

- Wenn der Nutzer einen bestehenden PRD nennt: Kopiere ihn nach `output/[Originalname ohne .md]-geprueft.md` (aus `PRD-lead-validator-2026-08-31.md` wird `PRD-lead-validator-2026-08-31-geprueft.md`). Arbeite nur an der Kopie, das Original bleibt unverändert.
- Sonst: Prüfe, ob `output/interview-synthesis-*.md` existiert. Wenn nicht, führe zuerst `scripts/interview-analysis.md` aus. Schreibe dann den PRD nach `scripts/PRD-writer.md` und speichere ihn nach `output/PRD-[product-name]-geprueft-[YYYY-MM-DD].md`.

Die Dateien in `scripts/` änderst du nicht.

## Schritt 2 — Prüfen lassen

Starte einen neuen Agenten (Agent-Tool, allgemeiner Typ) mit diesem Auftrag:

> Arbeitsordner: `[absoluter Pfad dieses Kursordners]`. Lies dort `.claude/skills/zitat-check/SKILL.md` und führe die Prüfung genau so aus für den PRD `[Pfad]`. Ändere den PRD nicht und lies keine älteren Prüfberichte. Antworte mit Ergebnis, Anzahl geprüft, Anzahl beanstandet und dem Pfad zum Bericht.

Warte auf das Ergebnis.

## Schritt 3 — Entscheiden

- **BESTANDEN:** weiter zu Schritt 5.
- **NICHT BESTANDEN:** weiter zu Schritt 4.
- **Dritte Prüfung nicht bestanden:** Hör auf und weiter zu Schritt 5. Eine Runde ist eine Prüfung; mehr als drei gibt es nicht. Was dann noch offen ist, muss ein Mensch ansehen.

## Schritt 4 — Nachbessern

Lies den Prüfbericht. Für jede Beanstandung (hat sie mehrere Status, mach alle passenden Korrekturen):

- **abgewandelt / übersetzt:** Ersetze das Zitat durch den wörtlichen Originalsatz aus dem Interview. Wenn der Originalsatz die Aussage im PRD nicht mehr trägt, formuliere den PRD-Satz um. Biege nie das Zitat zurecht.
- **falsche Person:** Korrigiere die Zuordnung (Name und Rolle wie im Kopf des Interviews). Bau den Satz um, wenn er sonst nicht mehr passt.
- **nicht gefunden:** Suche in `input/` ein echtes Zitat, das dieselbe Aussage belegt. Gibt es keins, streiche das Zitat und mach aus dem Satz eine Aussage ohne Anführungszeichen, oder streiche die Behauptung, wenn sie ohne Beleg nicht hält.

Ändere nur die beanstandeten Stellen. „Hinweise“ aus dem Bericht änderst du nicht, du sammelst sie für Schritt 5. Speichere den PRD unter demselben Pfad. Dann zurück zu Schritt 2. Jede Prüfung ist eine neue Runde mit einem neuen Agenten.

## Schritt 5 — Abschluss

Hänge an den PRD einen Abschnitt an:

```
---

## Zitat-Prüfung

- Runden: [Anzahl]
- Ergebnis letzte Runde: [BESTANDEN / NICHT BESTANDEN]
- Prüfberichte: [Liste der Berichtsdateien]
- Offen: [nur wenn nicht bestanden: welche Zitate und warum]
- Hinweise des Prüfers: [falls vorhanden, z. B. falsch wiedergegebene Zahlen; nicht korrigiert]
```

Gib im Chat kurz aus: wie viele Runden, was in jeder Runde beanstandet und geändert wurde, und das Endergebnis.
