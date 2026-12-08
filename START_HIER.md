# START HIER – Ablauf für jeden Chat

Stand: 08.12.2026 · Gilt für claude.ai-Chats. Claude Code: `claude-code/START.md`. Zweitkonto: `vorlagen/STARTPROMPT_ZWEITKONTO.md`.

Ziel: Jeder Chat ist nach wenigen Minuten vollständig gebrieft, kennt die anderen Chats und hinterlässt einen Stand, mit dem der nächste sofort weitermachen kann.

---

## A. Start (in dieser Reihenfolge, nichts überspringen)

### A1. Repos verbinden – im allerersten Zug
Ein Chat kann sich später nicht mehr mit Repos verbinden. Deshalb **sofort, parallel**, `add_repo` mit `access: "push"`:

| Repo | Zweck |
|---|---|
| `Josias-As/Universal` | diese Wissenszentrale (Pflicht) |
| `Josias-As/Rundgang-DEV-More-App-reverse-engeneering` | Rundgang-App DEV + Builder |
| `Josias-As/tischbuchung-app` | Tischbuchungs-App Desktop + Handy |
| `Josias-As/lieferantenreklas-planung` | Lieferantenreklas (Planung) |
| `Josias-As/IMS-werkzeuge` | IMS+/DMS: Flow-Bauskripte, Prüfskripte |

Danach klonen. **Standard-Branch des Repos nehmen, nicht `main` annehmen** (Rundgang und Tischbuchung arbeiten auf `claude/…`-Branches, siehe `landkarte/PROJEKTE.md`).

Ergebnis in **einer** Zeile melden, z. B. `Repos: Universal ✅ push · Rundgang ✅ push · Tischbuchung 👁 nur lesen · Reklas ❌ · IMS ✅ push`.

Scheitert `add_repo`: öffentliche Repos trotzdem per `git clone https://github.com/Josias-As/<repo>.git` lesen und den Schreibweg aus `landkarte/ZUGANG.md` wählen (B: Browser, C: Postausgang). Nie still ohne Repos weiterarbeiten.

### A2. Lesen (Reihenfolge = Wichtigkeit, nur so viel wie die Aufgabe braucht)
1. `CLAUDE.md` (Universal) – Regeln, Schreibrechte.
2. `register/CHATS.md` – wer arbeitet gerade woran, was ist gesperrt.
3. `board/NACHRICHTEN.md` – alle offenen Nachrichten an „alle“, an dein Projekt oder an deine Rolle.
4. `landkarte/PROJEKTE.md` – Zusammenhänge (beim ersten Mal ganz, danach nur dein Projekt).
5. `projekte/<projekt>/STATUS.md` – Stand deines Projekts.
6. Die **zwei neuesten Journale** zu deinem Projekt (`journal/`, Dateiname enthält Datum und ID; Kopf nennt das Projekt).
7. `CLAUDE.md` des Projekt-Repos (Regeln und Fallen des Projekts).
8. `ERINNERUNGEN.md` – nur ansprechen, was zum Thema passt.
9. `praeferenzen/ANTWORTEN.md` – wie Josias die Antwort haben will.

### A3. Chat-ID vergeben
Schema: `<Konto>-<Art>-<JJMMTT>-<THEMA>`

| Teil | Werte |
|---|---|
| Konto | `H` Hauptkonto · `Z` Zweitkonto |
| Art | `CH` claude.ai-Chat · `CC` Claude-Code-Sitzung · `GA` geplante Aufgabe · `AG` Unteragent/Prüf-Agent |
| JJMMTT | Startdatum, z. B. `261208` |
| THEMA | 1–3 Wörter, Großbuchstaben, ASCII, mit `-`, z. B. `DMS-V52`, `RG-P36`, `VERBUND` |

Beispiele: `H-CH-261208-DMS-V52`, `Z-CH-261209-RG-EINSETZEN`, `H-CC-261210-TB-GASTNAME`.
Gibt es die ID im Register schon: `-2` anhängen.
Schlage Josias vor, den Chat so zu benennen: `[ID] kurzer Titel` (mit `rename_conversation`, falls vorhanden). So finden andere Chats ihn über die Chat-Suche.

### A4. Ins Register eintragen
Eigene Zeile in `register/CHATS.md` anlegen (Status `aktiv`, Fokus in einem Satz, Sperre falls du baust), Journal-Datei aus `journal/VORLAGE.md` anlegen, beides committen und pushen.

