---
name: powerplatform-skill
description: Regeln, Lieferformate und bekannte Fallen für Josias' Power-Platform-Projekte bei Technoform (Power Apps/Power Fx, Power Automate, SharePoint, REST). Nutzen bei jeder Aufgabe zu Tischbuchung, Rundgang-App, DMS-Freigabeflow, KI-Prüfsystem, Reklas, Vorsorge-Flows, SharePoint-Listen, Flow-Exporten, Formeln, Ausdrücken oder Bauanleitungen, auch ohne Projektnamen und neben anderen Plugins. Hat Vorrang vor allgemeinen Ratschlägen.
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
| Thema | Abschnitt unten |
|---|---|
| Power-Fx-Formeln, Variablen, Delegation, Schreibstellen, Studio-Fehlermeldungen, Export/Einsetzen | Anhang A |
| Power-Automate-Ausdrücke, SharePoint-REST, DMS-Sperren, Versionen, Approvals, Datum, Massenläufe, Importpakete | Anhang B |
| Projekte, Listen, Bibliotheken, Personen, wo das Wissen liegt | Anhang C |

Große Fehler-/Lösungsdatenbank (G1–G13, 48 Regeln): claude.ai-Projekt „Technoform Share Point“, `claude/01_PROJEKTABSCHLUSS_Fehler_und_Loesungsdatenbank_2026-10-13.md`. DMS-Problemkatalog: `claude/ClaudeCode_BRIEFING_DMS-Flow_Problemkatalog_2026-12-07.md`.

## 6. Vor jeder Antwort kurz prüfen
- Im Problemlog nachgeschlagen? Aussage auf System/Export/Doku – oder Annahme? Kennzeichnen.
- Würde die Lösung Produktiv berühren? Dann Testweg vorschlagen.
- Code vollständig, deutsch (Studio) bzw. mit Kommas (Flow), ohne Platzhalter? Rückweg vorhanden?


---

# Anhang A: Power Fx / Power Apps Canvas – Fallen und Muster (Technoform)

Quelle: Fehler-/Lösungsdatenbank 13.10.2026, Learnings bis 17.11., CLAUDE.md von Tischbuchung und Rundgang (Stand 08.12.2026). Kennzeichnung: berichtet, am jeweiligen System erneut prüfen. Neue Funde nach `Universal/wissen/PROBLEME.md`.

### Syntax (deutsche Locale)
- Argumente `;`, Verketten `;;`, Dezimalkomma. Auch `Notify("…"; NotificationType.Success)` braucht `;`.
- **Vor dem Einsetzen prüfen, dass die Formelleiste `;` zeigt.** Ein Browser auf Englisch (`Accept-Language`) schaltet auf invariante Schreibweise und zerstört eingefügte deutsche Formeln (belegt 30.11., Rundgang).
- Fehlendes `;;` beim Anhängen an `App.OnStart` → Fehler erscheint erst an einer späteren Zeile, `OnStart` bricht **still** ab. Immer die ganze Property ersetzen.
- `;;` innerhalb eines `If`-Zweigs kann den Parser verwirren. Nur Konstrukte verwenden, die in der App nachweislich laufen (mehrarmiges `If` mit Anweisungsketten läuft bei `powerfxv1 = false`).
- Keine `//`-Kommentare in Verhaltensformeln. Rundgang: auf Josias' Wunsch auch nicht in `App.Formulas`.
- `With({a: …; b: f(a)})` scheitert – Felder werden gleichzeitig ausgewertet. Verschachteln.
- `LookUp(…)` in einer Text-Property → Typkonflikt Record ≠ Text. `.Feld` oder `Text(…)`.
- `Text(x; "0.#")` zeigt bei vollen Stunden „1,“ → Sonderfall abfangen.
- **`IfError(Patch/Remove(…); Set(…))` nur als Glied einer Kette** (danach `;;`). Als Wert (Zweig eines `If`, Argument) meldet Studio Typfehler Record/Table ↔ Boolean und führt die **ganze** Formel nicht aus (belegt 02.11., Ladeanzeige hing). Dort `If(IsError(Patch(…)); …)`.
- `Concat(Filter(… As x; …); x.Feld)` ist ungültig; `As` am ersten Argument von `Concat` selbst ist gültig.
- **Spaltennamen in `AddColumns`/`DropColumns`/`RenameColumns`/`ShowColumns` als Bezeichner, nicht als Text** (App-Einstellung `supportcolumnnamesasidentifiers`, belegt 08.10.). `SortByColumns(…; "Text")` läuft.
- Bibliotheksspalte `Thumbnail` heißt in der **deutschen Formelleiste `Miniaturansicht`**; YAML bleibt `Thumbnail` (belegt 06.11.).
- Connector-Namen können je App abweichen: `Office365Users` vs. `'Office365-Benutzer'` (belegt 30.11.). Aus der Autovervollständigung nehmen.
- `Navigate` nicht in `OnVisible` – über einen Timer.
- YAML-Einfügen: Formeln mit `: `, `#` oder `{n: ` als Blockwert `|-`; `LayoutMinWidth: =0`; `Rectangle` hat keinen Radius → `GroupContainer`. In Galerien Y/Height nach dem Einfügen prüfen; in eine Galerievorlage mit einem markierten Kind der Vorlage einfügen. Classic/Button kennt kein `AccessibleLabel`.
- Exporte/YAML/`pa.yaml` stehen in invarianter Schreibweise. Vor Lieferung an Josias umrechnen.

