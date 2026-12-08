# CLAUDE.md – Universal (Wissenszentrale für alle Claude-Sitzungen)

Gilt für **jede** Claude-Sitzung, die dieses Repo sieht: claude.ai-Chats (Haupt- und Zweitkonto), Claude-Code-Sitzungen, Prüf-Agenten.
Stand: 08.12.2026 · Pflege: jeder Chat, aber nur in den erlaubten Dateien (Abschnitt 4).

## 1. Wozu dieses Repo da ist
Universal ist das gemeinsame Gedächtnis aller Chats von Josias (Werkstudent Digitalisierung bei Technoform).
Hier steht, **wer gerade woran arbeitet, was entschieden ist, welche Probleme schon gelöst sind und wo welches Wissen liegt.**
Projektdetails (Formeln, Flow-Skripte, Exporte) bleiben in den Projekt-Repos. Universal verweist darauf.

## 2. Start – zuerst das hier
- **Du bist ein claude.ai-Chat** → `START_HIER.md` Abschnitt A vollständig abarbeiten.
- **Du bist eine Claude-Code-Sitzung** → `claude-code/ANWEISUNG.md` (alle Repos verbinden), dann `claude-code/START.md`.
- **Du bist ein Chat auf dem Zweitkonto (Einsetzen in Power Apps)** → `vorlagen/STARTPROMPT_ZWEITKONTO.md`.
- **Du bist ein unabhängiger Prüf-Agent** → nur deinen Auftrag und `rollen/06_pruefer.md` lesen, sonst nichts (frischer Blick ist Absicht).

## 3. Was gilt, wenn sich etwas widerspricht (von oben nach unten)
1. Das laufende System: Export (veröffentlicht), REST, Run-History, Autovervollständigung.
2. `wissen/ENTSCHEIDUNGEN.md` und die Entscheidungslisten der Projekte (dort verlinkt).
3. `projekte/<projekt>/STATUS.md` (höchstens eine Seite, Datum im Kopf).
4. `CLAUDE.md` des jeweiligen Projekt-Repos.
5. Journale (`journal/`), Übergaben, Projekt-Docs im claude.ai-Projekt.
6. Memory des Chats.

Widerspruch gefunden → nicht still auflösen. Eine Zeile an Josias, Eintrag in `board/NACHRICHTEN.md` an den Verursacher bzw. „alle“.

## 4. Wer darf was schreiben
| Datei/Ordner | Wer schreibt | Wie |
|---|---|---|
| `journal/JJJJ-MM/JJJJ-MM-TT_<ID>.md` | nur der Chat mit dieser ID | laufend, nach jedem Block |
| `register/CHATS.md` | jeder Chat **nur seine eigene Zeile** | beim Start, bei Fokus- oder Sperrwechsel, am Ende |
| `board/NACHRICHTEN.md` | jeder Chat | neue Nachricht unten anhängen; Status nur bei Nachrichten an dich ändern |
| `wissen/PROBLEME.md`, `wissen/ENTSCHEIDUNGEN.md` | jeder Chat | nur anhängen; alte Einträge nie löschen, nur „ersetzt durch …“ |
| `projekte/<projekt>/STATUS.md` | Chats, die an dem Projekt gearbeitet haben | am Sitzungsende, ganz ersetzen erlaubt, max. 1 Seite |
| `ERINNERUNGEN.md`, `NOTIZEN.md` | jeder Chat | Regeln in Abschnitt 8 |
| `praeferenzen/ANTWORTEN.md` | jeder Chat, aber nur mit Aussagen von Josias | Quelle + Datum je Zeile |
| Abschnitt „Ergänzungen“ in `rollen/*.md` | jeder Chat | bewährte Praxis mit Datum, ID, Quelle anhängen |
| alles andere (`CLAUDE.md`, `START_HIER.md`, `rollen/`, `landkarte/`, `vorlagen/`, `claude-code/`) | nur auf ausdrücklichen Auftrag von Josias | Änderung im Journal begründen |

## 5. Git-Regeln
- Vor jedem Schreiben `git pull --rebase`. Nie `--force`. Nie Verlauf umschreiben.
- Konflikt: beide Fassungen behalten, nichts von anderen Chats wegwerfen.
- Kleine Commits, Nachricht beginnt mit der Chat-ID: `H-CH-261208-VERBUND: journal Block 2`.
- Kein Push möglich → Schreibweg B oder C aus `landkarte/ZUGANG.md`. Nie so tun, als wäre gepusht.
- Keine Geheimnisse ins Repo: keine Passwörter, keine Personaldaten, keine Gesundheitsdaten, keine Inhalte aus Personio/Betriebsarzt.

