# Problem- und Lösungslog (alle Projekte)

Zweck: Ein Problem wird nur **einmal** gelöst. Jeder Chat sucht hier **vor** jeder Fehlersuche (Symptom, wörtlicher Fehlertext) und trägt **nach** jeder Lösung oder Sackgasse ein.
Ältere Fehler (bis 13.10.) stehen in der großen Fehler-DB (`landkarte/WISSENSQUELLEN.md`); deren IDs (`DMS-05`, `SYN-01`, `X-09` …) bleiben gültig und werden hier nur verlinkt, nicht kopiert.

Regeln
- Nur anhängen. Nie löschen. Überholt → Status `ersetzt durch P-xxxx`.
- ID fortlaufend `P-nnnn` (nächste freie Nummer = höchste + 1; bei Kollision nach dem Pull neu nummerieren).
- Kennzeichnung: **belegt** (Export/REST/Run/Test), **berichtet** (Journal/Doku/Josias), **UNSICHER**.
- Kurz. Details in die Quelle, hier nur Pfad.

Status: `gelöst` · `umgangen` (Workaround) · `offen` · `Sackgasse` (Weg, der nicht funktioniert hat)

Vorlage
```
### P-nnnn · <Kurztitel> · <Projekt> · Status
- **Symptom / Fehlertext:** wörtlich
- **Ursache:** technisch · tiefer
- **Lösung / Workaround:** was genau, wo
- **Beleg:** Quelle, Datum, Chat-ID
- **Regel:** was man künftig tut oder lässt
- **Stichwörter:** für die Suche
```

---

### P-0001 · add_repo: „link your GitHub account“ · alle · gelöst
- **Symptom / Fehlertext:** `add_repo: link your GitHub account to let Claude access repositories — connect GitHub at https://claude.ai/customize/connectors?…`
- **Ursache:** GitHub ist für das Hauptkonto nicht verknüpft. Laut Josias geht die Verknüpfung nicht ohne Admin (berichtet).
- **Lösung / Workaround:** Lesen öffentlicher Repos per `git clone` klappt trotzdem. Schreiben über Weg B (Browser, GitHub-Editor) oder C (Postausgang), siehe `landkarte/ZUGANG.md`. Dauerhafte Lösung: Verknüpfung mit Michael klären.
- **Beleg:** belegt 08.12.2026, `H-CH-261208-VERBUND`, alle fünf Repos.
- **Nachtrag 08.12. 10:44:** Nach Verknüpfung durch Josias klappt `add_repo` mit Push für alle fünf Repos (belegt, H-CH-261208-VERBUND).
- **Regel:** Zugang im ersten Zug prüfen und in einer Zeile melden; nie still ohne Repos arbeiten.
- **Stichwörter:** add_repo, GitHub, push, Verbindung, Connector

### P-0002 · Repos ohne Anmeldung lesbar (Sichtbarkeit) · alle · offen
- **Symptom:** Universal, Rundgang, Tischbuchung, IMS-werkzeuge ließen sich ohne Zugangsdaten klonen; `lieferantenreklas-planung` nicht.
- **Ursache:** **belegt 08.12. (GitHub-API):** Universal, Rundgang, Tischbuchung und IMS-werkzeuge sind **öffentlich**, nur lieferantenreklas-planung ist privat. Sie enthalten interne Daten (SharePoint-URLs, Listen-GUIDs, Namen von Kollegen, App-Exporte).
- **Lösung:** Repos auf privat stellen (GitHub → Settings → Danger Zone → Change visibility). Seit P-0001 gelöst ist, können verbundene Chats private Repos lesen.
- **Beleg:** belegt (Klonen) 08.12.2026, `H-CH-261208-VERBUND`.
- **Regel:** Keine Passwörter, Personal- oder Gesundheitsdaten in Repos.
- **Stichwörter:** öffentlich, public, privat, Sichtbarkeit, Datenschutz

### P-0003 · Paketnummer doppelt vergeben durch parallele Chats · Rundgang · gelöst (Prozess)
- **Symptom:** Bau-Chat baute „Paket 33“ (Fix Unterschrift), gleichzeitig legte der Einsetz-Chat ein anderes „Paket 33“ an (Lange Texte).
- **Ursache:** Kein gemeinsames Register, keine Reservierung von Nummern (Fehler-DB G7, KI-10).
- **Lösung:** Bau-Paket in 34 umbenannt. Ab 08.12.: nächste freie Paketnummer im `projekte/<projekt>/STATUS.md` reservieren, Sperre im Register.
- **Beleg:** belegt, Rundgang `CLAUDE.md` §5 (Paket 34), 01.12.2026.
- **Regel:** Nummern vor dem Bau reservieren; ein Bauender je App.
- **Stichwörter:** Paketnummer, Kollision, parallel, Einsetz-Chat

