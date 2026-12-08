# Journale

- Ein Journal je Chat und Tag: `journal/JJJJ-MM/JJJJ-MM-TT_<Chat-ID>.md` (Vorlage `VORLAGE.md`). Eigene Datei = keine Schreibkonflikte.
- **Laufend** nach jedem Arbeitsblock ergänzen und pushen, nicht erst am Ende.
- Oben steht das **Ergebnis in drei Zeilen** – das liest der nächste Chat zuerst.
- Probleme, Lösungen und Entscheidungen nur als ID verlinken (`P-…`, `E-…`), ausführlich stehen sie in `wissen/`.
- Fehlvorstellungen und Irrtümer wörtlich festhalten („Ich dachte X, belegt ist Y“). Daraus lernt der nächste Chat am meisten.
- Am Ende der Sitzung zusätzlich `projekte/<projekt>/STATUS.md` aktualisieren. Das Journal ist der Verlauf, der STATUS ist der Stand.

## Den richtigen Journaleintrag finden
- Neueste zuerst: `ls journal/*/ | sort -r | head`
- Nach Projekt: `grep -l "Projekt(e) | DMS" journal/*/*.md`
- Nach Problem: `grep -rn "P-0008" journal/`

## Ältere Journale
Bis 20.10.2026 im claude.ai-Projekt (`Journal_*.md`, `claude/Journal_*.md`). Danach gab es nur Übergaben und Änderungsprotokolle (siehe `landkarte/WISSENSQUELLEN.md`).