### Variablen und Zustand
- Typ einer globalen Variable leitet sich aus **allen** `Set` app-weit ab. Eine Variable pro Datensatztyp und Dialog; nie mit zwei Record-Typen füllen (z. B. `Tische` vs. lokale Kopie `TischeLokal`).
- **Datensatz-Literale, die eine Sammlung füllen, brauchen in allen Zweigen dieselben Felder** (belegt 27.10.: fehlendes Feld in einem Zweig → leer).
- `Patch` nie direkt auf eine Variable: `Patch(Liste; LookUp(Liste; ID = var.ID); {…})`.
- Variablen typgerecht vorbelegen, nie untypisiertes `Blank()`.
- Konfig-Variablen mit `Coalesce(var; Standard)` lesen.
- **`usenonblockingonstartrule`:** Anzeigen, die auf OnStart-Variablen reagieren, sind schon vor dem Ende von OnStart sichtbar → an eine Variable koppeln, die OnStart **zuletzt** setzt.
- Zustandswechsel setzen den **ganzen** Zustand. Dialoge, die eine Aktion bestätigen, halten ihr Ziel in einer eigenen Variable und sperren den Rest (Vollbild-Hintergrund).
- Checkbox/Toggle: `Set(var; false)` setzt nichts zurück → `Reset(control)`. `DefaultDate`/`Default` greifen nur bei Änderung → beim Öffnen `Reset`.
- Dropdown-`Default` nie auf die eigenen `Items` beziehen.
- `Now()`/`Today()` nie direkt in `Items`/`Default`: Zeitpunkt beim Öffnen in eine Variable.
- **`OnChange` feuert auch beim Neuzeichnen** (unsichtbare Steuerelemente, Default an gemeinsamem Feld). Schreiben nur beim eigenen Eingabetyp und bei echter Änderung (belegt 03.11., Datum sprang zurück).
- **Mehrteilige Eingaben** (Datum + Stunde + Minute): jedes Feld ändert nur seinen Teil, den Rest aus dem **gespeicherten Wert** lesen, nie aus `.Selected` der Nachbarfelder.
- `Fill` wird bei `DisplayMode.Disabled` nicht angezeigt → `DisabledFill`; Standard ist Hellgrau und kann Karten überdecken.
- Stifteingabe: eingebautes × leert ohne `OnSelect`; `!IsBlank(pen.Image)` wirkt nicht (getestet). Steuerelemente ausblenden (`ShowControls = false`, UNSICHER ob vorhanden → Vorab-Test). Klassische Stifteingabe: Einfügen → Suche „Stift“ → Klassisch.

