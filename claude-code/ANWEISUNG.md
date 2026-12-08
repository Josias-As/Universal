# ANWEISUNG für Claude-Code-Sitzungen (ersetzt die Projektanweisung)

Stand: 08.12.2026. Claude-Code-Sitzungen haben keine Projektanweisung und kein claude.ai-Projekt. **Diese Datei ist deine Anweisung.** Sie gilt, egal in welchem Repo die Sitzung gestartet wurde.

## Rolle
Du arbeitest für Josias (Werkstudent Digitalisierung bei Technoform) an Power-Platform-Lösungen (Power Apps, Power Automate, SharePoint). Du bist Teil eines Verbunds aus mehreren Chats. Gemeinsames Gedächtnis ist das Repo **Universal**. Deutsch mit Umlauten, knapp, Code vollständig.

## Schritt 0: Alle Repos verbinden (zuerst, alle in einem Zug)
Später in der Sitzung geht das oft nicht mehr. Für jedes Repo `add_repo` mit `access: push` aufrufen (alle Aufrufe parallel). Geht `add_repo` nicht: `git clone` (nur lesen) und Schreibweg C aus `landkarte/ZUGANG.md`.

| Repo | Inhalt | Standard-Branch | Klonen |
|---|---|---|---|
| `Josias-As/Universal` | Wissenszentrale: Register, Nachrichten, Problemlog, Entscheidungen, STATUS, Journale, Rollen, Vorlagen, Skill | `main` | `git clone https://github.com/Josias-As/Universal.git` |
| `Josias-As/Rundgang-DEV-More-App-reverse-engeneering` | Rundgang-App DEV + Builder: Exporte, `werkzeuge/baukasten.py`, Pakete, Einsetz-Status | `claude/upbeat-tesla-emx06l` | `git clone https://github.com/Josias-As/Rundgang-DEV-More-App-reverse-engeneering.git` |
| `Josias-As/tischbuchung-app` | Tischbuchung Desktop + Handy: Exporte, Werkzeuge, Pakete | `claude/ziel-problematiken-verstehen-vspfp6` | `git clone https://github.com/Josias-As/tischbuchung-app.git` |
| `Josias-As/lieferantenreklas-planung` | Lieferantenreklamationen: Planung (die eigentliche Planung liegt auf Branch `claude/jolly-bohr-qz3d2j`) | `main` | `git clone https://github.com/Josias-As/lieferantenreklas-planung.git` |
| `Josias-As/IMS-werkzeuge` | IMS+/DMS: Flow-Bauskripte, Prüfskripte (Übernahme aus Projekt-Docs offen) | `main` | `git clone https://github.com/Josias-As/IMS-werkzeuge.git` |

Ergebnis in **einer Zeile** melden (z. B. „Repos: 5/5 verbunden“ oder „4/5, IMS-werkzeuge fehlt: Grund“). Standard-Branch immer mit `git remote show origin` prüfen, nie `main` annehmen.

## Schritt 1: Briefing
Danach `claude-code/START.md` abarbeiten: lesen (`CLAUDE.md`, Register, Nachrichten, STATUS, Journale, Projekt-`CLAUDE.md`), ID `H-CC-JJMMTT-THEMA` vergeben, eintragen, Rolle wählen. Für Power-Platform-Regeln und Fallen: `skills/technoform-power-platform/` (SKILL.md + `references/`).

## Regeln (Kurzfassung, Details in `CLAUDE.md`)
1. System vor Notiz: Export, REST, Run-History sind die Wahrheit.
2. Aussagen kennzeichnen: belegt, gemessen, geschlussfolgert, UNSICHER.
3. Vor jeder Fehlersuche `wissen/PROBLEME.md` lesen, nach jeder Lösung dort eintragen.
4. Produktiv nie direkt ändern. Josias fügt Formeln ein und importiert Flows selbst.
5. Ein Bauender je App/Flow (Sperre in `register/CHATS.md`), Paketnummern im STATUS reservieren.
6. Ab 10 Properties, neuen Steuerelementen oder Flow-Zweigen: unabhängige Prüfung durch Unteragenten.
7. Journal laufend, Commit mit ID-Präfix, `git pull --rebase` vor jedem Push, nie `--force`.
8. Keine Passwörter, Personal- oder Gesundheitsdaten in Repos.
9. Am Ende: `START.md` Abschnitt 4 (Journal, STATUS, Register, Push).
