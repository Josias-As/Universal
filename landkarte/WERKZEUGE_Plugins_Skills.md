# Plugins, Skills und Konnektoren für Josias – Analyse v2 (08.12.2026)

Erweitert `claude/Anleitung_Skills_einbauen_2026-11-17.md` (Projekt-Doc). Grundlage: Katalog-Suche am 08.12.2026 im claude.ai-Plugin-Verzeichnis und im Konnektor-Verzeichnis, Chat H-CH-261208-VERBUND. Kennzeichnung: **belegt** = im Katalog gesehen, **geschlussfolgert** = Einschätzung.

## 0. Was sich seit dem 17.11. geändert hat
- Du hast für kurze Zeit **Admin-Rechte in Claude** (nicht im Microsoft-Tenant). Damit lassen sich Plugins, Skills und Konnektoren für die Organisation freischalten. Tenant-Zugriffe (Azure CLI, Coauthoring, Dataverse-Rollen) brauchen weiterhin Michael.
- GitHub ist seit heute verknüpft (Universal P-0001).
- Das Verzeichnis enthält jetzt offizielle Anthropic-Plugins für Wissensarbeit und ein **Microsoft-Docs-Plugin** (deckt Abschnitt F der alten Anleitung ab).
- Ein Plugin bündelt Skills, Befehle und teils Konnektoren. **Reichweite** im Katalog: `contained` = nur Anleitungen/Skills, `remote` = bringt Konnektoren mit (Daten verlassen Claude nur, wenn du den Konnektor verbindest), `privileged` = bringt Hooks/Agenten mit, die automatisch laufen.

## 1. Empfehlung auf einen Blick

| Prio | Plugin | Wofür bei dir | Rolle (Universal) | Reichweite | Risiko |
|---|---|---|---|---|---|
| **A** | **microsoft-docs** (Microsoft) | Microsoft Learn direkt durchsuchen: SharePoint-, Power-Apps-, Power-Automate-Verhalten, Lizenzen. Deine Regel „erst recherchieren, dann testen“. | REC, DIA, ARC | remote (öffentlicher Doku-Server, ohne Anmeldung) | gering |
| **A** | **Engineering** (Anthropic) | `architecture` (Entscheidungen), `debug`, `code-review`, `testing-strategy` (Testbögen), `incident-response` (DMS-Störungen), `deploy-checklist` (Go-Live), `documentation`, `tech-debt` | ARC, ENG, QA, DIA | remote (Konnektoren nur bei Bedarf) | gering |
| **A** | **Operations** (Anthropic) | `process-doc` und `runbook` (DMS-Abläufe, Betriebshandbuch), `change-request` (Flow-Umstellungen), `risk-assessment`, `status-report` (Jour fixe, Wochenpunkte), `compliance-tracking` (QM/IMS) | KOO, GOV, RED | remote | gering |
| **A** | **Product Management** (Anthropic) | `write-spec` (halbe Seite Anforderung mit „nicht dabei“), `stakeholder-update` (Julia, QM), `roadmap-update`, `synthesize-research` | CON, KOO | remote | gering |
| B | **Data** (Anthropic) | `validate-data`, `explore-data`, `analyze`, `create-viz`: Personio-Export (Vorsorge), Massenlauf-Auswertungen DMS, Tischbuchungs-Auslastung | DIA, KI | remote | gering |
| B | **Design** (Anthropic) | `accessibility-review`, `ux-copy`, `design-critique` für Power-Apps-Oberflächen (Rundgang, Tischbuchung, Reklas) | ARC, RED | remote | gering |
| B | **Prompt Design** (Community) | Prompts des KI-Prüfsystems (Rechtschreibung, Wissensbasis) entwerfen, prüfen, an echten Ausgaben reparieren | KI | contained | gering, aber Community-Qualität |
| B | **PDF Viewer** (Anthropic) | MoreApp-PDFs, Prüfberichte, Rundgang-Protokolle ansehen und markieren | DIA, RED | remote | gering |
| C | **Productivity** (Anthropic) | Aufgaben/Gedächtnis – überschneidet sich mit Universal (Register, Erinnerungen). Nur nehmen, wenn du es statt `ERINNERUNGEN.md` nutzen willst. | KOO | remote | Doppelte Wahrheit (G2) |
| C | **Legal** (Anthropic) | `compliance-check`, `legal-risk-assessment` für Datenschutzfragen (Vorsorge, Betriebsrat, Auswertungen). Ersetzt keine Rechtsberatung. | GOV | remote | gering |
| C | **Flow Studio Power Automate** (Community) | Diagnose, Monitoring, Governance von Flows – **braucht den externen Dienst FlowStudio** mit Zugriff auf euren Tenant. | DIA | contained, aber externer Dienst | **hoch: nur mit Michael** |
| – | dataverse (Microsoft) | Kein Dataverse bei euch. **Ausnahme später:** Rückruf von Genehmigungen läuft über Dataverse-Tabellen (P-0012). Erst dann neu prüfen. | – | contained | – |