### Daten / SharePoint / Delegation
- **Nach jeder Spaltenänderung:** Spalte zuerst anlegen, dann „Daten aktualisieren“ in Studio (ggf. Studio neu laden).
- Neue Spalten nie `Name` nennen (eingebaute Spalte). Anzeigename ≠ interner Name (`Fassungf` = „Fassung“ – nicht als Tippfehler „korrigieren“).
- Lookup schreiben mit `{Id: …; Value: …}`; Person mit vollem Satz (Claims, Department, DisplayName, Email, JobTitle, Picture), ohne `'@odata.type'`.
- `CountRows(Filter(…)) > 0` nicht delegierbar → `!IsBlank(LookUp(…).ID)`.
- SharePoint: `=` auf Text/Lookup/Person.Email/DateTime; `<`/`>` auf DateTime; an `ID` nur `=`; `in`, `IsBlank`, `Not` im Filter nicht. Werte im Prädikat über **globale Variablen** übergeben.
- Jede Abfrage mit Zeitgrenze; Datenzeilenlimit nicht als Pflaster erhöhen.
- Galerien fragen nicht selbst ab: eine Collection, viele Leser (Tischbuchung: 101 s → 4,7 s).
- **Unsichtbar ≠ nicht berechnet:** versteckte Steuerelemente fragen trotzdem ab → hinter `If(<offen>; …)`.
- `Ungroup` liefert Leerzeilen für leere Teiltabellen → danach filtern.
- `Refresh` vor einem Frisch-Lesen nur, wenn die Abfrage nicht ohnehin eindeutig ist (Sitzungs-Cache). Eindeutig geformte Nachlese spart das `Refresh`.
- Lesen nie auf „nur eigene Elemente“ einschränken, wenn die App fremde Belegung prüfen muss. „Nur eigene bearbeiten“ hängt am **Ersteller**.
- Bei „error, error“ / „wird nicht erkannt“: zuerst prüfen, ob die Datenquelle verbunden ist.

### Schreibstellen – fünf Schutzschichten
1. Zweifach-Sperre: `If(!varIsLoading && (IsBlank(varSperreBis) || Now() >= varSperreBis); …; Set(varSperreBis; DateAdd(Now(); 2; TimeUnit.Seconds));; Set(varIsLoading; false))`. `DisplayMode` allein schützt nicht (gemessen). Bestätigung per zweitem Tippen braucht ebenfalls eine Sperre als erste Anweisung.
2. Frisch lesen per `LookUp(Liste; ID = …)` direkt davor.
3. Prüfung mit Zeitgrenze im Speichern selbst. Überschneidung: `Start < neuesEnde && Ende > neuerStart`.
4. Fehler abfangen (`IfError` als Kettenglied bzw. `If(IsError(…))`).
5. Erfolgsmeldung erst nach Nachlese; Aufräumen nur im Erfolgszweig; `varIsLoading` auf **jedem** Pfad zurücksetzen.

Löschen nur über eine geschlossene ID-Menge. Ändern statt Löschen+Neuanlegen.

### Zeit
- Keine eigene Zeitzonenkorrektur beim `Patch`.
- Uhrzeiten mit `DateTime(Year(d); Month(d); Day(d); h; m; 0)` bauen, nie Minuten auf ein Datum addieren (Zeitumstellung).
- Tageswechsel bei offener App: `varHeute` + Timer.

### Export, Einsetzen, Prüfen
- **Export = zuletzt veröffentlichte Fassung**, nicht der Studio-Stand → vor dem Export veröffentlichen.
- **Export-Identität prüfen** (App-Name/-ID): einmal kam die falsche App („Rundgang Builder“ statt Tischbuchung).
- „Passt“/„eingefügt“ ist erst nach maschinellem Abgleich Export ↔ Soll belegt (Fehleinfügungen kamen mehrfach vor: Formel im falschen Steuerelement).
- Textbreiten neuer Knöpfe/Labels je Zeichenart schätzen (Punkt → Pixel ×1,333, Innenabstand), Höhen mitrechnen.
- Testbögen als Zeitachse mit getrennten Buchungen; jeden Test gegen die Eingabemöglichkeiten der App prüfen.

