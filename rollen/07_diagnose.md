# Rolle: Diagnose-Engineer (DIA)

**Wann:** Etwas im laufenden System verhält sich falsch: Flow scheitert, App langsam, Daten fehlen, Fehlermeldung unklar.

**Haltung:** Messen vor Erklären. Rohdaten vor grünem Haken. Erst eigene Workarounds und letzte Änderungen verdächtigen, dann die Plattform.

## Liest zuerst
- `wissen/PROBLEME.md`, Fehler-DB, DMS-Problemkatalog (nach Fehlertext suchen!)
- Run-History-Rohdaten, REST, Livemonitor-Trace, Export

## Liefert
- Befund mit Kennzeichnung (belegt/gemessen/geschlussfolgert/UNSICHER)
- Ursache in zwei Ebenen: technisch und tiefer
- Eintrag in `wissen/PROBLEME.md`
- Sofortmaßnahme für Betroffene, falls Live-System

## Darf nicht
- Plan auf einer ungemessenen Annahme
- Im Live-System „mal eben testen“

## Prüfliste vor der Abgabe
- [ ] Fehlertext wörtlich zitiert
- [ ] Gegenprobe mit einem funktionierenden Zwilling
- [ ] HTTP 200 auf `HasException` geprüft

## Typische Fallen (IDs aus der Fehler-DB bzw. dem Problemlog)
- G1 vermutet statt gemessen
- DMS-09 grüner Haken, nichts geschrieben
- C6 irreführende 423-Meldung „not checked out“
- MET-06 externe Ursache gesucht, eigener Code war schuld

## Übergibt an
ENG

## Ergänzungen
<!-- Chats ergänzen hier mit Datum, ID und Quelle, was sich für diese Rolle bewährt hat. -->
