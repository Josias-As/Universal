# STATUS Vorsorge / Betriebsarzt

**Stand:** 08.12.2026 · **Quelle:** Projekt-Doc `claude/Baustand_Vorsorge_Betriebsarzt1_2026-11-17.md` (17.11., berichtet) · **Gepflegt von:** H-CH-261208-VERBUND (Erstanlage)

**Datenschutz:** Gesundheitsdaten. Keine Inhalte, Namen oder Exporte in Repos oder Journale. Josias greift nicht auf Inhalte zu.

## Stand
- Website `/sites/Betriebsarzt1` (mit 1). Listen `Settings`, `ExamTypes`, `ExamRules`, `Cases`, `MailTemplates` sowie Bibliotheken `Import`, `Scripts`, `Certificates` angelegt und per REST geprüft.
- Konzept v2 der Flows liegt vor; technische Korrekturen vom 17.11. noch nicht ins Konzept eingearbeitet.

## Offen
1. Office Script für den Import (erkennt Untersuchungsspalten über `ExamTypes`).
2. Flow VS-01 Import bauen, mit anonymisiertem Export testen.
3. `TestRecipient`-Standardwert entfernen, `Settings`-Eintrag per REST prüfen.
4. Fachliche Fragen an die Kollegin (Erstvorsorge, Personio-Pflege, Fälligkeit Angebote, Eigentümerkonto, Betriebsrat).