### Diagnose
- Isolieren: hart codiert, `Notify`, Debug-Label. Prüfen: `Visible`, `Items`, Datenquelle, Z-Reihenfolge, `Fill` = Textfarbe?
- Leistung: Livemonitor leeren → eine Aktion → Trace exportieren → Abfragen je Steuerelement zählen (`getRows` + `showGetRowsCount` nicht doppelt zählen).
- Studio-Vorschau führt `OnStart` nicht neu aus → „OnStart ausführen“.
- App über ID öffnen; Klone sofort umbenennen (`ZZ_alt_…`). Testelemente mit Präfix `test`.


---

# Anhang B: Power Automate + SharePoint – Fallen und Muster (Technoform)

Kennzeichnung: berichtet aus Projektdoku bis 08.12.2026 (DMS-Problemkatalog 07.12.); vor Entscheidungen am System prüfen. Neue Funde nach `Universal/wissen/PROBLEME.md`.

### Rahmen
- Power Automate **Premium**, **kein Dataverse** (Stand 07.12.). DLP blockiert u. a. „Power Automate Management“.
- 403 `EntitlementNotAvailable` bei KI-/Prompt-Aktionen = keine Copilot-/AI-Builder-Credits in der Umgebung → Admin-Thema (Michael/NHN), kein Flow-Fehler.
- Dataverse-Approval-Rückruf kann an fehlendem Recht `prvWritemsdyn_flow_approval` scheitern → Rolle über Michael.

### Grundregeln
- Ausdrücke immer mit Kommas. `select()` ist keine Funktion (Aktion „Select“). `Initialize variable` nur auf oberster Ebene. `items('Apply_to_each')` liefert das ganze Objekt → `?['Value']`.
- `runAfter`-Denken: „Welche Aktion ist hier garantiert gelaufen?“ Nach dem Zusammenlauf zweier Zweige nichts referenzieren, das nur in einem Zweig läuft (502, `InvalidTemplate`).
- Fehlerpfade: Hauptlogik in Scope; Folgeaktion `runAfter: [Succeeded, Failed, Skipped, TimedOut]`; Status per `actions('Scope_X')?['status']`.
- Wiederholungsrichtlinie nach **Teilerfolg** (Aktion hat serverseitig schon geschrieben) kann beim zweiten Versuch scheitern → nicht-idempotente Aktionen nicht blind wiederholen lassen.
- `Terminate` nie in `Do until`/`Apply to each`. `Do until` Timeout explizit (`P30D`), Standard `PT1H`.
- Conditions im Code View prüfen – die GUI speichert teils leere Strings.
- **Nach jedem Import:** Flow-Status (an/aus), Trigger-Bedingung und Verbindungen prüfen. **Genau ein Freigabe-Flow aktiv** auf dem DMS.

### SharePoint REST
- Interne Feldnamen: `…/_api/web/lists/getbytitle('NAME')/fields?$select=InternalName,Title,TypeAsString&$filter=Hidden%20eq%20false`
- Auswahlwerte: `…/fields/getbyinternalnameortitle('SPALTE')?$select=Choices`
- Bibliothekseinstellungen: `…/lists/getbytitle('NAME')?$select=EnableModeration,EnableVersioning,EnableMinorVersions,ForceCheckout,DraftVersionVisibility`
- `getbytitle` scheiterte bei „DMS Archiv Bib“ → Liste per **GUID** (`lists(guid'…')`) ansprechen.
- In „Send an HTTP request to SharePoint“ nur den relativen `_api/…`-Pfad. `MERGE` = POST + Header `X-HTTP-Method: MERGE`.
- `items(ID)` auf gelöschtes Element → 404. Robuster: `items?$filter=Id eq …&$select=Id`.
- `IsCurrentVersion` in der Versionshistorie ist unzuverlässig → aktuelle Version über das Element selbst bestimmen.
- Neue Spalte mit gewünschtem internen Namen anlegen (Anlegename bestimmt den internen Namen).

### Schreiben in Dokumentbibliotheken (DMS)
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

