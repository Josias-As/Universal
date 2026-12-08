# Vorlage: Übergabedatei (Bau-Chat → Einsetz-Chat bzw. → anderer Chat)

Bewährt in Tischbuchung und Rundgang (`tischbuchung-app/arbeit/2026-10-20_Konzept_Zwei_Chats/KONZEPT_Bau_und_Einsetz_Chat.md`). **Wer sie liest, muss nichts mehr entscheiden.** Ablage im Projekt-Repo, z. B. `pakete/PAKET_<nr>_<thema>.md` oder `arbeit/<datum>_<thema>/UEBERGABE_<thema>.md`, dazu eine Nachricht im Board mit dem Pfad.

```markdown
# Paket <Nr> – <Thema> (<App>)

| Kopf | |
|---|---|
| Von / an | <Chat-ID Bau> → <Rolle/Chat-ID Einsetzen> |
| Grundlage | Export <Datei> vom <Datum Uhrzeit> |
| Erzeugt mit | <Skript + Aufruf> |
| Prüfstatus | maschinell ✅/❌ · unabhängig ✅/❌ (Bericht: <Pfad>) · in Studio getestet ✅/❌ |
| Kennzeichnung | belegt / gemessen / geschlussfolgert / UNSICHER |

## Voraussetzung
Jeder Block ersetzt die ganze Property. Wurde nach dem Export etwas gespeichert: erst neu exportieren.

## Kurzfassung
Was, warum, Umfang (Properties, neue Steuerelemente, Abfragen mehr/weniger), Risiko, Zeitpunkt.

## Einfügen (Reihenfolge)
1. Sicherung/Version notieren.
2. Neue Spalten/Listen (Datenquelle aktualisieren, Studio neu laden).
3. Schritte <Nr.1> …

## Schritt <Nr.1> – <Steuerelement>.<Property>
Ort: <Pfad> · ganze Property ersetzen | neu setzen
Diff gegen den Export:
~~~diff
- alt
+ neu
~~~
Vollständiger Block (deutsche Formelleiste):
~~~
…
~~~
Test: …
Rückweg: …

## Testbogen (Zeitachse, getrennte Testdaten, Testmodus mit Ende)
| Nr | Schritt | Erwartung | ✅ |

## Rückweg gesamt

## UNSICHER (offene Annahmen mit Prüftest)

## Unabhängige Prüfung (Befunde und was daraus wurde, oder „nicht unabhängig geprüft“)

## Anhang A: Originale aller geänderten Properties
## Anhang B: Ausgabe der maschinellen Prüfung
```

Rückmeldung des Einsetz-Chats (strukturiert, ins Board an den Bau-Chat):
`Schritt 3.2 eingefügt: App-Prüfung meldet an DropColumns „Erwarteter Name des Bezeichners“. 3.2 ist zurückgenommen. Bitte neu erzeugen und prüfen, ob dieselbe Schreibweise noch an anderen Stellen steckt.`
