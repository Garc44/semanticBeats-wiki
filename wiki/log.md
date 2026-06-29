# Wiki Log

Append-only record of wiki operations.

---

## 2026-06-29 — Gap-fill from user input (solo project facts)

Closed input-only TODOs after clarifying with the user:
- **1.2 Team:** Einzelprojekt, Marc Gusev als Alleinautor; Hochschule = Berliner Hochschule für Technik (BHT), SS2026. Rollen-Split-Tabelle entfernt.
- **1.3 Links:** App-Repo <https://github.com/Garc44/semanticBeats> + Wiki-Repo <https://github.com/Garc44/semanticBeats-wiki> eingetragen; Live-Demo = keine (nur lokal).
- **2.6 Deployment:** Hosting-TODO ersetzt → kein öffentliches Deployment, App nur lokal (Ollama).
- **1.1:** Folien-TODO entfernt — keine Präsentationsfolien erstellt.
- **4.2 Meetingprotokolle:** kein Team → keine Protokolle; auf Quellen/Meilensteine verwiesen.
- **4.3 Playtests:** keine strukturierten Usertests; Erkenntnisse als beobachtungsgetrieben relabelt, Test-Vorlage entfernt. FAQ-Playtest-TODO entfernt.
- **3.5 Lizenzen:** eigene Projektlizenz noch offen → als „all rights reserved" (default, kein LICENSE) dokumentiert + Empfehlung. Dependency-Lizenz-Verifikationen bleiben offen (Repo-Zugriff vom User geparkt).

Weiterhin offen (Repo-Verifikation, vom User vorerst zurückgestellt): 2.2 package.json-Skripte, 2.3 src/-Struktur, 2.7 Known Issues, 3.5 Dependency-Lizenztexte.

---

## 2026-06-27 — Final report compiled

Created `wiki/reports/abschlussbericht-final.md`: comprehensive ~10-page final report for Prof. S. v. Klinski, merging milestones M1/M2/M3 into the 5 mandated sections (Arbeiten, Ergebnisse, Probleme, Reflexion, Lessons Learned). Academic German, screenshot placeholders for dashboard + onboarding. Author: Marc Gusev.

---

## 2026-06-27 — Initial ingest of all `raw/` sources

Applied the ingest workflow to all 19 design/spec source topics in `raw/` (34 files: 17 design+spec pairs, 2 implementation plans without design pair, 1 design without spec pair).

**Created — 12 concept pages:**
semanticbeats, pillar-architecture, strudel-engine, llm-pipeline, sound-library, compiler, generation-mode, transformation-mode, emotion-recipes, harmonic-locking, ui-design, onboarding.

**Created — 19 source-summary pages** under `wiki/sources/` (one per source topic, dated 2026-05-15 → 2026-06-22).

**Created:** `wiki/index.md` (table of contents).
**Removed:** malformed empty `wiki/index.md.md`.

**Key synthesis decisions:**
- Canonical project name = **SemanticBeats** (per CLAUDE.md + onboarding welcome card); codebase folder = `musicAgent`.
- Concept pages hold **current truth** with explicit supersession notes + citations; source pages preserve point-in-time record.
- Flagged contradiction: `CLAUDE.md` pillar `bass_percussion` is **stale** — live set is 5 pillars `drums/bass/percussion/melody/transitions` (confirmed source 2026-06-22-gen-browse-chips-cohesion).
- Documented major reversals: synthesis→samples sound source; Gemini LLM swap built-then-reverted; LLM role narrowed from raw-code-gen to IDs-only.

---

## 2026-06-27 — Arbeitsbericht Meilenstein 1

Generated `wiki/reports/arbeitsbericht-meilenstein-1.md` — formal academic German status report synthesized from concept pages. Covers: Einleitung, Projektsetup/Infrastruktur (Tech-Stack, Git, 5-Säulen-Architektur), Basisfunktionalität & Pivots (Synthese→Samples, LLM raw-code→IDs-only, Gemini-Swap reverted), Qualitätssicherung, Fazit/Ausblick. Follows the CLAUDE.md "Special Rule for Reports" (YAML frontmatter, [TOC], H1–H3, figure captions; no standard page-format sections). Linked from `index.md`.

