# Power Automate + SharePoint – Fallen und Muster (Technoform)

Kennzeichnung: berichtet aus Projektdoku bis 08.12.2026 (DMS-Problemkatalog 07.12.); vor Entscheidungen am System prüfen. Neue Funde nach `Universal/wissen/PROBLEME.md`.

## Rahmen
- Power Automate **Premium**, **kein Dataverse** (Stand 07.12.). DLP blockiert u. a. „Power Automate Management“.
- 403 `EntitlementNotAvailable` bei KI-/Prompt-Aktionen = keine Copilot-/AI-Builder-Credits in der Umgebung → Admin-Thema (Michael/NHN), kein Flow-Fehler.
- Dataverse-Approval-Rückruf kann an fehlendem Recht `prvWritemsdyn_flow_approval` scheitern → Rolle über Michael.

## Grundregeln
- Ausdrücke immer mit Kommas. `select()` ist keine Funktion (Aktion „Select“). `Initialize variable` nur auf oberster Ebene. `items('Apply_to_each')` liefert das ganze Objekt → `?['Value']`.
- `runAfter`-Denken: „Welche Aktion ist hier garantiert gelaufen?“ Nach dem Zusammenlauf zweier Zweige nichts referenzieren, das nur in einem Zweig läuft (502, `InvalidTemplate`).
- Fehlerpfade: Hauptlogik in Scope; Folgeaktion `runAfter: [Succeeded, Failed, Skipped, TimedOut]`; Status per `actions('Scope_X')?['status']`.
- Wiederholungsrichtlinie nach **Teilerfolg** (Aktion hat serverseitig schon geschrieben) kann beim zweiten Versuch scheitern → nicht-idempotente Aktionen nicht blind wiederholen lassen.
- `Terminate` nie in `Do until`/`Apply to each`. `Do until` Timeout explizit (`P30D`), Standard `PT1H`.
- Conditions im Code View prüfen – die GUI speichert teils leere Strings.
- **Nach jedem Import:** Flow-Status (an/aus), Trigger-Bedingung und Verbindungen prüfen. **Genau ein Freigabe-Flow aktiv** auf dem DMS.

## SharePoint REST
- Interne Feldnamen: `…/_api/web/lists/getbytitle('NAME')/fields?$select=InternalName,Title,TypeAsString&$filter=Hidden%20eq%20false`
- Auswahlwerte: `…/fields/getbyinternalnameortitle('SPALTE')?$select=Choices`
- Bibliothekseinstellungen: `…/lists/getbytitle('NAME')?$select=EnableModeration,EnableVersioning,EnableMinorVersions,ForceCheckout,DraftVersionVisibility`
- `getbytitle` scheiterte bei „DMS Archiv Bib“ → Liste per **GUID** (`lists(guid'…')`) ansprechen.
- In „Send an HTTP request to SharePoint“ nur den relativen `_api/…`-Pfad. `MERGE` = POST + Header `X-HTTP-Method: MERGE`.
- `items(ID)` auf gelöschtes Element → 404. Robuster: `items?$filter=Id eq …&$select=Id`.
- `IsCurrentVersion` in der Versionshistorie ist unzuverlässig → aktuelle Version über das Element selbst bestimmen.
- Neue Spalte mit gewünschtem internen Namen anlegen (Anlegename bestimmt den internen Namen).