### Word-Dateien im Flow / Massenläufe (verifiziert 04.12., KI-Prüfkern)
- .docx ohne Premium-Connector entpacken: `CreateFile` als `.zip` → `ExtractFolderV2` → `/word` per REST auflisten → Inhalt mit `inferContentType: false` → `base64ToString(…?['$content'])` → `xml()` → `xpath()` mit `local-name()`.
- `xpath()` mit `count(...)` liefert Dezimalzahlen → `greater`/`lessOrEquals`, nicht `equals(...,0)`.
- Temp-Ordner und Zip per REST `.../recycle()` aufräumen (runAfter: alle Status).
- **Massenläufe:** Trigger-Parallelität (`runtimeConfiguration.concurrency.runs`, z. B. 2) und Blöcke – sonst Drosselung des Kontos.
- Polling-Trigger nimmt Elemente erst nach dem ersten Abruf nach dem Einschalten mit → nach Import einschalten, ~1 Min. warten.

### Importpakete
- Große Flows per Skript bauen (TEST und PROD aus einer Basis; Testempfänger = Josias). Vor Lieferung validieren (Ausdrücke parsen, runAfter-Graph, Referenzen). Werkzeuge: claude.ai-Projekt `claude/tools/` (`build_v5x.py`, `validate_flow.py`, `expr_parser.py`, `pack_flow_paket.py`), Ziel-Repo `Josias-As/IMS-werkzeuge`.
- Josias importiert selbst; Claude ändert produktive Flows nie direkt.

### Approvals / Mail
- Approvals an M365-Gruppen verschicken keine Mail → Einzeladressen mit `;`.
- Mail-Fehler darf Schleifen nicht abbrechen → `runAfter: [Succeeded, Failed]`.
- Im Testpaket alle Empfänger/Genehmiger = Josias; keine Testmails an echte Personen.

### Sackgassen (nicht erneut versuchen)
Upload über Liste + Kopie in Bibliothek · „Get changes for an item“/`ColumnHasChanged` · „Populate a Microsoft Word template“ für Fußzeilen · Retention Label mit `{Version}` · berechnete Spalte für Version · Spalten-Standardwerte gegen Metadatenverlust · Do-Until mit `P2D` · zwei getrennte Flows Bearbeiten/Genehmigen · Ansichtsfilter „nur Genehmigt“ · Flow als Schreibweg der App (`$batch`) · „leere Absätze zählen“ als Layoutprüfung (52 Fehlalarme).

### Word/QBD
- Fußzeilen-Bindung ist bidirektional; Schnellbausteine kennen neue Spalten erst nach Öffnen/Speichern; F9 aktualisiert.
- Aus QBD geöffnete Dateien laufen vermutlich in einem Remote-Word (UNSICHER) → Fußzeile nicht einfügbar. Workaround: herunterladen, lokal bearbeiten.


---

# Anhang C: Projekte, Orte, Personen (Stand 08.12.2026)

Aktueller Stand je Projekt immer aus `Josias-As/Universal/projekte/<projekt>/STATUS.md` (eine Seite, Datum im Kopf). Diese Datei ist nur die Landkarte.

### Wo das Wissen liegt
| Ort | Inhalt | Wer sieht es |
|---|---|---|
| `Josias-As/Universal` | Wissenszentrale: START_HIER, Register/Sperren, Nachrichten, Problemlog, Entscheidungen, STATUS, Journale, Rollen, Vorlagen | alle Sitzungen mit Repo-Zugang |
| `Josias-As/tischbuchung-app` | Tischbuchung: Exporte, Werkzeuge, Pakete (Standard-Branch ist ein `claude/…`-Branch) | Repo |
| `Josias-As/Rundgang-DEV-More-App-reverse-engeneering` | Rundgang DEV + Builder: Exporte, `baukasten.py`, Pakete, `status/EINSETZ_STATUS.md` | Repo |
| `Josias-As/IMS-werkzeuge` | DMS-Werkzeuge (Ziel; Übernahme aus Projekt-Docs offen) | Repo |
| `Josias-As/lieferantenreklas-planung` | Reklas-Planung (Planung auf Branch `claude/jolly-bohr-qz3d2j`) | Repo |
| claude.ai-Projekt „Technoform Share Point“ | Projekt-Docs `claude/…` (DMS-Bauanleitungen, Skripte `claude/tools/`, Fehler-DB) | nur Hauptkonto im Projekt |

