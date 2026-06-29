---
title: SemanticBeats Wiki
---

# SemanticBeats Wiki

Wissensbasis für **SemanticBeats** (Codebase `musicAgent`) — eine Browser-Webapp, die natürliche Sprache über [[strudel-engine|Strudel]] und ein lokales LLM in Live-Techno verwandelt. Modul *Angewandte LLMs* (Prof. S. v. Klinski).

Einstieg: [[semanticbeats]]

---

## Struktur

### 1 · [[1-projektuebersicht/index|Projektübersicht]]
- [[1.1-kurzbeschreibung|1.1 Kurzbeschreibung]] — was es ist, Pitch- & Abschlusspräsentation
- [[1.2-team-aufgabenverteilung|1.2 Team & Aufgabenverteilung]]
- [[1.3-links-zugaenge|1.3 Links & Zugänge]]
- [[1.4-quellen-ai-disclaimer|1.4 Quellen & AI-Disclaimer]]
- [[1.5-glossar|1.5 Glossar]]

### 2 · [[2-developer-dokumentation/index|Developer-Dokumentation]]
- [[2.1-prerequisites|2.1 Prerequisites]]
- [[2.2-setup-build|2.2 Setup & Build]]
- [[2.3-projektstruktur|2.3 Projektstruktur]]
- [[2.4-tests-ausfuehren|2.4 Tests ausführen]]
- [[2.5-api-dokumentation|2.5 API-Dokumentation]]
- [[2.6-deployment|2.6 Deployment]]
- [[2.7-known-issues|2.7 Known Issues]]

### 3 · [[3-architektur-design/index|Architektur & Design]]
- [[3.1-systemarchitektur|3.1 Systemarchitektur]]
- [[3.2-datenmodell|3.2 Datenmodell]]
- [[3.3-design-entscheidungen|3.3 Design-Entscheidungen]]
- [[3.4-technologie-stack|3.4 Technologie-Stack]]
- [[3.5-lizenzen|3.5 Lizenzen]]
- Vertiefung: [[semanticbeats]] · [[pillar-architecture]] · [[compiler]] · [[llm-pipeline]] · [[strudel-engine]] · [[sound-library]] · [[generation-mode]] · [[transformation-mode]] · [[emotion-recipes]] · [[harmonic-locking]] · [[ui-design]]

### 4 · [[4-prozess/index|Prozess]]
- [[4.1-meilensteine|4.1 Meilensteine]]
- [[4.2-meetingprotokolle|4.2 Meetingprotokolle]]
- [[4.3-playtests-usertests|4.3 Playtests / Usertests]]
- [[4.4-lessons-learned|4.4 Lessons Learned]]

### 5 · [[5-user-dokumentation/index|User-Dokumentation]]
- [[5.1-systemanforderungen|5.1 Systemanforderungen]]
- [[5.2-installation|5.2 Installation]]
- [[5.3-erste-schritte|5.3 Erste Schritte]]
- [[5.4-features-workflows|5.4 Features & Workflows]]
- [[5.5-faq|5.5 FAQ]]

---

## Quellen-Zusammenfassungen

19 Design-/Spec-Quellen (2026-05-15 → 2026-06-22) liegen unter `sources/`. Chronologie & Status siehe [[1.4-quellen-ai-disclaimer|1.4 Quellen & AI-Disclaimer]].

## Hinweise

- **Stale doc:** `CLAUDE.md` listet Säule `bass_percussion`; live sind es 5 getrennte Säulen `drums/bass/percussion/melody/transitions` (seit 2026-06-08). Siehe [[pillar-architecture]] und [[2.7-known-issues|2.7 Known Issues]].
- Operations-Log: [[log]].
