# Wo welches Wissen liegt

Stand: 08.12.2026 · Vor jeder Fehlersuche diese Quellen nach Symptom und Fehlertext durchsuchen (`START_HIER.md` B1).

## 1. Projektübergreifend (Universal)
| Quelle | Inhalt |
|---|---|
| `wissen/PROBLEME.md` | Problem- und Lösungslog ab 08.12.2026 (neue Einträge immer hier) |
| `wissen/ENTSCHEIDUNGEN.md` | Entscheidungen ab 08.12.2026 + Verweise auf ältere Entscheidungslisten |
| `journal/` | Sitzungsjournale ab 08.12.2026 |
| `projekte/<projekt>/STATUS.md` | Stand je Projekt |

## 2. claude.ai-Projekt „Technoform Share Point“ (nur Hauptkonto sieht das)
| Doc | Inhalt |
|---|---|
| `claude/01_PROJEKTABSCHLUSS_Fehler_und_Loesungsdatenbank_2026-10-13.md` | **Große Fehler-DB:** 13 Grundursachen G1–G13, ~210 Fehler (SYN, VAR, LOG, DAT, UI, PERF, HAN, DMS, MET, KI, WZ, ORG), 44 Lösungen L-xx, 40 Sackgassen X-xx, 48 Regeln. IDs bleiben gültig. |
| `claude/ClaudeCode_BRIEFING_DMS-Flow_Problemkatalog_2026-12-07.md` | Alle bekannten DMS-Flow-Probleme A–L mit Status (07.12.) |
| `claude/UEBERGABE_Stand_2026-12-07_abends.md` | Neuester DMS/KI-Stand |
| `claude/skill_technoform-power-platform/` | Skill: Arbeitsregeln, Power-Fx-Fallen, Power-Automate/SharePoint-Fallen |
| `claude/RETRO_*.md` | Retros Tischbuchung (13.10.) und KI-Prüfsystem (04.12.) |
| `claude/Ideen_spaetere_Umbauten.md` | Kleine Wünsche für später |
| `claude/Wochenpunkte_QM_TM_Log.md` | QM/TM-Punkte, montags ergänzt |
| `claude/00_INDEX_Projekt_Technoform_SharePoint.md` | Alter Index (Stand 20.10.) |
| `Journal_*.md`, `claude/Journal_*.md` | Alte Journale bis 20.10. |

## 3. Projekt-Repos
| Repo | Fallen/Regeln | Stand |
|---|---|---|
| `Rundgang-DEV-…` | `CLAUDE.md` §4 Formelregeln | `CLAUDE.md` §5, `status/EINSETZ_STATUS.md` |
| `tischbuchung-app` | `CLAUDE.md` §4 Formelregeln, §8 Fehler | `CLAUDE.md` §6/§7 |
| `lieferantenreklas-planung` | `01_LEHREN_FUER_LIEFERANTENREKLAS.md` (R-01…R-31) | `05_ENTSCHEIDUNGSVORLAGE.md` |
| `IMS-werkzeuge` | (im Aufbau) | – |

## 4. Memory
Projekt-Memory (`learnings`, `preferences`, `technoform-projects`) wird automatisch geladen. Es ist Wegweiser und kann veralten (z. B. steht dort noch „DMS pausiert“ in einer alten Kontofassung).

## 5. Suchtipps
- Wörtlichen Fehlertext suchen (z. B. `423`, `HasException`, `Erwarteter Name des Bezeichners`).
- Fehler-DB nach ID-Präfix durchsuchen (`DMS-`, `SYN-`, `X-`).
- Chat-Suche (claude.ai) mit Inhaltswörtern, z. B. `sharedLockId 502`. Chats mit ID im Titel sind leichter zu finden.
