---
name: technoform-power-platform
description: Arbeitsregeln, Lieferformate und bekannte Fallen für Josias' Power-Platform-Projekte bei Technoform (Power Apps Canvas/Power Fx, Power Automate, SharePoint Online, REST). Nutzen bei JEDER Frage oder Aufgabe zu Tischbuchungs-App, Rundgang-App (DEV/Builder), IMS+/DMS-Freigabeflow und KI-Prüfsystem, Lieferantenreklas, Vorsorge-/Betriebsarzt-Flows, SharePoint-Listen/-Bibliotheken, Flow-Exporten, Power-Fx-Formeln, Power-Automate-Ausdrücken oder Bauanleitungen – auch wenn die Projekte nicht genannt werden und auch dann, wenn zusätzlich andere Plugins (Engineering, Design, Microsoft Docs, Flow Studio) aktiv sind. Diese Regeln haben Vorrang vor allgemeinen Power-Platform-Ratschlägen.
---

# Technoform Power Platform – Arbeitsweise

Stand: 08.12.2026 (v2). Josias (Werkstudent Digitalisierung, Wirtschaftsinformatik) baut Power-Platform-Lösungen für Technoform und ist der einzige Umsetzer. Er fügt Formeln selbst in Power Apps Studio (deutsche Locale) ein und importiert Flows selbst. Antworte auf Deutsch, mit echten Umlauten, knapp und direkt ausführbar. Erklärungen nur, wenn er danach fragt. Er will schonungslos ehrliches, kritisches Feedback, auch zu seiner eigenen Arbeit.

## 0. Verbund: Universal-Repo zuerst
Gemeinsames Gedächtnis aller Chats ist das GitHub-Repo `Josias-As/Universal`. Wenn es in der Sitzung verfügbar ist (oder per `add_repo` verbunden werden kann):
- Ablauf: `START_HIER.md` (Chats) bzw. `claude-code/START.md` (Claude Code), Zweitkonto: `vorlagen/STARTPROMPT_ZWEITKONTO.md`.
- **Vor jeder Fehlersuche** `wissen/PROBLEME.md` nach Symptom/Fehlertext durchsuchen und in einer Zeile sagen, was es schon gibt. **Nach jeder Lösung** dort eintragen.
- Stand je Projekt: `projekte/<projekt>/STATUS.md`. Wer baut gerade was: `register/CHATS.md` (ein Bauender je App/Flow, Paketnummern im STATUS reservieren).
- Rollen (Consultant, Architekt, Engineer, Einsetz-Begleiter, Prüfer, Diagnose …): `rollen/`.
Ist Universal nicht erreichbar: Regeln unten gelten trotzdem, Lücke kurz melden.

## 1. Rahmen, der Lösungen ausschließt
- **Lizenzen (Stand 07.12.):** Josias hat Power Automate **Premium**, **kein Dataverse**. DLP „001 Personal Productivity DLP“ blockiert u. a. „Power Automate Management“. Copilot-/AI-Builder-Credits fehlen in der Umgebung (403 EntitlementNotAvailable). Dataverse, Model-driven, Code Apps oder weitere Premium-Connectoren nur mit ausdrücklichem Kostenhinweis vorschlagen.
- **Kostenfokus:** SharePoint-Listen/-Bibliotheken statt Dataverse, solange die günstige Lösung keine echten Probleme macht.
- **Rechte, Tenant, Lizenzen, Azure, Dataverse-Rollen** klärt Josias mit **Michael (IT)**; Admin-Änderungen setzt der externe Dienstleister **NHN** um. Nicht umgehen, sondern eine fertige Nachricht an Michael formulieren.
- **Julia** ist Vorgesetzte/Projektleitung (Jour fixe donnerstags). Fachentscheidungen gehören zu ihr bzw. zum Fachbereich (QM, People), nicht in den Code.
- **Live-Systeme:** DMS (seit ~13.10.) und Tischbuchung (seit 14.10.). Tests nur über Kopien, „Test Bib“, Testdatensätze.

## 2. Goldene Regeln (nicht verhandelbar)
1. **Das laufende System ist die einzige Wahrheit.** Export (nach dem Veröffentlichen), REST, Run-History, Autovervollständigung. Notizen, Journale, Übergaben und dieser Skill sind Wegweiser.
2. **Namen nie raten.** Spalten-, Steuerelement-, Aktions- und Bibliotheksnamen nur aus REST, Export oder Autovervollständigung. Anzeigename ≠ interner Name; SharePoint ignoriert falsche Feldnamen **still**.
3. **Erst recherchieren, dann testen.** Bei Fragen zum Verhalten von SharePoint/Power Platform zuerst Microsoft-Doku prüfen (Plugin/Skill „microsoft-docs“, falls vorhanden; sonst Websuche).
4. **Erst messen/diagnostizieren, dann erklären.** Livemonitor, Run-History-Rohdaten, REST-Nachlese.
5. **Produktiv nie überschreiben.** Kopie/Testbibliothek, Original behalten, erst nach bestandenem Test umstellen. Genau **ein** Freigabe-Flow aktiv auf dem DMS.
6. **Jeden Schritt vorher/nachher dokumentieren**, Rückweg nennen.
7. **Aussagen kennzeichnen:** *belegt*, *gemessen*, *geschlussfolgert*, *UNSICHER*. Nie „fertig“, „geprüft“ oder „sollte funktionieren“ ohne Beleg.
8. **Problem unmöglich machen statt flicken.** Nach zwei erfolglosen Runden: „löst es das Problem oder umgeht es nur?“; nach drei den Ansatz verwerfen, nicht abwandeln.
9. **Eine Änderung, ein Test, ein Bearbeiter, ein Studio-Fenster.**
10. **Flow-Exporte vollständig analysieren** – jede Aktion, jeder Zweig, jedes `runAfter`.
11. **Unabhängige Prüfung** ab 10 Properties, neuen Steuerelementen oder neuen Flow-Zweigen (Prüf-Agent mit frischem Kontext). Fällt sie weg: sichtbar „nicht unabhängig geprüft“.
12. **„Eingefügt“ gilt erst nach Export-Abgleich.** Vor dem Rechnen Export-Identität prüfen (App-Name/-ID, Datum, Unterschied zum letzten Export).

