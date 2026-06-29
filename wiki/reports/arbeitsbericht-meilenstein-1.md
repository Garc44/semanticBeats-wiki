---
title: "Arbeitsbericht – Meilenstein 1: SemanticBeats"
author: Marc Gusev
date: 2026-05-18
---

[TOC]

# 1. Einleitung

SemanticBeats ist eine browserbasierte Webanwendung, die natürliche Sprache in live erzeugte Techno-Musik übersetzt. Die Anwenderin oder der Anwender formuliert musikalische Absichten als Texteingaben oder durch das Antippen vordefinierter Schaltflächen; ein lokal betriebenes Sprachmodell interpretiert diese Absicht, und die Audioausgabe wird unmittelbar im Browser über die Strudel-Engine wiedergegeben. Der intern verwendete Projekt- und Verzeichnisname lautet `musicAgent`; beide Bezeichnungen verweisen auf dasselbe Vorhaben.

Das zentrale gedankliche Modell der Anwendung besteht darin, einen Track in mehrere voneinander unabhängige Klangebenen, sogenannte Säulen (englisch *pillars*), zu zerlegen. Die Nutzerin oder der Nutzer bearbeitet jeweils eine Ebene und folgt dabei drei Kernschritten: zunächst die Auswahl eines Klangs für eine Ebene, anschließend dessen Anpassung über Gefühl oder Worte und schließlich die gemeinsame Wiedergabe aller Ebenen.

Ziel des ersten Meilensteins war die Errichtung des technischen und architektonischen Fundaments der Anwendung. Dies umfasst die Einrichtung der Entwicklungsumgebung und der Versionskontrolle, die Etablierung der grundlegenden Projektstruktur einschließlich der Säulenarchitektur sowie die Implementierung der nicht-künstlich-intelligenten Basisfunktionalität. Hierzu zählen insbesondere die Audio-Engine, die hartkodierte Klangbibliothek, der deterministische Compiler sowie die grundlegende Benutzeroberfläche samt Erstnutzerführung. Der vorliegende Bericht dokumentiert die in dieser Phase getroffenen Entscheidungen und erzielten Ergebnisse.

# 2. Projektsetup und Infrastruktur

## 2.1 Entwicklungsumgebung und Tech-Stack

Die Anwendung wurde als rein clientseitige Single-Page-Application auf Basis von Vanilla JavaScript mit ES-Modulen umgesetzt. Als Build-Werkzeug und Entwicklungsserver kommt Vite zum Einsatz, während die automatisierte Testausführung über Vitest erfolgt. Bewusst wurde auf ein Backend verzichtet: Sowohl die Audioverarbeitung als auch die Interpretation der musikalischen Absicht laufen vollständig im Browser beziehungsweise über einen lokal installierten Modelldienst.

Die Tonerzeugung obliegt der Strudel-Engine, einer im Browser ausgeführten Live-Coding-Umgebung für Musik. Diese Engine wird in der Anwendung durch ein eigenes Modul gekapselt, das die Initialisierung, die Wiedergabe sowie das Anhalten der Klangausgabe verantwortet. Die Interpretation der Nutzereingaben übernimmt ein lokal über Ollama betriebenes Sprachmodell; auf die diesbezüglichen Entscheidungen wird in Kapitel 3.3 näher eingegangen.

## 2.2 Versionskontrolle

Die Versionierung des Projekts erfolgt über Git. Die Entwicklung ist konsequent in nachvollziehbare, thematisch abgegrenzte Commits gegliedert, sodass jeder Implementierungsschritt einzeln dokumentiert und bei Bedarf wiederhergestellt werden kann. Die Bedeutung dieser Praxis zeigte sich exemplarisch bei der späteren Rücknahme eines Implementierungsversuchs, für den ein definierter Wiederherstellungspunkt in der Versionshistorie festgehalten worden war (vgl. Kapitel 3.3).

## 2.3 Projektstruktur und Säulenarchitektur

