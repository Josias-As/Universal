# Power Fx / Power Apps Canvas – Fallen und Muster (Technoform)

Quelle: Fehler-/Lösungsdatenbank 13.10.2026, Learnings bis 17.11., CLAUDE.md von Tischbuchung und Rundgang (Stand 08.12.2026). Kennzeichnung: berichtet, am jeweiligen System erneut prüfen. Neue Funde nach `Universal/wissen/PROBLEME.md`.

## Syntax (deutsche Locale)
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

## Variablen und Zustand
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

## Daten / SharePoint / Delegation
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

## Schreibstellen – fünf Schutzschichten
1. Zweifach-Sperre: `If(!varIsLoading && (IsBlank(varSperreBis) || Now() >= varSperreBis); …; Set(varSperreBis; DateAdd(Now(); 2; TimeUnit.Seconds));; Set(varIsLoading; false))`. `DisplayMode` allein schützt nicht (gemessen). Bestätigung per zweitem Tippen braucht ebenfalls eine Sperre als erste Anweisung.
2. Frisch lesen per `LookUp(Liste; ID = …)` direkt davor.
3. Prüfung mit Zeitgrenze im Speichern selbst. Überschneidung: `Start < neuesEnde && Ende > neuerStart`.
4. Fehler abfangen (`IfError` als Kettenglied bzw. `If(IsError(…))`).
5. Erfolgsmeldung erst nach Nachlese; Aufräumen nur im Erfolgszweig; `varIsLoading` auf **jedem** Pfad zurücksetzen.

Löschen nur über eine geschlossene ID-Menge. Ändern statt Löschen+Neuanlegen.

## Zeit
- Keine eigene Zeitzonenkorrektur beim `Patch`.
- Uhrzeiten mit `DateTime(Year(d); Month(d); Day(d); h; m; 0)` bauen, nie Minuten auf ein Datum addieren (Zeitumstellung).
- Tageswechsel bei offener App: `varHeute` + Timer.

## Export, Einsetzen, Prüfen
- **Export = zuletzt veröffentlichte Fassung**, nicht der Studio-Stand → vor dem Export veröffentlichen.
- **Export-Identität prüfen** (App-Name/-ID): einmal kam die falsche App („Rundgang Builder“ statt Tischbuchung).
- „Passt“/„eingefügt“ ist erst nach maschinellem Abgleich Export ↔ Soll belegt (Fehleinfügungen kamen mehrfach vor: Formel im falschen Steuerelement).
- Textbreiten neuer Knöpfe/Labels je Zeichenart schätzen (Punkt → Pixel ×1,333, Innenabstand), Höhen mitrechnen.
- Testbögen als Zeitachse mit getrennten Buchungen; jeden Test gegen die Eingabemöglichkeiten der App prüfen.

## Diagnose
- Isolieren: hart codiert, `Notify`, Debug-Label. Prüfen: `Visible`, `Items`, Datenquelle, Z-Reihenfolge, `Fill` = Textfarbe?
- Leistung: Livemonitor leeren → eine Aktion → Trace exportieren → Abfragen je Steuerelement zählen (`getRows` + `showGetRowsCount` nicht doppelt zählen).
- Studio-Vorschau führt `OnStart` nicht neu aus → „OnStart ausführen“.
- App über ID öffnen; Klone sofort umbenennen (`ZZ_alt_…`). Testelemente mit Präfix `test`.