**Nicht installieren** (passt nicht oder schadet eher): Human Resources (Gehalt, Recruiting – nichts davon ist deine Aufgabe), Enterprise Search (braucht Gmail/Slack/Notion, die ihr nicht nutzt), Canva (nur wenn Technoform Canva hat), Databricks, Bigdata.com, Azure SQL, WordPress, GitBook, Make Documentation, Kobiton Testing, Education-Bibliothek, learning-framework (privat fürs Studium sinnvoller als im Firmenkonto), Community-Code-Review-Pakete wie „mana“, „Agent Engineering“, „Senior Engineering Partner“ (doppeln Engineering, teils mit Hooks = `privileged`), „prompt-enhancer-pack“ (schreibt automatisch jede Eingabe um, `privileged`).

**Warum nicht einfach alles:** Jedes Plugin lädt seine Skill-Beschreibungen in jede Sitzung. Viele überlappende Skills kosten Kontext, und Claude wählt dann öfter den falschen. Plugins mit `privileged` laufen automatisch mit (Hooks). Die Liste oben ist deshalb absichtlich kurz.

## 2. Konnektoren (Admin-Rechte nutzen)

| Konnektor | Stand | Empfehlung |
|---|---|---|
| **Microsoft 365** (SharePoint, OneDrive, Outlook, Teams – nur lesen/suchen) | in der Organisation angelegt, **nicht fertig verbunden** (belegt) | Fertig einrichten **nach OK von Michael** (Datenschutz). Nutzen: Chats finden DMS-Dokumente, Mails und Teams-Nachrichten selbst, statt dass du Screenshots schickst. |
| **Microsoft Learn** | kommt mit dem Plugin microsoft-docs | Plugin nehmen, kein eigener Konnektor nötig |
| **GitHub** | seit heute verknüpft | lassen |

## 3. Skills

**Eingebaut (schon da, nichts zu tun):** Word, Excel, PowerPoint, PDF, Skill Creator, Frontend-Design u. a.

**Eigener Skill `technoform-power-platform`** (Projekt-Docs `claude/skill_technoform-power-platform/`):
- Jetzt mit Admin-Rechten prüfen, ob **eigene Skills für die Organisation erlaubt** sind (Einstellungen → Fähigkeiten → Skills). Wenn ja, hochladen.
- Zuerst aktualisieren: Er verweist noch nicht auf Universal und nennt die P2-Testlizenz (überholt, du hast Premium).

**Neue eigene Skills, die sich lohnen würden (Vorschlag, noch nicht gebaut):**
| Skill | Inhalt | Nutzen |
|---|---|---|
| `technoform-verbund` | Start- und Abschlussablauf aus Universal (`START_HIER.md`, Chat-ID, Register, Journal) | wirkt auch in Chats **ohne** Projektanweisung, z. B. auf dem Zweitkonto oder in Cowork |
| `dms-flow-paket` | Paketbau-Methode (TEST/PROD aus einer Basis, Prüfung, Import-Checkliste, Fallen aus dem DMS-Problemkatalog) | jeder DMS-Chat baut gleich |
| `teams-nachricht` | WhatsApp-Stil, Nachrichten an Michael mit konkreten Fragen | Stil sitzt immer |

## 4. Claude-Code-Plugins (unverändert aus der Analyse vom 17.11.)
- `canvas-apps` und `power-automate` aus `microsoft/power-platform-skills`: weiterhin sinnvoll, weiterhin **nur nach Michaels OK**, nur lokal in einem Arbeitsordner, nur an Test-Kopien, Sperrregeln in `settings.json`.
- Diese Plugins stehen **nicht** im claude.ai-Verzeichnis, deine Claude-Admin-Rechte helfen dafür nicht. Gebraucht werden .NET 10, Node, Azure CLI und die Tenant-Freigabe.

## 5. Was du mit den Admin-Rechten tun solltest (Reihenfolge)
1. Plugins Prio A installieren: microsoft-docs, Engineering, Operations, Product Management.
2. Prio B nach Bedarf: Data, Design, Prompt Design, PDF Viewer.
3. Prüfen: Sind eigene Skills erlaubt? Ist die **Websuche in Projekten** an? (Am 03.09. ging sie im Projekt nicht, nur außerhalb.)
4. Microsoft-365-Konnektor: nur vorbereiten, Freigabe mit Michael.
5. **Für dich installieren, nicht für die ganze Organisation**, wenn die Oberfläche die Wahl lässt. Sonst sehen Kollegen Werkzeuge, die niemand abgestimmt hat.
6. Jede Änderung notieren und Michael danach eine kurze Liste schicken (Admin-Rechte waren für Plugins gedacht, nicht für Sicherheitseinstellungen).

## 6. Nicht verifiziert
- Ob die Plugins mit Konnektoren (`remote`) ohne verbundene Dienste vollständig nutzbar sind (die Skills selbst schon, geschlussfolgert).
- Ob Plugin-Installationen nach Ende der Admin-Rechte erhalten bleiben (wahrscheinlich ja, geschlussfolgert).
- Qualität der Community-Plugins (Prompt Design, Flow Studio) – nicht getestet.
