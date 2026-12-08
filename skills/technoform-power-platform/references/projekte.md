# Projekte, Orte, Personen (Stand 08.12.2026)

Aktueller Stand je Projekt immer aus `Josias-As/Universal/projekte/<projekt>/STATUS.md` (eine Seite, Datum im Kopf). Diese Datei ist nur die Landkarte.

## Wo das Wissen liegt
| Ort | Inhalt | Wer sieht es |
|---|---|---|
| `Josias-As/Universal` | Wissenszentrale: START_HIER, Register/Sperren, Nachrichten, Problemlog, Entscheidungen, STATUS, Journale, Rollen, Vorlagen | alle Sitzungen mit Repo-Zugang |
| `Josias-As/tischbuchung-app` | Tischbuchung: Exporte, Werkzeuge, Pakete (Standard-Branch ist ein `claude/…`-Branch) | Repo |
| `Josias-As/Rundgang-DEV-More-App-reverse-engeneering` | Rundgang DEV + Builder: Exporte, `baukasten.py`, Pakete, `status/EINSETZ_STATUS.md` | Repo |
| `Josias-As/IMS-werkzeuge` | DMS-Werkzeuge (Ziel; Übernahme aus Projekt-Docs offen) | Repo |
| `Josias-As/lieferantenreklas-planung` | Reklas-Planung (Planung auf Branch `claude/jolly-bohr-qz3d2j`) | Repo |
| claude.ai-Projekt „Technoform Share Point“ | Projekt-Docs `claude/…` (DMS-Bauanleitungen, Skripte `claude/tools/`, Fehler-DB) | nur Hauptkonto im Projekt |

## Projekte
**DMS / IMS+ (live seit 13.10.):** Site `https://technoformgroup.sharepoint.com/sites/IMSKonzept`, Bibliothek „Dokumentenmanagementsystem“, Testbibliothek „Test Bib“, Archiv „DMS Archiv Bib“. Freigabe-Flow QM → TM (Approvals, Fußzeile, Archiv), aktueller Strang v5.x mit Formalprüfung und Selbstheilung (v5.2 vom 08.12.), KI-Prüfsystem (Prüfkern, Feedback-Schleife Rechtschreibung) – Credits fehlen noch. Flow startet beim Einchecken als **Hauptversion**. Weitere Flows: Metadaten-Erhalt beim Ersetzen, Freigabe-Erinnerung, Archiv, Fußzeile. Spalten `prozess`/`art`: Anzeige- und interne Namen historisch vertauscht → immer per REST prüfen. Rechte: fünf Gruppen (QM, TM, Nutzer, SupportBot, OwnerBot). Josias importiert Pakete selbst.

**Tischbuchung (live seit 14.10.):** Power Apps Canvas „Tischbuchung“ (Desktop 1366 × 768) und „Tischbuchung Handy“, beide schreiben in dieselben Listen → geteilte Regeln in beiden Apps nachziehen. Listen `Tischbuchungen` (`Titel` intern `Title`, `CheckedIn` intern `Checkedin`, `Startzeit`, `Endzeit`, `Erstellt`, Person, `Tisch` Lookup), `Tische` (`Geschoss`). Nur Tische, keine Räume. Technoform-Blau `ColorValue("#171496")`. Grundriss-Positionen hängen an Tischname und ID-Reihenfolge von `Tische` (neuer Tisch → Positionen prüfen). Ersetzt GoBright. Abgestimmte Pakete/Einsetzplan im Repo.

**Rundgang (Aufbau):** Nachbau der MoreApp-Form „Objektrundgang TCC“. App „Rundgang DEV“ (Tablet hochkant) + „Rundgang Builder“ (PC). Listen `RG_*`. Pakete fortlaufend nummeriert (nächste freie Nummer im STATUS reservieren). Rollen: Planer-Chat, Engineering-Chat, Einsetz-Chat (Zweitkonto).

**Lieferantenreklamationen (Planung):** Power App für Lieferanten-/Dienstleisterreklamationen, Datenquelle SharePoint-Liste, BC-Daten über Fabian. Zielbild, Entscheidungsvorlage D1–D18, BC-Lizenz-Recherche. Bau erst nach D1–D7.

**Vorsorge / Betriebsarzt:** Site `/sites/Betriebsarzt1`, Flows. **Keine Gesundheits- oder Personaldaten in Repos oder Chats speichern.**

## Personen (Rollen)
- **Josias** – einziger Umsetzer, fügt Formeln ein, importiert Flows.
- **Julia** – Vorgesetzte/Projektleitung, Jour fixe donnerstags.
- **Michael** – IT-Admin: Rechte, Tenant, Lizenzen, Credits, Azure; beauftragt **NHN** (externer Dienstleister).
- **QM** (Freigabe im DMS) und **TM** (zweite Freigabestufe) – Fachentscheidungen zum DMS.
- **Firat** – Debugging-Input (u. a. `sharedLockId`, „löst es oder umgeht es?“).
- **Fabian** – BC-Lieferantendaten (Reklas).
- **Eduard** – Nutzer des Rundgang Builders, wird geschult.

## Konten und Sitzungsarten
- **Hauptkonto (H):** claude.ai-Projekt-Chats und Claude Code; plant, baut große Pakete, pflegt Universal.
- **Zweitkonto (Z):** kleinere Pakete und Einsetz-Hilfe in Power Apps Studio; Start über `Universal/vorlagen/STARTPROMPT_ZWEITKONTO.md`; sieht keine Projekt-Docs.
- Chat-ID: `<Konto>-<Art>-<JJMMTT>-<THEMA>` (Art: CH Chat, CC Claude Code, GA geplante Aufgabe, AG Prüf-Agent).