### P-0004 · Neue SharePoint-Spalten: Formeln rot („unbekannt“) · Power Apps · gelöst
- **Symptom:** Nach dem Einsetzen 20 Fehler, `Fertig`/`AusgelassenGrund` unbekannt.
- **Ursache:** Studio kannte die neuen Spalten noch nicht.
- **Lösung:** Datenquelle aktualisieren **und** Studio neu laden, dann einsetzen.
- **Beleg:** belegt, Rundgang `status/EINSETZ_STATUS.md` Paket 31, 01.12.2026. Fehler-DB DAT-02.
- **Regel:** Nach jeder Spaltenänderung: Datenquelle aktualisieren, Studio neu laden, erst dann Formeln.
- **Stichwörter:** Datenquelle, Spalte, unbekannt, Studio neu laden

### P-0005 · Export enthält veröffentlichte Fassung, nicht den Studio-Stand · Power Apps · gelöst (Regel)
- **Symptom:** Export „ohne Änderungen“ obwohl eingefügt; zeichengleich mit älterem Export.
- **Ursache:** Paket-Export liefert die zuletzt **veröffentlichte** Version.
- **Lösung:** Vor dem Export veröffentlichen; Identität prüfen (App-ID, Name, Diff zum letzten Export).
- **Beleg:** belegt, Rundgang `CLAUDE.md` §4 (02.11.), Tischbuchung `CLAUDE.md` §6 (12.10., 10.11.). Fehler-DB MET-09, WZ-11.
- **Regel:** „eingefügt“ gilt erst nach Export-Abgleich.
- **Stichwörter:** Export, veröffentlichen, zeichengleich, falsche App

### P-0006 · Paketimport schaltet Flow aus, Trigger-Bedingung prüfen · Power Automate · gelöst (Regel)
- **Symptom:** Nach Import läuft nichts.
- **Ursache:** Import setzt den Flow auf „Aus“; Bedingungen können verloren gehen.
- **Lösung:** Nach jedem Import Status und Trigger-Bedingung kontrollieren; Polling-Trigger ~1 Minute nach dem Einschalten abwarten.
- **Beleg:** berichtet, `claude/RETRO_KI-Pruefsystem_2026-12-04.md`, DMS-Problemkatalog B1.
- **Stichwörter:** Import, Flow aus, Trigger, Polling

### P-0007 · DMS: Fußzeilen still nicht geschrieben (Regionaleinstellungen Deutsch) · DMS · gelöst
- **Symptom:** HTTP 200, aber nichts geschrieben; Datei bleibt ausgecheckt, `Auschecken 2` scheitert.
- **Ursache:** Site seit 13.11. Deutsch → `MM/dd/yyyy` abgelehnt → `HasException: true`, alle Felder verworfen.
- **Lösung:** `convertFromUtc(utcNow(), 'W. Europe Standard Time', 'dd.MM.yyyy')` in allen vier Fußzeilen.
- **Beleg:** belegt 17.11., DMS-Problemkatalog D2.
- **Regel:** Bei `validateUpdateListItem` immer `HasException` auswerten.
- **Stichwörter:** Datum, Regionaleinstellungen, HasException, validateUpdateListItem, 200

### P-0008 · DMS: 423 beim QM-Auschecken, Meldung „is not checked out“ · DMS · in Arbeit
- **Symptom:** `Send_an_HTTP_request_to_SharePoint_Auschecken failed: … is not checked out` (tatsächlich HTTP 423, `SPFileCheckOutException`). QM-Freigabe verloren.
- **Ursache:** Im QM-Zweig steht `Auschecken` vor der Sperrprüfung; `checkout()` kennt keine `sharedLockId`.
- **Lösung:** Do-until mit Wartezeit (5 Min, max. 3 h) und Fehlermail; Test T05 offen.
- **Beleg:** berichtet, DMS-Problemkatalog C6 (04.12./07.12.).
- **Regel:** Sperrprüfung vor jedem `checkout()`.
- **Stichwörter:** 423, checkout, Sperre, WOPI, Datei offen

### P-0009 · Power Fx: `IfError(Patch…)` als Wert → Typfehler, Formel läuft nicht · Power Apps · gelöst
- **Symptom:** Studio meldet Typfehler Record/Table ↔ Boolean; Ladeanzeige hängt.
- **Ursache:** `IfError(...)` als Zweig eines `If` oder als Argument statt als Kettenglied.
- **Lösung:** `If(IsError(Patch(…)); Set(…))` oder `IfError` nur als Glied mit `;;`.
- **Beleg:** belegt 02.11., Rundgang `CLAUDE.md` §4 (8 Stellen im Builder).
- **Stichwörter:** IfError, IsError, Typfehler, Patch

### P-0010 · Stiftfeld: eingebautes × leert ohne OnSelect · Power Apps · gelöst
- **Symptom:** Abschluss ohne Unterschrift möglich; `!IsBlank(pen.Image)` wirkt nicht (getestet).
- **Lösung:** `penTagUnterschrift.ShowControls = false`.
- **Beleg:** belegt, Rundgang Paket 34 (01.12.), Josias getestet.
- **Stichwörter:** Stifteingabe, Unterschrift, ShowControls, pen

