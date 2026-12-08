# Zugang, Konten und Sitzungsarten

Stand: 08.12.2026 · Kennzeichnung: **belegt** = in einer Sitzung beobachtet, **berichtet** = laut Doku/Josias, **UNSICHER**.

## 1. Zwei Claude-Konten

| Konto | Kürzel | Wofür | Sieht |
|---|---|---|---|
| Hauptkonto (Technoform-Organisation) | `H` | Planen, analysieren, bauen, Flows als Paket erzeugen, Recherche, Projekt „Technoform Share Point“ | claude.ai-Projekt „Technoform Share Point“ (Projekt-Docs, Projekt-Memory), Repos, Chat-Suche im Projekt |
| Zweitkonto | `Z` | Power Apps: kleinere Pakete bauen und Josias beim Einsetzen in Studio führen. Spart Guthaben des Hauptkontos. | **keine** Projekt-Docs, kein Projekt-Memory des Hauptkontos, keine Chats des Hauptkontos. Nur Repos und was Josias hineinkopiert. |

Folge: Alles, was ein Zweitkonto-Chat braucht (Übergabe, Pakete, Status), muss im **Repo** liegen. Rückmeldungen des Zweitkontos kommen über das Repo (`status/EINSETZ_STATUS.md` im Projekt-Repo, `board/NACHRICHTEN.md`) oder über Josias.

## 2. Sitzungsarten

| Art | Kürzel | Anweisungen | Repos | Typische Rolle |
|---|---|---|---|---|
| claude.ai-Chat im Projekt | `CH` | Projektanweisung (`vorlagen/PROJEKTANWEISUNG_Technoform.md`) | nur wenn beim Start verbunden (`add_repo`) | Koordinator, Consultant, Architekt, Diagnose, Bau von Flow-Paketen |
| Claude-Code-Sitzung (Cloud) | `CC` | **keine** Projektanweisung, nur `CLAUDE.md` des Arbeitsordners | die beim Anlegen gewählten Repos | Software-Engineer, Prüfer, Analyse großer Exporte |
| Chat auf dem Zweitkonto | `CH` mit `Z` | Startprompt aus `vorlagen/STARTPROMPT_ZWEITKONTO.md` | wie oben | Einsetz-Begleiter, kleine Pakete |
| Geplante Aufgabe | `GA` | gespeicherter Prompt | wie beim Anlegen | z. B. „Wochenpunkte QM/TM“ (montags 11:05, Projekt-Doc `claude/Wochenpunkte_QM_TM_Log.md`) |
| Unteragent / Prüf-Agent | `AG` | Auftrag des aufrufenden Chats | Arbeitsordner des Aufrufers | Prüfer (frischer Kontext) |

## 3. Schreibwege ins Repo

| Weg | Wann | Wie |
|---|---|---|
| **A – Push** | `add_repo` mit `push` hat geklappt bzw. Claude-Code-Sitzung mit Repo | `git pull --rebase`, commit, push |
| **B – Browser** | kein Push, aber ein Browser-Werkzeug ist da (Claude in Chrome / eingebauter Browser, Josias ist bei GitHub angemeldet) | kleine Änderungen direkt im GitHub-Editor (Journal-Block, Register-Zeile, Nachricht). Commit-Nachricht mit Chat-ID. |
| **C – Postausgang** | weder A noch B | Dateien fertig schreiben und (1) Josias als Datei schicken **und** (2) im claude.ai-Projekt unter `claude/POSTAUSGANG/<repo>/<pfad>` ablegen. Der nächste Chat mit Push überträgt sie und löscht den Postausgang. Im Journal „nicht gepusht, liegt im Postausgang“ vermerken. |

**Jeder Chat mit Push prüft beim Start `claude/POSTAUSGANG/`** (falls er die Projekt-Docs sieht) und überträgt Liegengebliebenes.

## 4. Bekannte Zugangsprobleme (belegt 08.12.2026, Chat `H-CH-261208-VERBUND`)
- **Gelöst 08.12. 10:44:** GitHub verknüpft, `add_repo` mit Push klappt für alle fünf Repos. Repo-Namen werden dabei klein geschrieben geklont (z. B. `/home/claude/universal`).
- Bis dahin: `add_repo` meldete „link your GitHub account“ → GitHub ist für das Hauptkonto nicht verknüpft. Laut Josias geht die Verknüpfung nicht ohne Admin (berichtet, Projekt-Memory). Folge: Projekt-Chats können nicht pushen → Weg B oder C. Lösungsweg: GitHub-Verknüpfung über Michael/Admin klären (`wissen/PROBLEME.md` P-0001).
- Ohne Anmeldung lesbar (per `git clone`): Universal, Rundgang, Tischbuchung, IMS-werkzeuge (leer). **Nicht** lesbar: `lieferantenreklas-planung`. **Belegt:** Universal, Rundgang, Tischbuchung, IMS-werkzeuge sind öffentlich, Reklas privat → P-0002.
- Standard-Branches: Rundgang `claude/upbeat-tesla-emx06l`, Tischbuchung `claude/ziel-problematiken-verstehen-vspfp6`, Universal `main`. Lieferantenreklas laut Index 19.10.: Dateien auf `claude/jolly-bohr-qz3d2j`, doppelt verschachtelt, nicht in `main`.