## Schreiben in Dokumentbibliotheken (DMS)
- **Nie „Update file properties“ auf der Bibliothek, auf die der Flow triggert** → `ModerationStatus` zurück → Endlosschleife (live 18.08.).
- `validateUpdateListItem` mit `bNewDocumentUpdate: true`: kein Status-Reset, keine neue Nebenversion bei nicht ausgecheckter Datei; bei vom Flow ausgecheckter Datei **checkt `true` ein**.
- `validateUpdateListItem` meldet 200 auch bei Feldfehlern → `HasException` jedes Felds auswerten.
- **Datumsformat folgt den Regionaleinstellungen der Site** (seit Nov. Deutsch) → `dd.MM.yyyy`: `convertFromUtc(utcNow(), 'W. Europe Standard Time', 'dd.MM.yyyy')`.
- Sperren: 502 = nicht ausgecheckt bzw. schon „Approved“; 423 = WOPI-Sperre (Datei in Office offen) – **Meldung kann irreführend „is not checked out“ lauten**. `lockedByUser` prüfen, Lock-ID aus `vti_x005f_sourcecontrollockid` als `sharedLockId`; ohne Sperre `sharedLockId` ganz weglassen.
- **Sperrprüfung vor jedem `checkout()`.** `checkout()` ist nicht idempotent und kennt keine `sharedLockId`.
- PPTX-Lock-ID ist verschachteltes JSON (nie verifiziert).
- In alten Versionen sind leere Felder `null`. Mehrfachauswahl: `;#A;#B;#`.
- Native Version nicht bindbar → Textspalte, Version vorausberechnen.
- „Geändert von“ ist nach dem Flow-Lauf der Flow-Besitzer → Freigeber aus `responses[0].responder.displayName`, Bearbeiter aus Trigger-Snapshot `Editor`.
- Bibliotheksname in **einer** Variable (`varBibliothek`) + Trigger; Schutzprüfung (`SCHUTZ_BIBLIOTHEK`) vor dem ersten Schreiben, sonst `Terminate Failed`.
- Ablehnungskommentare in `_ModerationComments`, nur aktuelle Runde.

## Word-Dateien im Flow / Massenläufe (verifiziert 04.12., KI-Prüfkern)
- .docx ohne Premium-Connector entpacken: `CreateFile` als `.zip` → `ExtractFolderV2` → `/word` per REST auflisten → Inhalt mit `inferContentType: false` → `base64ToString(…?['$content'])` → `xml()` → `xpath()` mit `local-name()`.
- `xpath()` mit `count(...)` liefert Dezimalzahlen → `greater`/`lessOrEquals`, nicht `equals(...,0)`.
- Temp-Ordner und Zip per REST `.../recycle()` aufräumen (runAfter: alle Status).
- **Massenläufe:** Trigger-Parallelität (`runtimeConfiguration.concurrency.runs`, z. B. 2) und Blöcke – sonst Drosselung des Kontos.
- Polling-Trigger nimmt Elemente erst nach dem ersten Abruf nach dem Einschalten mit → nach Import einschalten, ~1 Min. warten.

## Importpakete
- Große Flows per Skript bauen (TEST und PROD aus einer Basis; Testempfänger = Josias). Vor Lieferung validieren (Ausdrücke parsen, runAfter-Graph, Referenzen). Werkzeuge: claude.ai-Projekt `claude/tools/` (`build_v5x.py`, `validate_flow.py`, `expr_parser.py`, `pack_flow_paket.py`), Ziel-Repo `Josias-As/IMS-werkzeuge`.
- Josias importiert selbst; Claude ändert produktive Flows nie direkt.

## Approvals / Mail
- Approvals an M365-Gruppen verschicken keine Mail → Einzeladressen mit `;`.
- Mail-Fehler darf Schleifen nicht abbrechen → `runAfter: [Succeeded, Failed]`.
- Im Testpaket alle Empfänger/Genehmiger = Josias; keine Testmails an echte Personen.

## Sackgassen (nicht erneut versuchen)
Upload über Liste + Kopie in Bibliothek · „Get changes for an item“/`ColumnHasChanged` · „Populate a Microsoft Word template“ für Fußzeilen · Retention Label mit `{Version}` · berechnete Spalte für Version · Spalten-Standardwerte gegen Metadatenverlust · Do-Until mit `P2D` · zwei getrennte Flows Bearbeiten/Genehmigen · Ansichtsfilter „nur Genehmigt“ · Flow als Schreibweg der App (`$batch`) · „leere Absätze zählen“ als Layoutprüfung (52 Fehlalarme).

## Word/QBD
- Fußzeilen-Bindung ist bidirektional; Schnellbausteine kennen neue Spalten erst nach Öffnen/Speichern; F9 aktualisiert.
- Aus QBD geöffnete Dateien laufen vermutlich in einem Remote-Word (UNSICHER) → Fußzeile nicht einfügbar. Workaround: herunterladen, lokal bearbeiten.