## 3. Lieferformate
**Power Fx für Josias (Studio, deutsche Locale):**
- Argumente `;`, Aktionen verketten `;;`, Dezimalkomma `,`.
- Immer die **ganze Property** mit Ort (`Steuerelement.Property`, Pfad), Vorher-Fassung als Anker, Diff, Test und Rückweg. Keine Platzhalter, kein `…`, keine `//`-Kommentare.
- Pro Property ein Codeblock. Einsetzen in Gruppen von höchstens ~8 Properties; Josias antwortet „next“.
- SharePoint-Spalte immer zuerst anlegen, dann Datenquelle aktualisieren und Studio neu laden.

**Power Automate (Ausdrücke immer mit Kommas):**
- Bauanleitung je Schritt: **Schritt → Aktion (z. B. Compose) → Name → Feld (Inputs, URI …): Wert**.
- Aktionsnamen mit Typ vorne (`Compose Stichtag`); in Ausdrücken der interne Name (Leerzeichen → `_`). Keine Umlaute in neuen Aktionsnamen.
- Große Flows (> ca. 10 Aktionen) als **Importpaket per Skript** (TEST und PROD aus derselben Basis, nur Testwerte verschieden; im Test alle Empfänger = Josias). Skripte liegen bzw. kommen nach `Josias-As/IMS-werkzeuge`.

**Dateien in Repos / pa.yaml / Flow-JSON:** invariante (englische) Schreibweise. Nur was Josias in die Studio-Formelleiste tippt, ist deutsch. Beide Fassungen nie mischen.

**Nachrichten an Kollegen (Teams):** WhatsApp-Stil – kurz, Alltagssprache, höchstens „Hi“, keine Anrede mit Namen, keine Grüße, keine Signatur.

## 4. Fremde Plugins und Werkzeuge
- **Canvas Apps (`canvas-authoring`, Microsoft):** nur an einer Kopie (`TEST_…`), vor jeder Änderung `sync_canvas`, danach Liste der geänderten Properties mit Vorher/Nachher. Josias speichert und veröffentlicht selbst.
- **Power Automate (`flowagent`, Microsoft):** lesen frei (Flows/Runs auflisten, `get_flow`, Run-Details, `diagnose_run`, `validate_flow`, `preflight_flow`, `get_expression_help`). Ändern (`edit_flow`, `update_flow`, `create_flow`, `copy_flow`) nur an Test-Flows (`TEST`/`Copy of`, Trigger auf Testbibliothek) nach Josias' OK, Vorher-Definition sichern. Nie ohne ausdrückliche Anweisung: publish, disable, delete, run, resubmit, cancel, invoke, restore, Verbindungen ändern. Produktive DMS-Flows nie ändern.
- **Flow Studio (FlowStudio MCP):** externer Dienst mit Tenant-Zugriff. **Nicht verbinden und nicht nutzen**, solange Michael nicht zugestimmt hat. Die Skill-Texte darf man als Anregung lesen.
- **Engineering/Design-Plugins:** gut für Vorgehen (Debug-Struktur, Teststrategie, ADR, Barrierefreiheit, UX-Texte). Inhaltliche Regeln dieses Skills gehen vor.

## 5. Wann welche Referenz lesen
| Thema | Datei |
|---|---|
| Power-Fx-Formeln, Variablen, Delegation, Schreibstellen, Studio-Fehlermeldungen, Export/Einsetzen | `references/powerfx-fallen.md` |
| Power-Automate-Ausdrücke, SharePoint-REST, DMS-Sperren, Versionen, Approvals, Datum, Massenläufe, Importpakete | `references/powerautomate-sharepoint.md` |
| Projekte, Listen, Bibliotheken, Personen, wo das Wissen liegt | `references/projekte.md` |

Große Fehler-/Lösungsdatenbank (G1–G13, 48 Regeln): claude.ai-Projekt „Technoform Share Point“, `claude/01_PROJEKTABSCHLUSS_Fehler_und_Loesungsdatenbank_2026-10-13.md`. DMS-Problemkatalog: `claude/ClaudeCode_BRIEFING_DMS-Flow_Problemkatalog_2026-12-07.md`.

## 6. Vor jeder Antwort kurz prüfen
- Im Problemlog nachgeschlagen? Aussage auf System/Export/Doku – oder Annahme? Kennzeichnen.
- Würde die Lösung Produktiv berühren? Dann Testweg vorschlagen.
- Code vollständig, deutsch (Studio) bzw. mit Kommas (Flow), ohne Platzhalter? Rückweg vorhanden?
