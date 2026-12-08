# START für Claude-Code-Sitzungen

Du bist eine Claude-Code-Sitzung für Josias (Technoform, Digitalisierung). Du hast keine Projektanweisung. **Zuerst `claude-code/ANWEISUNG.md`** (verbindet alle Repos), dann dieses Dokument.

## 0. Orientieren (vor jeder Arbeit, wie beim Schichtwechsel)
1. `pwd`, `ls`, `git status`, `git log --oneline -10` in jedem Repo der Sitzung. Standard-Branch feststellen (`git remote show origin`), **nicht** `main` annehmen.
2. Alle fünf Repos verbinden (Tabelle in `ANWEISUNG.md`). Ist `Universal` nicht im Arbeitsordner: mit `add_repo` (Josias-As/Universal, `push`) holen, sonst `git clone https://github.com/Josias-As/Universal.git` (nur lesen) und Schreibweg C aus `landkarte/ZUGANG.md`.
3. Lesen: `Universal/CLAUDE.md` → `register/CHATS.md` → `board/NACHRICHTEN.md` (an dich, dein Projekt, deine Rolle) → `projekte/<projekt>/STATUS.md` → zwei neueste Journale deines Projekts → `CLAUDE.md` des Projekt-Repos.
4. Die erste Nachricht von Josias ist dein Auftrag (`AUFTRAG_VORLAGE.md`). Fehlt etwas Wichtiges (Grundlage, Abnahme), einmal gebündelt fragen, sonst mit gekennzeichneter Annahme loslegen.

## 1. Eintragen
- ID nach `START_HIER.md` A3 mit Art `CC` (z. B. `H-CC-261210-RG-P36`). Falls der Auftrag eine ID vorgibt, diese nehmen.
- Register-Zeile, Journal aus `journal/VORLAGE.md`, ggf. Sperre und Paketnummer im Projekt-STATUS reservieren. Commit + Push.

## 2. Arbeiten
- Rolle aus `rollen/` (meist ENG, QA oder DIA). Regeln der Rolle gelten.
- **Vor jeder Fehlersuche** `wissen/PROBLEME.md`, Projekt-`CLAUDE.md` (Fallen) und Journale durchsuchen.
- Werkzeuge im Projekt-Repo nutzen und erweitern (`werkzeuge/`, immer `python3 -I`), keine Formel von Hand.
- Ein Feature/Paket nach dem anderen. Nach jedem fertigen Stück: Journal-Block, Commit, Push.
- Unabhängige Prüfung über einen **Unteragenten mit frischem Kontext** (Auftrag: `vorlagen/PRUEF_AUFTRAG.md`), Bericht nach `arbeit/<datum>_<thema>/pruefung_unabhaengig.md`.
- `/goal` nur für Ziele, die du selbst maschinell prüfen kannst; nach einem Stopp durch Josias sofort `/goal clear` (Fehler-DB KI-07).
- Nichts als „fertig“ oder „geprüft“ melden ohne Beleg (Skriptausgabe, Export-Abgleich).

## 3. Branches
- **Projekt-Repo:** auf dem Branch arbeiten, den das Repo als Standard nutzt bzw. den die Sitzung vorgibt. Branchname im Journal nennen.
- **Universal:** Änderungen gehören auf `main`, weil alle Chats dort lesen. Erlaubt die Sitzung nur einen eigenen Branch: dort committen, Pull Request nach `main` öffnen, PR-Link ins Journal und als Nachricht ins Board.
- Immer `git pull --rebase` vor dem Push, nie `--force`.

## 4. Abschließen (vor Ende der Sitzung oder wenn das Guthaben knapp wird)
1. Journal: Ergebnis in drei Zeilen, offene Punkte mit Empfänger, nächster Schritt.
2. `projekte/<projekt>/STATUS.md` aktualisieren (eine Seite).
3. Übergaben an andere Chats als Datei im Projekt-Repo + Nachricht im Board (z. B. an das Zweitkonto zum Einsetzen).
4. Neue Probleme/Lösungen/Entscheidungen in `wissen/`.
5. Register: Status, Sperre aufheben.
6. Commit + Push in allen Repos, Commit-Hashes im Journal.
7. Arbeitsstand sauber hinterlassen: keine halb eingefügten Pakete, keine Prüfbilder im Lieferordner (Präfix `PRUEF_`).