Die Quellcodebasis ist in einer flachen, modularen Verzeichnisstruktur organisiert. Die zentralen Module umfassen die Kapselung der Audio-Engine, die Klangbibliothek, den Compiler, die Anbindung des Sprachmodells, die Benutzeroberfläche sowie die Anwendungssteuerung, welche den gemeinsamen Zustand verwaltet und die Module miteinander verknüpft.

Das architektonische Herzstück der Anwendung ist die Säulenarchitektur. Ein Musikstück wird in mehrere unabhängige Ebenen zerlegt, von denen jede über ein eigenes Muster, eigene Effektregler, einen eigenen Modellkontext sowie eigene Zustände für Stummschaltung und Solo verfügt. Alle aktiven Säulen werden zu einem einzigen Strudel-`stack()`-Ausdruck zusammengeführt. Nach mehreren Anpassungen im Projektverlauf umfasst der finale, kanonische Säulensatz fünf Live-Säulen:

```
PILLAR_NAMES = ['drums', 'bass', 'percussion', 'melody', 'transitions']
```

Die fünf Säulen erfüllen klar abgegrenzte musikalische Rollen.

| Säule         | Rolle                                                     |     |
| ------------- | --------------------------------------------------------- | --- |
| `drums`       | Rhythmisches Fundament – Kicks, Claps, Hi-Hats            |     |
| `bass`        | Tieftonbewegung – Basslinien, Sub, Rumble                 |     |
| `percussion`  | Rhythmische Textur – Hi-Hats, Rides, Shaker               |     |
| `melody`      | Harmonischer Inhalt – Synthesizer, Arpeggios, Leads       |     |
| `transitions` | Atmosphäre und Spannung – Sweeps, Effekte, Auf- und Abbau |     |

*Abbildung 1: Übersicht der fünf Live-scrSäulen und ihrer musikalischen Rollen.*

Jedes Säulenobjekt hält neben seinem Namen und dem aktuell kompilierten Code unter anderem die Kennung des ausgewählten Musters, die persistierten strukturellen Modifikatoren, die Werte der Effektregler sowie den aktiven Transformationszustand vor. Diese Persistenz ermöglicht es, Änderungen an den Reglern neu zu kompilieren, ohne das Sprachmodell erneut aufrufen zu müssen.

# 3. Basis-Funktionalität (ohne KI) und architektonische Entscheidungen

## 3.1 Benutzeroberfläche und Onboarding

Die Benutzeroberfläche besteht aus einer horizontal angeordneten Reihe von Säulenkarten. Jede Karte vereint die Code-Anzeige, die Auswahl- beziehungsweise Effektschaltflächen, einen Chat-Bereich, die Effektregler sowie die Bedienelemente für Stummschaltung und Solo. Eine kritische Renderregel stellt sicher, dass die Regler stets den aktuellen Zustand der jeweiligen Säule und nicht lediglich Standardwerte auslesen; andernfalls würden vom Anwender vorgenommene Einstellungen bei jedem erneuten Rendern zurückgesetzt.

Gestalterisch folgt die Oberfläche einem reduzierten, an Untergrund-Rave-Plakate angelehnten Erscheinungsbild. Dieses zeichnet sich durch einen rein schwarzen Hintergrund, eine einzige korallenrote Akzentfarbe, eine schmal laufende Schrift in Versalien, scharfe Ecken ohne Rundungen sowie eine dezente Körnungstextur aus. Die Umsetzung erfolgte ausschließlich über CSS, ohne Eingriffe in Layout oder Logik.

Um den Einstieg für neue Nutzerinnen und Nutzer zu erleichtern, wurde eine Erstnutzerführung implementiert. Diese besteht aus einer Begrüßungskarte mit dem Titel „SEMANTIC BEATS“ und einer anschließenden, vierstufigen Spotlight-Tour, die direkt über der realen Oberfläche die drei Kernschritte vermittelt. Die Tour wird einmalig angezeigt, ihr Abschluss wird im lokalen Speicher des Browsers vermerkt, und sie lässt sich jederzeit über eine Schaltfläche in der Kopfzeile erneut aufrufen.

## 3.2 Kernfunktionalität: Engine, Bibliothek und Compiler