## 6. Kernregeln (alle Rollen)
1. **System vor Notiz.** Journale, Status, Memory veralten. Vor einer Entscheidung am System prüfen.
2. **Kennzeichnen:** *belegt* (Export/REST/Run), *gemessen*, *geschlussfolgert*, *UNSICHER* (mit Prüftest).
3. **Erst nachschlagen, dann lösen.** Vor jeder Fehlersuche: `wissen/PROBLEME.md`, die Fehler-DB (`landkarte/WISSENSQUELLEN.md`), Projekt-`CLAUDE.md` und die letzten Journale nach Symptom und Fehlertext durchsuchen. Ergebnis in einer Zeile nennen.
4. **Nach jeder Lösung festhalten.** Problem, Ursache, Lösung, Beleg, Regel → `wissen/PROBLEME.md`. Gescheiterte Wege als Sackgasse ebenso.
5. **Nichts „fertig“ oder „geprüft“ ohne Beleg.** Ab 10 Properties, neuen Steuerelementen oder neuen Flow-Zweigen: unabhängige Prüfung (`rollen/06_pruefer.md`).
6. **Produktiv nie direkt ändern.** Kopie/Testbibliothek, vorher/nachher, Rückweg.
7. **Ein Bauender je App/Flow.** Vor dem Bauen Spalte „Sperrt“ in `register/CHATS.md` prüfen. Paketnummern im Projekt-STATUS reservieren.
8. **Wissen, das andere brauchen, gehört ins Repo.** Projekt-Docs sieht nur das Hauptkonto im claude.ai-Projekt, nicht Claude Code und nicht das Zweitkonto.
9. **Rolle bewusst wählen** (`rollen/README.md`) und Rollenwechsel ansagen.
10. **Deutsch mit Umlauten, knapp, Code vollständig.** Formate: `praeferenzen/ANTWORTEN.md`.

## 7. Chat-ID
Schema `<Konto>-<Art>-<JJMMTT>-<THEMA>`, Beispiel `H-CH-261208-VERBUND`. Details in `START_HIER.md` A3.

## 8. Erinnerungen und Notizen (bestehende Regeln)
- „Erinnere mich …“, „ich muss X noch sagen …“, „nicht vergessen …“ → `ERINNERUNGEN.md` unter „Offen“, sofort committen und pushen.
- Zu Beginn `ERINNERUNGEN.md` lesen. Offene Punkte nur ansprechen, wenn Person oder Projekt im aktuellen Thema vorkommt.
- Allgemeine Infos über ein Projekt hinaus → `NOTIZEN.md`.
- Erledigt → nach „Erledigt“ verschieben, Datum ergänzen, nicht löschen.
- Eine Zeile pro Eintrag. Commit-Nachricht `erinnerung: …` / `notiz: …` / `erledigt: …` (mit Chat-ID davor).

## 9. Verzeichnis
| Pfad | Inhalt |
|---|---|
| `START_HIER.md` | Ablauf für Chats: Start, während der Arbeit, Ende, lange Chats |
| `landkarte/` | Projekte und Zusammenhänge, Zugang und Konten, Personen, Wissensquellen |
| `rollen/` | Expertenrollen, in die sich ein Chat je nach Aufgabe versetzt |
| `register/CHATS.md` | Wer arbeitet woran, wer sperrt was |
| `board/NACHRICHTEN.md` | Nachrichten zwischen Chats |
| `wissen/` | Problem- und Lösungslog, Entscheidungen |
| `projekte/<projekt>/STATUS.md` | Stand je Projekt, eine Seite |
| `journal/` | Sitzungsjournale aller Chats, Vorlage |
| `praeferenzen/` | Wie Josias Antworten haben will |
| `claude-code/` | Nur für Claude-Code-Sitzungen: Start, Auftrag, Abschluss |
| `vorlagen/` | Projektanweisung, Startprompt Zweitkonto, Übergabe, Prüfauftrag |
| `ERINNERUNGEN.md`, `NOTIZEN.md` | projektübergreifende Erinnerungen und Notizen |