### P-0011 · KI-Aufruf 403 EntitlementNotAvailable · DMS/KI · offen
- **Symptom:** Echter KI-Aufruf scheitert mit 403 `EntitlementNotAvailable`.
- **Ursache:** Keine Copilot-Credits-Kapazität in der Umgebung.
- **Lösung:** Michael: Credits oder Pay-as-you-go. Bis dahin MOCK und Rückfall „❗ nicht verfügbar“.
- **Beleg:** berichtet, `claude/UEBERGABE_Stand_2026-12-07_abends.md`.
- **Stichwörter:** 403, Credits, Copilot, AI Builder, Prompt

### P-0012 · Dataverse „missing prvWritemsdyn_flow_approval privilege“ · DMS · offen
- **Symptom:** Update a row (Approval zurückziehen) scheitert.
- **Ursache:** Rolle fehlt (Approval: Lesen, Schreiben, Anfügen, Anfügen an, Organisationsebene).
- **Lösung:** Rolle über Michael/NHN; Rückruf so bauen, dass er ohne Rolle einfach durchläuft.
- **Beleg:** berichtet, Übergabe 07.12.
- **Stichwörter:** Dataverse, Approval, zurückziehen, Rolle, privilege

### P-0013 · SharePoint-Drosselung durch Massenlauf · DMS/KI · gelöst (Regel)
- **Symptom:** „Hier stimmt etwas nicht“, Konto gedrosselt.
- **Ursache:** 50 parallele Läufe mit „Ordner extrahieren“.
- **Lösung:** Trigger-Parallelität 2, Blöcke mit Wartezeit, Last vorher abschätzen.
- **Beleg:** berichtet, RETRO 04.12.
- **Stichwörter:** Drosselung, throttling, Massenlauf, Parallelität

### P-0014 · Selbst erzeugtes Flow-Importpaket: Ressourcen-ID der Flows = Ordnername = assetPaths · Power Automate · Regel (geschlussfolgert)
- **Symptom:** (vorbeugend, 14.12.) Prüf-Agent fand im per Skript gebauten Legacy-Paket P41 abweichende IDs zwischen `manifest.json` (Ressourcenschlüssel) und `Microsoft.Flow/flows/<id>/` bzw. `assetPaths`.
- **Ursache:** In 5/5 echten Exporten (GitHub) sind die drei gleich; Importer-Zuordnung nicht dokumentiert.
- **Lösung:** Gleiche ID verwenden (`Rundgang/werkzeuge/flow_p41.py`, `R_FLOW = FLOW_ID`).
- **Beleg:** `Rundgang/arbeit/2026-12-14_Abschlussplan/P41_Flow_Import/pruefung_unabhaengig.md` H1. Echter Import noch offen.
- **Regel:** Flow-Pakete ohne Vorlage-Export: Ressourcenschlüssel des Flows = Ordnername = assetPaths. Schleifenschutz über eine Merker-Spalte vor dem Einschalten per REST prüfen (Name, Datum mit Uhrzeit).
- **Stichwörter:** Paket importieren, Legacy, manifest, Flow bauen per Skript, Endlosschleife, Triggerbedingung

### P-0015 · Flow-Paketimport scheitert: Teams „Unauthorized“ bzw. „WorkflowOperationParametersExtraParameter item/<Spalte>“ · Power Automate · gelöst
- **Symptom:** (1) `MultipleErrorsOccurred … API 'teams' operation 'GetUnifiedActionSchema' … Unauthorized … Kein Clientzertifikat oder Autorisierungsheader`. (2) `WorkflowOperationParametersExtraParameter … parameter 'item/AufgabeKarteAm'`.
- **Ursache:** (1) Im Import gewählte Teams-Verbindung nicht angemeldet (belegt: nach neuer Verbindung weg). (2a) Spalten fehlten in `RG_Maengel`, obwohl EINSETZ_STATUS sie als angelegt führte (belegt, REST). (2b) Direkt nach dem Anlegen kam derselbe Fehler noch einmal; ~20 Min später ging der Import durch → Connector-Schema zwischengespeichert (geschlussfolgert).
- **Lösung:** Verbindungen vorher unter Connections neu anlegen und im Import „Select during import“ wählen; Spalten per REST prüfen; nach neuem Anlegen ~15–20 Min warten (Test: „Update item“ in einem Wegwerf-Flow zeigt die Felder).
- **Beleg:** Journal `2026-12-14_H-CH-261214-RG-P41-FLOW`, Paket `Rundgang/arbeit/2026-12-14_Abschlussplan/P41_Flow_Import/`.
- **Regel:** Vor einem Flow-Import, der neue Spalten schreibt: REST-Prüfung der Spalten, Verbindungen vorher anlegen, gemeldete Einsetz-Stände am System prüfen.
- **Stichwörter:** Import, Paket importieren, Teams, Unauthorized, GetUnifiedActionSchema, WorkflowOperationParametersExtraParameter, neue Spalte, Cache