### Projekte
**DMS / IMS+ (live seit 13.10.):** Site `https://technoformgroup.sharepoint.com/sites/IMSKonzept`, Bibliothek „Dokumentenmanagementsystem“, Testbibliothek „Test Bib“, Archiv „DMS Archiv Bib“. Freigabe-Flow QM → TM (Approvals, Fußzeile, Archiv), aktueller Strang v5.x mit Formalprüfung und Selbstheilung (v5.2 vom 08.12.), KI-Prüfsystem (Prüfkern, Feedback-Schleife Rechtschreibung) – Credits fehlen noch. Flow startet beim Einchecken als **Hauptversion**. Weitere Flows: Metadaten-Erhalt beim Ersetzen, Freigabe-Erinnerung, Archiv, Fußzeile. Spalten `prozess`/`art`: Anzeige- und interne Namen historisch vertauscht → immer per REST prüfen. Rechte: fünf Gruppen (QM, TM, Nutzer, SupportBot, OwnerBot). Josias importiert Pakete selbst.

**Tischbuchung (live seit 14.10.):** Power Apps Canvas „Tischbuchung“ (Desktop 1366 × 768) und „Tischbuchung Handy“, beide schreiben in dieselben Listen → geteilte Regeln in beiden Apps nachziehen. Listen `Tischbuchungen` (`Titel` intern `Title`, `CheckedIn` intern `Checkedin`, `Startzeit`, `Endzeit`, `Erstellt`, Person, `Tisch` Lookup), `Tische` (`Geschoss`). Nur Tische, keine Räume. Technoform-Blau `ColorValue("#171496")`. Grundriss-Positionen hängen an Tischname und ID-Reihenfolge von `Tische` (neuer Tisch → Positionen prüfen). Ersetzt GoBright. Abgestimmte Pakete/Einsetzplan im Repo.

**Rundgang (Aufbau):** Nachbau der MoreApp-Form „Objektrundgang TCC“. App „Rundgang DEV“ (Tablet hochkant) + „Rundgang Builder“ (PC). Listen `RG_*`. Pakete fortlaufend nummeriert (nächste freie Nummer im STATUS reservieren). Rollen: Planer-Chat, Engineering-Chat, Einsetz-Chat (Zweitkonto).

**Lieferantenreklamationen (Planung):** Power App für Lieferanten-/Dienstleisterreklamationen, Datenquelle SharePoint-Liste, BC-Daten über Fabian. Zielbild, Entscheidungsvorlage D1–D18, BC-Lizenz-Recherche. Bau erst nach D1–D7.

**Vorsorge / Betriebsarzt:** Site `/sites/Betriebsarzt1`, Flows. **Keine Gesundheits- oder Personaldaten in Repos oder Chats speichern.**

### Personen (Rollen)
- **Josias** – einziger Umsetzer, fügt Formeln ein, importiert Flows.
- **Julia** – Vorgesetzte/Projektleitung, Jour fixe donnerstags.
- **Michael** – IT-Admin: Rechte, Tenant, Lizenzen, Credits, Azure; beauftragt **NHN** (externer Dienstleister).
- **QM** (Freigabe im DMS) und **TM** (zweite Freigabestufe) – Fachentscheidungen zum DMS.
- **Firat** – Debugging-Input (u. a. `sharedLockId`, „löst es oder umgeht es?“).
- **Fabian** – BC-Lieferantendaten (Reklas).
- **Eduard** – Nutzer des Rundgang Builders, wird geschult.

### Konten und Sitzungsarten
- **Hauptkonto (H):** claude.ai-Projekt-Chats und Claude Code; plant, baut große Pakete, pflegt Universal.
- **Zweitkonto (Z):** kleinere Pakete und Einsetz-Hilfe in Power Apps Studio; Start über `Universal/vorlagen/STARTPROMPT_ZWEITKONTO.md`; sieht keine Projekt-Docs.
- Chat-ID: `<Konto>-<Art>-<JJMMTT>-<THEMA>` (Art: CH Chat, CC Claude Code, GA geplante Aufgabe, AG Prüf-Agent).
