# STATUS IMS+ / DMS

**Stand:** 08.12.2026 · **Quelle:** Projekt-Docs `claude/UEBERGABE_Stand_2026-12-07_abends.md`, `claude/Aenderungsprotokoll_DMS-Freigabe-Flow_v5-2_Selbstheilung_2026-12-08.md`, `claude/Ideen_spaetere_Umbauten.md` (berichtet, nicht am System geprüft) · **Gepflegt von:** H-CH-261208-VERBUND (Erstanlage)

## Stand
- DMS **live** seit ca. 13.10. (`/sites/IMSKonzept`, Bibliothek „Dokumentenmanagementsystem“, Test: „Test Bib“).
- Freigabe-Flow: v5.1b mit Formalprüfung; **v5.2 Selbstheilung** (Störung → Datei auf „Abgelehnt“ mit Hinweis, Meldung an Einreichende, Liste „DMS Stoerungen“) am 08.12. gebaut (`build_v52.py`), Test offen.
- KI-Prüfkern v1.6/1.7: Formalprüfung läuft; echter KI-Aufruf scheitert an fehlenden Credits (P-0011). Feedback-Flow gebaut, nicht importiert.
- Kopf-/Fußzeile per Skript `dms_vorlage_einsetzen.py` in Word getestet; Azure Function vorbereitet, braucht Subscription.

## Offen (wichtigste zuerst)
1. Michael: Credits/PAYG, Azure-Subscription, Dataverse-Rolle Approval (P-0012), Lizenzfrage.
2. v5.2 testen (TEST zuerst), Rückruf offener Anfragen, Wächter-Flow täglich.
3. ~35 hängende Freigaben vom 23.–26.11. laufen um den 23.12. aus → vorher abarbeiten (Wochenpunkte).
4. Tests B–F am Freigabe-Flow; PROD v5.1b/v5.2 vor ca. 18.12.
5. Feedback-Flow + Prüfkern v1.7 importieren und testen; QM bewertet 26 Befunde.

## Nummern und Sperren
- Nächste Flow-Version: **v5.3** · Nächste Prüfkern-Version: **v1.8**
- Wer baut gerade: siehe `register/CHATS.md`
- Werkzeuge: noch in Projekt-Docs `claude/tools/`, sollen nach `IMS-werkzeuge` (Nachricht N-261208-02)

## Wichtige Quellen
DMS-Problemkatalog `claude/ClaudeCode_BRIEFING_DMS-Flow_Problemkatalog_2026-12-07.md` · Wochenpunkte `claude/Wochenpunkte_QM_TM_Log.md` · Ideen `claude/Ideen_spaetere_Umbauten.md`
