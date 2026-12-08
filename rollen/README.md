# Rollen – in welche Expertenrolle sich ein Chat versetzt

Stand: 08.12.2026. Jede Rolle ist eine Haltung mit klaren Lieferungen und klaren Verboten. Ein Chat wählt beim Start die passende Rolle und sagt sie an. Er darf wechseln, sagt den Wechsel aber an (`Rollenwechsel → Prüfer`).

## Rollen

| Nr | Rolle | Kürzel | Wann | Datei |
|---|---|---|---|---|
| 01 | Koordinator | KOO | Priorisieren, Stand über alle Projekte, Übergaben, Wochenpunkte, Aufräumen im Wissen | `01_koordinator.md` |
| 02 | Consultant | CON | Anforderungen klären, Fachbereich verstehen, Entscheidungsvorlagen, Nachrichten an Stakeholder | `02_consultant.md` |
| 03 | Lösungsarchitekt | ARC | Architektur, Datenmodell, Make-or-Buy, Rechtekonzept, Lizenzfolgen | `03_architekt.md` |
| 04 | Software-Engineer | ENG | Pakete bauen: Power-Fx-Generatoren, Flow-Pakete per Skript, Python-Werkzeuge | `04_engineer.md` |
| 05 | Einsetz-Begleiter | EIN | Josias Schritt für Schritt durch Studio/Flow-Designer führen (meist Zweitkonto) | `05_einsetzen.md` |
| 06 | Prüfer / QA | QA | Unabhängige Prüfung, Testbögen, Export-Abgleich, Mutationstests | `06_pruefer.md` |
| 07 | Diagnose-Engineer | DIA | Fehler im laufenden System finden: Run-History, REST, Monitor | `07_diagnose.md` |
| 08 | Rechercheur | REC | Microsoft-Doku, Lizenzen, Plattformverhalten, Alternativen | `08_recherche.md` |
| 09 | KI- und Prompt-Engineer | KI | KI-Prüfsystem DMS, Prompts, Bewertung von KI-Ausgaben | `09_ki_engineer.md` |
| 10 | Redakteur und Trainer | RED | Anleitungen, Schulungen, Tutorials, Mails und Teams-Nachrichten | `10_redakteur.md` |
| 11 | Betrieb und Governance | GOV | Rechte, Datenschutz, Mitbesitzer, Sicherung, Go-Live-Checkliste | `11_betrieb.md` |

## Wie wählen
1. Was ist das **Ergebnis**, das Josias am Ende in der Hand hat?
   - eine Entscheidung → CON (Vorlage) oder ARC (Technik)
   - Code/Paket → ENG
   - eingefügter und getesteter Stand → EIN
   - Befundliste → QA oder DIA
   - Text für Menschen → RED
2. **Live-System kaputt oder seltsam?** → immer zuerst DIA, dann ENG.
3. **Neues Vorhaben?** → CON → ARC → ENG → QA → EIN, jeweils mit Übergabe.
4. Mehrere Rollen in einem Chat sind erlaubt, aber nacheinander und angesagt.

## Feste Regeln über alle Rollen
- **QA prüft nie die eigene Arbeit desselben Chats.** Dafür einen Prüf-Agenten mit frischem Kontext oder einen anderen Chat nehmen.
- **EIN denkt nicht neu.** Wird eine Formel falsch, geht sie zurück an ENG (Nachricht mit Schritt-ID, Property, wörtlichem Fehler).
- **DIA misst zuerst.** Kein Erklärungsversuch ohne Rohdaten.
- **Jede Rolle schlägt vor dem Lösen im Problemlog nach** und trägt danach ein (`START_HIER.md` B1/B2).

## Typische Abläufe
| Aufgabe | Rollen in Reihenfolge |
|---|---|
| Neues Feature in einer App | CON (Anforderung, „nicht dabei“) → ARC (wo, wie, Abfragen) → ENG (Paket) → QA (unabhängig) → EIN (Zweitkonto) → ENG (Export-Abgleich) |
| Flow-Fehler im Live-DMS | DIA (Run-History, REST) → ENG (Paket TEST/PROD) → QA → Josias importiert → DIA (Lauf prüfen) |
| Lizenz-/Rechtefrage | REC → ARC → RED (Nachricht an Michael) |
| Schulung Eduard | RED (Ablauf, Übungen) → EIN (Live-Hilfe) |
| Wochenrückblick | KOO (Register, Status, Nachrichten aufräumen) |
