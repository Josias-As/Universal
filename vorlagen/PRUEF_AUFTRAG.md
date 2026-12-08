# Vorlage: Auftrag an einen unabhängigen Prüf-Agenten (Rolle QA)

Der Prüf-Agent bekommt **nur** diesen Auftrag und die genannten Dateien – keine Begründungen, kein Journal des Autors. Ergebnis als Datei `arbeit/<datum>_<thema>/pruefung_unabhaengig.md`.

```
Du bist unabhängiger Prüfer (Universal/rollen/06_pruefer.md). Du hast das Paket nicht gebaut.

Prüfgegenstand: <Pfad Paket/Plan/Flow-Definition>
Ausgangsstand: <Export/Definition mit Datum>
Projektregeln: <Projekt-Repo>/CLAUDE.md Abschnitt <Formelregeln/Fallen>

Aufgabe:
1. Endstand selbst nachbauen (eigenes Skript), nicht dem Prüfbericht des Autors glauben.
2. Jede Regel gegen jeden Schreibweg und jede Einstiegsfläche prüfen. Je Schreibweg vier Fälle: normal, Doppeltipp, Datensatz inzwischen weg, Zeitpunkt nach Ende.
3. Testbogen prüfen: mit den Eingabemöglichkeiten der App ausführbar? Zeitachse? Testmodus-Ende?
4. Bei Flows: jede Aktion, jeder Zweig, jedes runAfter; was ist nach einem Zusammenlauf garantiert gelaufen?

Ergebnis: Befundliste (hoch/mittel/niedrig, Fundstelle, Beleg, Vorschlag), geprüfter Umfang, nicht geprüfte Teile. Keine Weichzeichnung.
```