---

## 2026-06-27 — Arbeitsbericht Meilenstein 2

Generated `wiki/reports/arbeitsbericht-meilenstein-2.md` — formal academic German report on the KI-Integration milestone, synthesized from [[llm-pipeline]], [[compiler]], [[generation-mode]], [[transformation-mode]], [[emotion-recipes]], [[harmonic-locking]], [[ui-design]]. Covers: Einleitung (Brücke Audio-Engine→KI), KI-Integration & API-Schnittstellen (Ollama `qwen2.5:7b`, `src/llm.js`-Vertrag, Fehlerbehandlung/null-Garantie, IDs-only-Validierung), erweiterte Funktionalität & UI-Einbindung (GEN/TRX, Emotion Recipes, Cohesion, Edge Cases/Halluzinationen), QS/Tests (validatePlan, mergeLlmTransformPatch, Vitest), Fazit/Ausblick. Follows the CLAUDE.md "Special Rule for Reports". Linked from `index.md`.

---

## 2026-06-27 — Arbeitsbericht Meilenstein 3 (Abschlussbericht)

Generated `wiki/reports/arbeitsbericht-meilenstein-3.md` — formal academic German final report on the completed application, synthesized from [[semanticbeats]], [[pillar-architecture]], [[compiler]], [[strudel-engine]], [[llm-pipeline]], [[generation-mode]], [[transformation-mode]], [[emotion-recipes]], [[harmonic-locking]], [[ui-design]]. Covers: Einleitung & Projektkontext (Modul „Angewandte LLMs“, Prof. S. v. Klinski; Ziel Gesamtfertigstellung + Testing), Gesamtimplementierung (Zusammenführung UI + Strudel-Engine + Compiler + validierte KI-Pipeline; 5 Säulen, GEN/TRX, Emotion Recipes, lock_to_scale/sidechain), umfassendes Testing (3.1 Happy Path, 3.2 KI-Fehlverhalten/Edge Cases: Halluzinationen, unvollständige Antworten, Bereichsverletzungen, null-Garantie), kritische Evaluation (4.1 Schwächen: Latenz, Prompt-Abhängigkeit, Sound-Library-Grenzen; 4.2 Verbesserungen: lokales Deployment/Streaming, erweiterte TRX, feingranulares Harmonic-Locking), Gesamtfazit. Follows the CLAUDE.md "Special Rule for Reports". Linked from `index.md`.

---

## 2026-06-29 — Restrukturierung in 5-Sektionen-Wiki + Quartz

Wiki in nutzergewünschte 5-Sektionen-Navigation überführt und migriert (Konzeptinhalte erhalten):
- Neue Ordner: `1-projektuebersicht/`, `2-developer-dokumentation/`, `3-architektur-design/`, `4-prozess/`, `5-user-dokumentation/`, jeweils mit `index.md` (Sektions-Landing) + nummerierten Unterseiten (Frontmatter-`title` für Explorer-Reihenfolge).
- 12 Konzeptseiten (semanticbeats, pillar-architecture, compiler, llm-pipeline, strudel-engine, sound-library, generation-mode, transformation-mode, emotion-recipes, harmonic-locking, ui-design, onboarding) nach `3-architektur-design/details/` verschoben; Wikilinks bleiben gültig (Quartz `markdownLinkResolution: shortest`).
- Inhalte synthetisiert aus Konzeptseiten/Quellen; reine Stub-Bereiche ohne Datenlage (Team 1.2, Meetingprotokolle 4.2, Playtests 4.3) als **TODO** markiert.
- Nummerierungs-Kollision korrigiert: User-Dokumentation von „4.x" auf **5.x**.
- `index.md` als Homepage mit komplettem 5-Sektionen-TOC neu geschrieben.
- Quartz v5 rendert `wiki/` via Symlink `quartz/content -> ../wiki`.
