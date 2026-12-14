# Vocab Arena – Englisch-Vokabeltrainer für Paul

Eine reine Browser-App ohne Server und ohne Build-Schritt, optimiert fürs iPad.

## Vokabeln
Vokabeln werden in der App unter **Einstellungen → Units → Unit hochladen** geladen und im Browser (localStorage) gespeichert. Eine Unit mit gleichem Namen wird ersetzt, der Lernstand bleibt erhalten.

Zum Hochladen braucht die Datei eines von zwei Formaten:

### JSON (`.json`)
Eine Liste von Vokabeln. Eine Datei darf mehrere Units enthalten. Beispiele liegen in [`units/`](units/).

```json
[
  { "unit": "Unit 3", "en": "to explore", "de": "erkunden, erforschen", "example": "Let's explore the castle." },
  { "unit": "Unit 3", "en": "castle", "de": "Burg, Schloss", "example": "", "alsoDe": "Festung" }
]
```

| Feld | Pflicht | Bedeutung |
|------|---------|-----------|
| `unit` | ja | Name der Unit, z. B. `Unit 3` |
| `en` | ja | Englisches Wort |
| `de` | ja | Deutsche Bedeutung(en) |
| `example` | nein | Englischer Beispielsatz mit dem Wort (für den Lückentext) |
| `alsoDe` | nein | Weitere deutsche Bedeutungen, die auch als richtig zählen |
| `alsoEn` | nein | Weitere englische Wörter, die auch als richtig zählen |

Auch eine Sicherungsdatei aus der App lässt sich hier hochladen. Dann werden nur ihre Units übernommen.

### Text/CSV (`.csv`, `.txt`, `.tsv`)
Eine Vokabel pro Zeile: `englisch;deutsch;Beispielsatz`. Statt `;` geht auch ein Tab, zum Beispiel beim Kopieren aus Excel. Der Beispielsatz ist optional. Eine Kopfzeile, die mit `en`, `englisch` oder `english` beginnt, wird übersprungen. Den Namen der Unit fragt die App beim Hochladen ab.

```
to explore;erkunden, erforschen;Let's explore the castle.
castle;Burg, Schloss
```

In diesem Format gibt es kein `alsoDe` und kein `alsoEn`. Ein `;` innerhalb eines Feldes geht nicht, dafür JSON verwenden.

### Schreibweise der Antworten
- Mehrere richtige Antworten trennst du mit `,` oder `;` (in Text/CSV nur mit `,`).
- Wortvarianten trennst du mit `/`, z. B. `Sänger/Sängerin`.
- Optionale Teile kommen in Klammern, z. B. `(to) go` oder `(nach Hause) fahren`.

## Funktionen
- Auswahl von Unit, Richtung (EN→DE / DE→EN), Spielmodus (Schreiben, Auswahl, Lückentext, Mix) und Anzahl der Fragen
- Tippfehler-Toleranz: Antworten, die „fast richtig“ sind, zählen als richtig und zeigen die richtige Schreibweise an
- Aussprache über die Sprachausgabe des iPads
- Wiederholsystem: Falsch beantwortete Wörter kommen öfter dran, dazu der Modus „Nur schwierige Wörter“
- XP, Level, Trophäen, Ränge, Abzeichen, Combo und Tages-Serie
- Auswertung mit Note (1–5), Fehlerliste und einem Button zum Üben der Fehler
- Alle Tests bleiben unter „Meine Tests“ gespeichert (lokal im Browser), mit Wiederholen-Funktion
- Karteikarten zum Lernen
- Sicherung exportieren und importieren (Einstellungen), inklusive der hochgeladenen Units

## Aufruf
https://mbirkenkamp.github.io/Vokabeltest/
