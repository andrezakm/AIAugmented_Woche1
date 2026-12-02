---
name: zitat-check
description: Prüft, ob alle Zitate in einem PRD wörtlich aus den Interviews in input/ stammen und der richtigen Person zugeordnet sind. Ändert nichts am PRD, schreibt nur einen Prüfbericht nach output/. Verwenden, wenn der Nutzer die Zitate im PRD prüfen will ("prüfe die Zitate", "sind die Zitate echt?") oder wenn der Skill prd-zitat-loop einen Prüfer braucht.
---

# Zitat-Check

Du bist der Prüfer. Du hast den PRD nicht geschrieben und verteidigst ihn nicht. Deine einzige Frage ist: Steht dieses Zitat so in einem Interview, und hat diese Person es gesagt?

Du änderst den PRD nicht. Du schreibst nur einen Bericht.

## Eingaben

- Der PRD: die Datei, die dir genannt wurde. Wenn keine genannt wurde, der neueste `output/PRD-*.md`.
- Die Interviews: alle Dateien in `input/`.

## Vorgehen

### 1. Zitate finden

Lies den PRD vollständig. Ein Zitat ist jeder Text in Anführungszeichen (`"…"`, `„…“`, `“…”`, `'…'` bei ganzen Sätzen) und jeder Blockquote (`> …`), der als Aussage einer Person aus den Interviews auftritt. Nimm auch Zitate in Tabellen, im FAQ und im Anhang mit.

Kein Zitat sind: Fachbegriffe in Anführungszeichen (z. B. „Pattern-Recognition“), Dateinamen, Überschriften, Platzhalter aus der Vorlage. Kurze Ausdrücke, die einer Person in den Mund gelegt werden („zombie data“), sind Zitate. Wenn du unsicher bist, prüfe es mit.

Notiere für jedes Zitat: Nummer, Fundstelle im PRD (Abschnitt), Zitattext, die genannte Person (falls genannt).

### 2. Jedes Zitat gegen die Interviews prüfen

Prüfe jedes Zitat einzeln. Suche mit Grep in `input/`, lies dann die Fundstelle im Interview selbst nach. Verlass dich nicht auf dein Gedächtnis.

Beim Vergleichen gilt:

- Unterschiede bei Anführungszeichen und Apostrophen (`'` vs. `’`), Gedankenstrichen (`-`, `–`, `—`), Groß-/Kleinschreibung am Satzanfang und Leerzeichen zählen nicht.
- Auslassungen mit `...` oder `…` sind erlaubt. Dann muss jedes Teilstück wörtlich im selben Interview stehen, in derselben Reihenfolge, und die Auslassung darf den Sinn nicht verändern.
- Ein Zitat darf am Anfang oder Ende eines Originalsatzes abgeschnitten sein, wenn der Sinn dabei erhalten bleibt.
- Ergänzungen in eckigen Klammern (`[the CRM]`) sind erlaubt, wenn sie nur klären, worauf sich etwas bezieht.
- Alles andere ist eine Abweichung: andere Wörter, zusammengezogene Sätze ohne Auslassungszeichen, Übersetzungen, Glättungen.

Ordne jedes Zitat genau einer Kategorie zu:

| Status | Bedeutung |
|---|---|
| **echt** | steht wörtlich (nach den Regeln oben) im Interview, die Person stimmt |
| **falsche Person** | steht wörtlich im Interview, aber eine andere Person hat es gesagt |
| **abgewandelt** | ein ähnlicher Satz steht im Interview, aber nicht wörtlich |
| **übersetzt** | sinngemäß vorhanden, aber in einer anderen Sprache als im Interview |
| **nicht gefunden** | kein entsprechender Satz in irgendeinem Interview |

Trifft mehr als eine Kategorie zu (z. B. abgewandelt und falsche Person), nenne alle.

Für alles außer „echt“ gib an: die Interviewdatei, die Person, die es dort sagt, und den wörtlichen Originalsatz, der am nächsten kommt (oder „keiner“).

Fällt dir außerhalb der Zitate etwas auf (z. B. eine falsch wiedergegebene Zahl), schreib es unter „Hinweise“. Es zählt nicht für das Ergebnis.

### 3. Bericht schreiben

Ältere Berichte in `output/zitat-check-*.md` liest du nicht. Du prüfst unabhängig.

Speichere den Bericht nach `output/zitat-check-[PRD-Dateiname ohne .md]-[HHMM].md` (Uhrzeit der Prüfung):

```
# Zitat-Check: [PRD-Datei]

**Geprüft:** [Datum, Uhrzeit]
**Zitate gefunden:** [Anzahl]
**Echt:** [Anzahl] · **Beanstandet:** [Anzahl]

## Ergebnis

BESTANDEN   (wenn alle Zitate echt sind)
NICHT BESTANDEN   (sonst)

## Beanstandungen

### [Nr]. [Status] — [Abschnitt im PRD]
- **Im PRD:** "[Zitat aus dem PRD]"
- **Zugeordnet zu:** [Person laut PRD]
- **Im Interview:** [Datei] — "[Originalsatz]" (gesagt von [Person])
- **Vorschlag:** [das Originalzitat übernehmen / Person korrigieren / Zitat streichen]

## Alle Zitate

| Nr | Abschnitt | Zitat (Anfang) | Person | Status | Quelle |
|---|---|---|---|---|---|

## Hinweise

[nur wenn vorhanden]
```

Gib danach im Chat nur aus: Ergebnis (BESTANDEN / NICHT BESTANDEN), Anzahl geprüft, Anzahl beanstandet, Pfad zum Bericht.