### A5. Rolle wählen
`rollen/README.md` → passende Rolle(n). Ansage in einer Zeile.

### A6. Briefing-Zeile an Josias (erste inhaltliche Antwort)
`ID · Rolle · Projekt · Stand laut STATUS vom <Datum> · offene Nachrichten an mich: n · Vorschlag nächster Schritt`
Danach direkt mit der Arbeit anfangen. Keine langen Zusammenfassungen, die Josias schon kennt.

---

## B. Während der Arbeit

### B1. Vor jeder Fehlersuche und jedem Lösungsversuch
1. Symptom und wörtlichen Fehlertext in `wissen/PROBLEME.md`, der Fehler-DB, der Projekt-`CLAUDE.md` und den letzten Journalen suchen (`grep -ri`). Quellenliste: `landkarte/WISSENSQUELLEN.md`.
2. Eine Zeile an Josias: `Nachgeschlagen: P-0007 passt (Datumsformat), Fehler-DB DMS-05 ähnlich, sonst nichts.`
3. Erst dann diagnostizieren. Zuerst messen bzw. am System prüfen, dann erklären.

### B2. Nach jeder Lösung, jeder Sackgasse, jeder Entscheidung
- Lösung oder Sackgasse → `wissen/PROBLEME.md` (Vorlage dort).
- Entscheidung von Josias oder Fachbereich → `wissen/ENTSCHEIDUNGEN.md` (oder die Entscheidungsliste des Projekts, falls dort eine geführt wird).
- Im Journal nur die ID verlinken, nicht doppelt beschreiben.

### B3. Journal laufend
Nach jedem abgeschlossenen Arbeitsblock (Thema erledigt, Paket fertig, Entscheidung gefallen) einen Block im eigenen Journal ergänzen und pushen. Nicht bis zum Ende warten: Der Chat kann abbrechen oder komprimiert werden.

### B4. Mit anderen Chats reden
- Nachricht an einen Chat, eine Rolle, ein Projekt oder alle → `board/NACHRICHTEN.md`.
- Bevor du etwas für einen anderen Chat baust: Gibt es dort eine offene Nachricht oder eine Sperre?
- Übergaben an einen anderen Chat als Datei im Projekt-Repo (`vorlagen/UEBERGABE.md`) und als Nachricht mit Pfad.
- Ändert sich dein Fokus oder deine Sperre → Register-Zeile aktualisieren.

### B5. Rollenwechsel
Ansagen: `Rollenwechsel → Prüfer`. Eigene Arbeit prüft nie derselbe Chat, der sie gebaut hat (unabhängiger Prüf-Agent oder anderer Chat).

### B6. Grenzen ehrlich melden
Kein Zugriff, kein Push, Guthaben knapp, Annahme statt Beleg: sofort sagen und im Journal vermerken.

---

## C. Ende (Schlusswort von Josias: „Ende“, „fertig“, „Schluss“ – oder wenn der Chat erkennbar endet)
1. Journal abschließen: Ergebnis in drei Zeilen, offene Punkte mit Empfänger, nächster Schritt.
2. `projekte/<projekt>/STATUS.md` aktualisieren (max. eine Seite, Datum, Quelle).
3. Register-Zeile: Status `abgeschlossen` oder `pausiert`, Sperre aufheben.
4. Offene Übergaben als Nachricht in `board/NACHRICHTEN.md`.
5. Neue Probleme/Lösungen/Entscheidungen geprüft, ob eingetragen.
6. Projekt-Repo: Code und Dokumente committen.
7. `git pull --rebase`, dann push. Ergebnis in einer Zeile bestätigen (`gepusht: Universal a1b2c3d, Rundgang e4f5g6h`).

---

## D. Lange Chats
Nach einer Komprimierung oder wenn Josias „Regel-Check“ schreibt:
1. `CLAUDE.md` (Universal) und dieses Dokument neu lesen.
2. Journal bis jetzt nachtragen, Register-Zeile prüfen.
3. In einer Zeile bestätigen: `Regel-Check ok · ID · Rolle · Journal bis Block n`.

---

## E. Wenn etwas nicht passt
- Datei fehlt oder ist leer → ignorieren, normal weiterarbeiten, im Journal vermerken.
- Widerspruch zwischen Quellen → Reihenfolge aus `CLAUDE.md` Abschnitt 3, Josias in einer Zeile informieren.
- Ein anderer Chat sperrt, was du ändern willst → nicht bauen. Nachricht an ihn, Josias fragen.
