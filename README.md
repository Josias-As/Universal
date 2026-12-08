# Universal

Projektübergreifendes Gedächtnis von Josias (Technoform, Digitalisierung) und **Wissenszentrale aller Claude-Sitzungen**: claude.ai-Chats auf Haupt- und Zweitkonto, Claude-Code-Sitzungen, Prüf-Agenten.

## Für Menschen in 30 Sekunden
- **Wer arbeitet gerade woran?** → `register/CHATS.md`
- **Was ist der Stand eines Projekts?** → `projekte/<projekt>/STATUS.md`
- **Was ist schon gelöst?** → `wissen/PROBLEME.md`
- **Was wurde entschieden?** → `wissen/ENTSCHEIDUNGEN.md`
- **Was ist heute passiert?** → `journal/`
- **Erinnerungen / allgemeine Notizen** → `ERINNERUNGEN.md`, `NOTIZEN.md`

## Für Claude
Zuerst `CLAUDE.md`, dann je nach Sitzungsart `START_HIER.md` (Chats), `claude-code/START.md` (Claude Code) oder `vorlagen/STARTPROMPT_ZWEITKONTO.md` (Zweitkonto).

## Aufbau
| Pfad | Inhalt |
|---|---|
| `CLAUDE.md` | Regeln für alle Sitzungen, Schreibrechte, Wahrheitsreihenfolge |
| `START_HIER.md` | Ablauf Start / während / Ende / lange Chats |
| `landkarte/` | Projekte und Zusammenhänge, Zugang und Konten, Personen, Wissensquellen |
| `rollen/` | 11 Expertenrollen (Koordinator, Consultant, Architekt, Engineer, Einsetz-Begleiter, Prüfer, Diagnose, Recherche, KI, Redaktion, Betrieb) |
| `register/` | Chat-Register mit Sperren |
| `board/` | Nachrichten zwischen Chats |
| `wissen/` | Problem- und Lösungslog, Entscheidungen |
| `projekte/` | STATUS je Projekt (eine Seite) |
| `journal/` | Sitzungsjournale |
| `praeferenzen/` | Wie Josias Antworten haben will |
| `claude-code/` | Nur für Claude-Code-Sitzungen |
| `vorlagen/` | Projektanweisung, Startprompt Zweitkonto, Übergabe, Prüfauftrag |

## Projekt-Repos
> **Claude-Code-Sitzung ohne Projektanweisung?** Deine Anweisung steht in `Josias-As/Universal` → [`claude-code/ANWEISUNG.md`](https://github.com/Josias-As/Universal/blob/main/claude-code/ANWEISUNG.md). Zuerst alle fünf Repos verbinden: `Universal`, `Rundgang-DEV-More-App-reverse-engeneering`, `tischbuchung-app`, `lieferantenreklas-planung`, `IMS-werkzeuge` (alle unter `Josias-As`).

- [Rundgang-DEV-More-App-reverse-engeneering](https://github.com/Josias-As/Rundgang-DEV-More-App-reverse-engeneering) – Rundgang-App DEV + Builder
- [tischbuchung-app](https://github.com/Josias-As/tischbuchung-app) – Tischbuchung Desktop + Handy
- [lieferantenreklas-planung](https://github.com/Josias-As/lieferantenreklas-planung) – Lieferantenreklas
- [IMS-werkzeuge](https://github.com/Josias-As/IMS-werkzeuge) – IMS+/DMS: Flow-Bauskripte, Prüfskripte

Projektspezifisches (Formeln, Flows, Exporte) gehört ins jeweilige Projekt-Repo. Universal verweist darauf.