Die Tonausgabe basiert auf der Strudel-Engine, die über das Kapselungsmodul angesprochen wird. Die Wiedergabe erfolgt als sogenanntes Hot-Patching, bei dem die laufende Schleife live aktualisiert wird, ohne sie neu zu starten. Tempoänderungen werden gesondert behandelt und unmittelbar an die Engine weitergereicht, ohne einen vollständigen Neuaufbau des Klangstapels auszulösen. Vor jeder Wiedergabe durchläuft der erzeugte Code eine Validierungsschicht, die leere Eingaben, Markdown-Artefakte, unausgeglichene Klammern sowie unbekannte Funktionen zurückweist.

Sämtliche abspielbaren Muster sind in einer hartkodierten Klangbibliothek hinterlegt, die nach Säulen gegliedert ist. Jedes Muster verfügt über eine Kennung, einen Anzeigenamen, beschreibende Schlagworte sowie den eigentlichen Strudel-Code. Diese hartkodierte Bibliothek bildet die zentrale architektonische Leitplanke des Projekts, da das Sprachmodell ausschließlich Kennungen aus dieser Bibliothek auswählt und niemals selbst Code erzeugt.

Der deterministische Compiler erzeugt für jede Säule die finale Code-Zeichenkette aus dem Zustand. Die Verarbeitungskette führt vom Basismuster über die strukturellen Modifikatoren des Modells und die Werte der Effektregler bis hin zur Transformationsschicht. Da stets aus dem Zustand neu kompiliert wird, kann es weder zu unkontrolliertem Anwachsen noch zum Auseinanderdriften der Code-Zeichenketten kommen. Zu den zentralen Invarianten zählen die obligatorische Klammerung des Basiscodes zur Vermeidung von Vorrangfehlern sowie die Abbildung der Stummschaltung über einen Verstärkungswert von null anstelle einer Herausfilterung aus dem Stapel.

## 3.3 Wichtige Design-Entscheidungen und Pivots

Im Verlauf des ersten Meilensteins wurden mehrere grundlegende Entscheidungen getroffen, die teils erhebliche Kurskorrekturen darstellten.

Eine erste wesentliche Entscheidung betraf die Klangquelle. Ursprünglich war die Klangerzeugung vollständig auf eigenständige Oszillator-Synthese ausgelegt und kam ohne externe Klangdateien aus. In einem späteren Schritt wurde dieser Ansatz zugunsten authentischer Klangdateien umgekehrt: An die Stelle der synthetischen Oszillatoren traten Aufnahmen klassischer Hardware-Drumcomputer, namentlich der Modelle Roland TR-808 und TR-909, sowie Instrumentenklänge aus etablierten Klangbibliotheken. Da die Muster als reine Daten behandelt werden, beschränkte sich diese Umstellung auf die Klangbibliothek selbst, ohne Änderungen an der übrigen Logik.

Eine zweite, besonders prägende Entwicklung betrifft die Rolle des Sprachmodells. In den frühesten Fassungen erzeugte das Modell unmittelbar rohen Strudel-Code, was zu fehlerhaften und ungültigen Ausgaben führte. Über mehrere Zwischenstufen wurde die Verantwortung des Modells schrittweise eingeschränkt, bis es schließlich ausschließlich strukturierte Daten ausgibt, das heißt Muster-Kennungen nebst Modifikatoren beziehungsweise Effekt-Transformationen. Sämtlicher tatsächlicher Code verbleibt in der hartkodierten Bibliothek und im Compiler. Ergänzend gilt die Invariante, dass jeder Fehlerfall des Modells einen Nullwert zurückgibt und niemals eine Ausnahme auslöst, sodass alle nachgelagerten Schichten robust bleiben.

Eine dritte Entscheidung betraf die Wahl des Modellanbieters. Versuchsweise wurde das lokale Modell durch den Cloud-Dienst Google Gemini ersetzt, der hinsichtlich der Ausgabequalität überzeugte. Allerdings erwies sich das tatsächliche Kontingent des kostenlosen Tarifs mit lediglich zwanzig Anfragen pro Tag als unbrauchbar für eine Anwendung, bei der nahezu jede Interaktion einen Modellaufruf auslöst. Der Versuch wurde daher zurückgenommen und auf ein lokales Modell zurückgeführt, das kostenlos, unbegrenzt und offline verfügbar ist. Die anbieterunabhängigen Verbesserungen, etwa die deterministischen Schutzschichten zur Vorab- und Nachverarbeitung der Modellausgabe, blieben dabei erhalten.

