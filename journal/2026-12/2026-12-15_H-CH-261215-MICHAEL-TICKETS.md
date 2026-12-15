# Journal 2026-12-15 · H-CH-261215-MICHAEL-TICKETS

| Feld | Wert |
|---|---|
| Chat-ID | `H-CH-261215-MICHAEL-TICKETS` |
| Konto / Art | H / CH |
| Projekt(e) | IMS+/DMS |
| Rolle(n) | Consultant |
| Repos | Universal ✅ push · Rundgang ✅ push · Tischbuchung ✅ push · Reklas ✅ push · IMS ✅ push |
| Ausgangsstand | STATUS dms vom 08.12., Lizenzstand 11.12. (Projekt-Doc), Befund alte Läufe 15.12. |
| Ziel der Sitzung | Vier Tickets an Michael (Umsetzung NHN) fertig formulieren |

## Ergebnis in drei Zeilen
1. Vier Tickets + Teams-Begleitnachricht: `IMS-werkzeuge/tickets/2026-12-15_Tickets_Michael_NHN.md`.
2. Azure-Ticket auf Flex Consumption umgestellt (Linux-Verbrauchsplan endet 30.09.2028; Germany West Central unterstützt Flex, recherchiert).
3. DLP-Bedarf für Dataverse und AI Builder ist UNSICHER: Dataverse-Test 07.12. lief bis zur Rechteprüfung, KI-Aufruf scheiterte an 403 statt DLP → evtl. ist nur HTTP blockiert.

## Blöcke
### Block 1 · 10:30 · Tickets · CON
- **Nachgeschlagen:** P-0011, P-0012, Lizenzstand 11.12. §6, Anleitung Azure Function 07.12., Recherche Rechte 18.11.
- **Getan:** Vier Punkte aus Lizenzstand §6 als Tickets (Betreff, Umsetzung, Wofür, Abnahme, Abhängigkeit, Rückweg).
- **Ergebnis/Beleg:** Annahme „4 Punkte“ = Lizenzstand §6 (geschlussfolgert, Josias bestätigt).
- **Dateien/Commits:** IMS-werkzeuge `tickets/`

## Offen / Übergabe
| Was | Für wen | Wo | Frist |
|---|---|---|---|
| 2-Minuten-Test: Testflow mit HTTP-/Dataverse-/AI-Builder-Aktion speichern, DLP-Ticket ggf. kürzen | Josias | – | vor Versand |
| Umgebungsname/-ID für Ticket 3 und 4 eintragen | Josias | Ticketdatei | vor Versand |

## Nächster Schritt
Josias prüft DLP per Testflow, schickt die Tickets an Michael; Antworten in Lizenzstand-Doc und STATUS dms nachtragen.
