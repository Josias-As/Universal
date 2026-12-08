# Landkarte: Projekte, Zusammenhänge, Chats

Stand: 08.12.2026 · Wegweiser, kein Beleg. Den aktuellen Stand je Projekt hat `projekte/<projekt>/STATUS.md`.

## 1. Rahmen
- **Technoform** (Kunststoffprofile), Abteilung Digitalisierung. Josias ist Werkstudent (Wirtschaftsinformatik) und **einziger technischer Umsetzer**. Er fügt Formeln selbst in Power Apps Studio ein und importiert Flows selbst. Claude ändert Apps, Listen und produktive Flows nicht selbst.
- **Plattform:** Microsoft 365 / SharePoint Online (`technoformgroup.sharepoint.com`), Power Apps (Umgebung „Personal Productivity“), Power Automate mit Premium, **kein Dataverse**. DLP-Richtlinie „001 Personal Productivity DLP“ blockiert u. a. „Power Automate Management“.
- **Hub:** Die SharePoint-Website **IMS+** (`/sites/IMSKonzept`) ist das Dach für DMS, Rundgänge und Hilfeseiten.
- **Kostenfokus:** SharePoint statt Dataverse, Standard statt Premium, solange es ohne echte Nachteile geht.
- **Rechte/Tenant:** Michael (IT) beauftragt, der externe Dienstleister NHN setzt um. Admin-Themen liegen auf dem kritischen Pfad.

## 2. Übersicht

```mermaid
flowchart TB
  subgraph Plattform["Microsoft 365 / SharePoint (technoformgroup)"]
    IMS["IMS+ Hub-Website /sites/IMSKonzept"]
    DMS["IMS+ / DMS<br/>Bibliothek Dokumentenmanagementsystem<br/>Freigabe-Flow QM→TM, KI-Prüfsystem"]
    RG["Rundgang-App<br/>DEV + Builder, Listen RG_*"]
    TB["Tischbuchung<br/>Desktop + Handy, Listen Tische/Tischbuchungen"]
    REK["Lieferantenreklas<br/>(Planung)"]
    VOR["Vorsorge / Betriebsarzt<br/>/sites/Betriebsarzt1"]
    KLEIN["Kleine Flows<br/>Kalibrierung, Auscheck-Erinnerung"]
    ENTRA["Entra-Gruppen / Rechte<br/>(Querschnitt)"]
  end
  IMS --> DMS
  IMS --> RG
  ENTRA -.-> DMS & RG & TB & REK
  TB -. Lehren, Fehler-DB, Bau/Einsetz-Muster .-> RG
  TB -. Lehren G1–G13, Regeln .-> REK
  RG -. Generator-Muster .-> DMS
  DMS -. Paket per Skript, Prüfkern .-> VOR

  subgraph Wissen["Wo das Wissen liegt"]
    U["Repo Universal<br/>(Wissenszentrale)"]
    RRG["Repo Rundgang-DEV-…"]
    RTB["Repo tischbuchung-app"]
    RREK["Repo lieferantenreklas-planung"]
    RIMS["Repo IMS-werkzeuge"]
    PD["claude.ai-Projekt<br/>Technoform Share Point (Docs)"]
  end
  RG --- RRG
  TB --- RTB
  REK --- RREK
  DMS --- RIMS
  DMS --- PD
  VOR --- PD
  U --- RRG & RTB & RREK & RIMS & PD
```

## 3. Projekte