# 4. Qualitätssicherung und erste Tests

Die Qualitätssicherung stützt sich im Wesentlichen auf eine testgetriebene Entwicklung der deterministischen Logikbestandteile mittels Vitest. Insbesondere die Validierungsschicht, der Compiler sowie die Anbindung des Sprachmodells wurden durch Komponententests abgesichert, die vor der jeweiligen Implementierung formuliert und schrittweise zum Bestehen gebracht wurden.

Die Validierungsschicht wird durch Testfälle abgedeckt, die gültigen Code akzeptieren und fehlerhafte Eingaben wie leere Zeichenketten, Markdown-Artefakte, unausgeglichene Klammern oder unbekannte Funktionen zuverlässig zurückweisen. Für die Anbindung des Sprachmodells wird der Netzwerkaufruf in den Tests durch eine Attrappe ersetzt, wodurch sich das vertraglich zugesicherte Verhalten überprüfen lässt: die Rückgabe eines Nullwerts bei fehlerhaften Antworten, die Einhaltung der Wertebereiche sowie die korrekte Bereinigung von Markdown-Umrandungen.

Für jene Bestandteile, die sich einer automatisierten Prüfung entziehen, wurde bewusst eine manuelle Verifikation festgelegt. Dies betrifft einerseits die als reine Daten geführten Muster der Klangbibliothek, deren klangliche Wirkung im Entwicklungsserver gehört und beurteilt wird, und andererseits die Darstellung der Benutzeroberfläche samt Erstnutzerführung. Diese bewusste Abgrenzung folgt einer durchgängigen Projektkonvention, wonach die Strudel-Engine und die Oberfläche nicht durch Komponententests, sondern durch manuelle Begutachtung geprüft werden.

# 5. Fazit und Ausblick

Die für den ersten Meilenstein gesteckten Ziele wurden vollständig erreicht. Die Entwicklungsumgebung, der Tech-Stack sowie die Versionskontrolle sind eingerichtet, und die grundlegende Projektstruktur mit der finalen Architektur aus fünf Live-Säulen ist etabliert. Die nicht-künstlich-intelligente Basisfunktionalität – bestehend aus Audio-Engine, hartkodierter Klangbibliothek, deterministischem Compiler und grundlegender Benutzeroberfläche mit Erstnutzerführung – ist implementiert und in ihren deterministischen Bestandteilen durch automatisierte Tests abgesichert.

Darüber hinaus wurden in dieser Phase wesentliche architektonische Weichen gestellt. Insbesondere die durchgängigen Invarianten, wonach das Sprachmodell ausschließlich Kennungen und Modifikatoren ausgibt, sämtlicher Code in der hartkodierten Bibliothek verbleibt und alle Fehlerfälle einen Nullwert zurückliefern, bilden ein tragfähiges Fundament für die weitere Entwicklung. Die dokumentierten Kurskorrekturen – der Wechsel von Synthese zu Klangdateien, die Einschränkung der Modellrolle sowie die Rücknahme des Gemini-Versuchs – belegen die iterative und kritische Auseinandersetzung mit den getroffenen Annahmen.

Im Hinblick auf den zweiten Meilenstein steht die vertiefte Ausgestaltung der künstlich-intelligenten Interaktion im Vordergrund. Hierzu zählen insbesondere die beiden Bearbeitungsmodi, namentlich der Generierungsmodus zur musterbasierten Klangauswahl und der Transformationsmodus zur kumulativen Effektbearbeitung, ergänzt um die für Laien konzipierten Emotions-Vorlagen sowie die schlagwortbasierte Verbesserung der klanglichen Kohärenz zwischen den Säulen. Auf dem im ersten Meilenstein errichteten Fundament lassen sich diese Funktionen konsequent aufbauen.
