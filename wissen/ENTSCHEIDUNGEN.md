# Entscheidungen (projektübergreifend, ab 08.12.2026)

Form: leichtgewichtige Entscheidungsprotokolle (Kontext, Entscheidung, Folgen). Eine Entscheidung wird nie gelöscht. Ändert sie sich, kommt ein neuer Eintrag, der alte bekommt `ersetzt durch E-nnnn`.
Nur echte Entscheidungen (von Josias, Julia, Fachbereich oder bewusst getroffen), keine Vorschläge. Vorschläge → `Status: vorgeschlagen`.

Projektspezifische Entscheidungslisten bleiben, wo sie sind:
- Lieferantenreklas: `05_ENTSCHEIDUNGSVORLAGE.md` (D1–D18) im Repo `lieferantenreklas-planung` (einzige Liste dafür)
- Rundgang: `CLAUDE.md` §5 („Entscheidungen Josias …“) und `arbeit/*/ANTWORTEN_JOSIAS.md`
- Tischbuchung: `CLAUDE.md` §5a, `arbeit/2026-10-08_Interview/ANTWORTEN.md`
- DMS: Änderungsprotokolle und Zielbild in den Projekt-Docs

Vorlage
```
### E-nnnn · <Titel> · <Projekt/alle> · Status: angenommen | vorgeschlagen | ersetzt durch E-…
- **Datum / wer:** …
- **Kontext:** warum musste entschieden werden
- **Entscheidung:** …
- **Folgen:** was leichter, was schwerer wird
- **Quelle:** Chat-ID, Datei
```

---

### E-0001 · Universal ist die Wissenszentrale aller Chats · alle · Status: angenommen
- **Datum / wer:** 08.12.2026, Auftrag Josias an `H-CH-261208-VERBUND`
- **Kontext:** Wissen lag an fünf Orten (Projekt-Docs, Vault, Repos, Memory, Chats), Chats wussten nichts voneinander, Journale seit 20.10. nicht mehr geführt, Claude Code und Zweitkonto sehen keine Projekt-Docs.
- **Entscheidung:** Universal enthält Register, Nachrichten, Problemlog, Entscheidungen, Status je Projekt, Journale, Rollen, Vorlagen. Projekt-Repos behalten Details und verweisen auf Universal.
- **Folgen:** + ein Einstieg für alle Sitzungsarten, Wissen überlebt Komprimierung. − Jeder Chat muss Universal verbinden können (siehe P-0001); Disziplin beim Schreiben nötig.
- **Quelle:** `journal/2026-12/2026-12-08_H-CH-261208-VERBUND.md`

### E-0002 · Chat-ID-Schema `<Konto>-<Art>-<JJMMTT>-<THEMA>` · alle · Status: angenommen
- **Datum / wer:** 08.12.2026, `H-CH-261208-VERBUND` im Auftrag von Josias
- **Entscheidung:** Siehe `START_HIER.md` A3. Chat-Titel beginnt mit der ID.
- **Folgen:** Chats sind über Register, Journale, Commits und Chat-Suche auffindbar.

### E-0003 · Journale gehören ins Repo, nicht mehr in Projekt-Docs · alle · Status: angenommen
- **Datum / wer:** 08.12.2026, `H-CH-261208-VERBUND` im Auftrag von Josias
- **Entscheidung:** Neue Journale unter `journal/JJJJ-MM/JJJJ-MM-TT_<ID>.md`, ein Journal je Chat und Tag. Alte Journale bleiben in den Projekt-Docs (Archiv).
- **Folgen:** + für alle Sitzungsarten lesbar, keine Schreibkonflikte. − Projekt-Chats ohne Push brauchen Weg B/C.