| Projekt | Zweck | Stand (Kurz) | Wissen liegt in | Kontakte |
|---|---|---|---|---|
| **IMS+ / DMS** | Dokumentenmanagement auf SharePoint: Freigabe QM → TM per Flow, Fußzeilen, Archiv, Metadaten-Erhalt, **KI-Prüfsystem** (Formalprüfung, KI-Rechtschreibung, Feedback-Wissensbasis) | **live seit ca. 13.10.** Freigabe-Flow v5.1b/v5.2 (Selbstheilung) in Arbeit, KI-Aufruf scheitert an fehlenden Copilot-Credits | Projekt-Docs `claude/` (Änderungsprotokolle, Briefing Problemkatalog 07.12., Übergabe 07.12.), Skripte in Projekt-Docs `claude/tools/` → sollen nach **IMS-werkzeuge** | Julia, QM (Arend, Franziska), TMs, Michael, Geschäftsführer |
| **Tischbuchung** | GoBright-Ersatz: Tische buchen, einchecken, Grundriss OG/UG; Desktop- und Handy-App | **live seit 14.10.** Abgestimmte Pakete P0–P4 (Design, Nachtrag 5, Für andere buchen v2, Nachtrag 6 v2) teils eingefügt (Stand 13.11.) | Repo `tischbuchung-app` (`CLAUDE.md`, `arbeit/`, `werkzeuge/`), Fehler-DB in Projekt-Docs | Julia, Michael |
| **Rundgang-App** | Nachbau der MoreApp-Rundgänge (Haustechnik, Infrastruktur, Legionellen, Gefahrstoffschränke, Brandschutz) als App „Rundgang DEV“ + „Rundgang Builder“, eingebunden in IMS+ | Pakete bis 35 eingebaut, 31/32 Tests offen, Builder-Export 04.12. abgeglichen; Brandschutz-Kategorie im Entwurf | Repo `Rundgang-DEV-…` (`CLAUDE.md`, `status/EINSETZ_STATUS.md`, `pakete/`, `werkzeuge/`) | Eduard (Builder-Nutzer, Schulung), Julia |
| **Lieferantenreklas** | Power App für Reklamationen an Lieferanten/Dienstleister, BC-Daten über Fabian | Planung fertig (19.10.), Entscheidungen D1–D18 offen, **Bau nicht begonnen** | Repo `lieferantenreklas-planung` (Branch `claude/jolly-bohr-qz3d2j`), Projekt-Docs `claude/INDEX_Lieferantenreklas_…` | QM, Fabian, Michael, Julia |
| **Vorsorge / Betriebsarzt** | Arbeitsmedizinische Vorsorge für People: Import Personio-Export, Angebote/Einladungen, Bescheinigungen; strenge Datensparsamkeit | Listen auf `/sites/Betriebsarzt1` angelegt und geprüft (17.11.), Import-Skript und Flows offen | Projekt-Docs (`Konzept_v2_Vorsorge…`, `Baustand_Vorsorge…`) | Kollegin People, Betriebsarzt |
| **Kleine Flows** | Kalibrier-Erinnerung, Auscheck-Erinnerung DMS | Baustand unklar | Projekt-Docs `claude/Flow_*` | – |
| **Entra-Gruppen / Rechte** | Gruppen Alle, TM, Reklas, Rundgänge (QM/People/Admins ohne eigene Gruppe) | Vorschlag an Michael | Memory, Projekt-Docs | Michael, NHN |
| **SharePoint-Hilfe-Hub** | Tutorials/Anleitungen auf IMS+, DMS-Tutorialvideos | Idee/teilweise | Memory | – |

## 4. Wie die Projekte zusammenhängen
1. **Eine Plattform, dieselben Fallen.** Power-Fx-Locale, Delegation, stille SharePoint-Fehler, `validateUpdateListItem`, Datumsformate: eine Lösung aus einem Projekt gilt fast immer auch für die anderen. Deshalb gibt es **ein** Problemlog (`wissen/PROBLEME.md`) für alle.
2. **IMS+ ist das Dach.** DMS und Rundgänge liegen unter IMS+. Rechte (Entra-Gruppen), Navigation und Hilfeseiten betreffen beide.
3. **Tischbuchung war die Lernschule.** Aus ihr stammen die Fehler- und Lösungsdatenbank (G1–G13, 48 Regeln), das Bau-/Einsetz-Muster mit zwei Konten und der Generator-Ansatz („keine Formel von Hand“). Rundgang und DMS-Flow-Pakete bauen darauf auf. Lieferantenreklas soll es vor dem ersten Steuerelement übernehmen.
4. **Paket-Bau per Skript** ist das gemeinsame Muster: Export lesen → maschinell ändern → maschinell prüfen → unabhängig prüfen → Josias setzt ein → neuer Export → Abgleich. Gilt für Power Apps (Rundgang, Tischbuchung) und für Flows (DMS, Vorsorge).
5. **Gemeinsame Engpässe:** Michael/NHN (Rechte, Lizenzen, Credits, Azure), Josias als einziger Umsetzer, Guthaben der Claude-Konten.
6. **Live-Systeme:** DMS und Tischbuchung sind produktiv. Tests dort nur über Kopien, Testbibliothek („Test Bib“) bzw. Testdatensätze.

## 5. Wie die Chats zusammenarbeiten (Muster aus dem Projekt)

| Rolle im Ablauf | Wer | Typisch |
|---|---|---|
| Planer-/Projekt-Chat | Hauptkonto, claude.ai-Projekt | Anforderungen klären, Entscheidungen, Briefings für andere Chats schreiben |
| Engineering-/Bau-Chat | Hauptkonto, meist Claude Code mit Repo | Export analysieren, Pakete maschinell erzeugen, prüfen |
| Einsetz-Chat | **Zweitkonto** | Josias Schritt für Schritt durch Studio führen, kleine Pakete, Status ins Repo |
| Prüf-Agent | Unteragent des Bau-Chats | unabhängige Prüfung mit frischem Kontext |
| Wochenpunkte | geplante Aufgabe montags 11:05 | QM/TM-Punkte aus dem Log ergänzen |

Bewährte Schnittstelle: **Übergabedatei statt Gespräch** (`vorlagen/UEBERGABE.md`), Rückmeldung strukturiert (Schritt-ID, Property, wörtlicher Fehlertext, was zurückgenommen wurde).
Belegte Kollision: Am 01.12. legten Bau-Chat und Einsetz-Chat gleichzeitig ein „Paket 33“ an (Rundgang). Deshalb jetzt Register mit Sperren und Paketnummern-Reservierung im STATUS.

## 6. Ältere Chats ohne ID (Altbestand, nur zur Orientierung)
Siehe `register/CHATS.md` Abschnitt „Altbestand“.
