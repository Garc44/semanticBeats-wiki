---
title: "Arbeitsbericht – Meilenstein 2: KI-Integration"
author: Marc Gusev
date: 2026-06-08
---

[TOC]

# 1. Einleitung

Der zweite Meilenstein des Projekts SemanticBeats bildet die Brücke zwischen der im ersten Meilenstein errichteten nativen Audio-Engine und der eigentlichen Schnittstelle zur künstlichen Intelligenz. Während der erste Abschnitt das technische und architektonische Fundament schuf, verfolgt der zweite Meilenstein das Ziel, die musikalische Absicht der Nutzerin oder des Nutzers maschinell zu interpretieren und in klingende Resultate zu überführen.

Im Zentrum dieser Phase steht die Anbindung eines Sprachmodells, das natürlichsprachliche Eingaben entgegennimmt und in strukturierte, maschinell verarbeitbare Anweisungen übersetzt. Eine zentrale Entwurfsentscheidung prägt dabei die gesamte Architektur: Das Sprachmodell erzeugt zu keinem Zeitpunkt unmittelbar ausführbaren Strudel-Code, sondern ausschließlich strukturierte Bezeichner (IDs), Modifikatoren und Effektparameter. Diese strikte Trennung zwischen der interpretierenden Instanz (dem Sprachmodell) und der ausführenden Instanz (dem deterministischen Compiler) gewährleistet die Stabilität und Vorhersagbarkeit des Gesamtsystems.

Der vorliegende Bericht dokumentiert die Integration der KI-Komponente, die Implementierung der technischen Schnittstellen, die Strategien zur Fehlerbehandlung und Ausgabevalidierung sowie die Einbindung der KI-gestützten Funktionen in die Benutzeroberfläche. Abschließend werden die durchgeführten Maßnahmen zur Qualitätssicherung erläutert und ein Ausblick auf die folgenden Arbeitsschritte gegeben.

# 2. KI-Integration und API-Schnittstellen

## 2.1 Anbindung des Sprachmodells und der LLM-Pipeline

Die Interpretation der musikalischen Absicht obliegt einer Sprachmodell-Pipeline, deren Aufgabe im Projektverlauf bewusst eingegrenzt wurde. Anfänglich war vorgesehen, dass das Modell vollständigen Strudel-Code verfasst; diese Rolle wurde schrittweise auf die Ausgabe rein strukturierter Daten reduziert. In ihrer heutigen Ausprägung liefert die Pipeline entweder eine Auswahl von Muster-Bezeichnern nebst Modifikatoren oder ein Objekt mit Effektparametern.

Als Backend kommt ein lokal über Ollama betriebenes Sprachmodell des Typs `qwen2.5:7b` zum Einsatz. Die Kommunikation erfolgt über eine HTTP-Schnittstelle mittels einer `POST`-Anfrage an den lokalen Endpunkt des Modelldienstes, wobei die Antwort als zusammenhängender Block und nicht als Datenstrom (`stream:false`) angefordert wird. Damit der im Browser ausgeführte Client auf den lokalen Dienst zugreifen darf, ist eine entsprechende Freigabe der herkunftsübergreifenden Ressourcenfreigabe (CORS) erforderlich.

Die Entscheidung für ein lokales Modell ist das Ergebnis einer bewussten Abwägung. Im Projektverlauf wurde testweise ein cloudbasiertes Modell (Gemini) angebunden, das qualitativ überzeugende Ergebnisse lieferte. Das tatsächliche Kontingent des kostenfreien Zugangs erwies sich jedoch mit lediglich zwanzig Anfragen pro Tag als unzureichend für eine Anwendung, in der nahezu jede Interaktion einen Modellaufruf auslöst. Folglich wurde diese Anbindung wieder zurückgenommen und zugunsten des lokalen, kostenfrei und offline verfügbaren Modells aufgegeben. Sämtliche dabei erzielten, anbieterunabhängigen Verbesserungen – etwa die Gestaltung der Prompts in einer Produzentenrolle, der Einsatz von Beispielen (Few-Shot) sowie die strukturierten Ausgabeschemata – wurden beibehalten.

## 2.2 Implementierung der technischen Schnittstellen

Die Anbindung des Sprachmodells ist im Modul `src/llm.js` gekapselt. Dieses Modul stellt nach außen hin stabile Signaturen bereit, sodass die übrigen Komponenten – insbesondere die Anwendungssteuerung, der Compiler und die Schutzschicht – von Änderungen am Modell-Backend unberührt bleiben. Die Schnittstelle umfasst im Kern die folgenden Funktionen:

- `generateTransformationPlan(pillarName, userPrompt, currentTracksState)` – wählt im Generierungsmodus ein Klangmuster für eine Säule aus und liefert einen Plan oder den Wert `null`.
- `generateTransformPatch(pillarName, userPrompt, pillar)` – erzeugt im Transformationsmodus ein Effekt-Patch und liefert ein Patch-Objekt oder den Wert `null`.

Das Versenden eines Prompts und der Empfang der Daten folgen einem einheitlichen Ablauf: Die Nutzereingabe wird gemeinsam mit dem relevanten Kontext – etwa den aktiven Mustern der übrigen Kanäle oder den derzeit gesetzten Transformationen – an das Modell übergeben. Die Antwort wird als strukturiertes JSON-Objekt entgegengenommen und anschließend den nachgelagerten Validierungs- und Kompilierungsschritten zugeführt. Dem Modell werden dabei grundsätzlich nur die Metadaten eines Musters (Bezeichner, Name und Schlagworte) sowie die zur Verfügung stehenden Transformationen übermittelt, niemals jedoch der rohe Strudel-Code. Diese Maßnahme verhindert das sogenannte „Syntax-Creep“, bei dem ein Modell, das Code zu sehen bekommt, mit erhöhter Wahrscheinlichkeit selbst Code statt strukturierter Daten zurückliefert.

## 2.3 Fehlerbehandlung bei KI-Aufrufen

Da die Anbindung eines externen beziehungsweise lokal eigenständigen Modelldienstes naturgemäß fehleranfällig ist, wurde eine durchgängige Strategie zur Fehlerbehandlung etabliert. Die oberste und ausnahmslos geltende Regel lautet, dass jeder Pfad der LLM-Anbindung im Fehlerfall den Wert `null` zurückgibt und zu keinem Zeitpunkt eine unbehandelte Ausnahme auslöst. Sämtliche nachgelagerten Komponenten sind so ausgelegt, dass sie diesen Wert tolerieren und in einen sicheren Zustand übergehen, ohne dass die Anwendung abstürzt oder die laufende Wiedergabe unterbrochen wird.

Diese Strategie deckt die folgenden Fehlerszenarien ab:

- **Netzwerk- und Verbindungsfehler:** Ist der lokale Modelldienst nicht erreichbar oder schlägt die HTTP-Anfrage fehl, wird der Fehler abgefangen und in den neutralen Rückgabewert `null` überführt.
- **Zeitüberschreitungen (Timeouts):** Antwortet das Modell nicht in einem angemessenen Zeitraum, gilt der Aufruf als gescheitert und wird ebenfalls neutral behandelt.
- **Kontingent- und Verfügbarkeits-Engpässe (Quota-Fallbacks):** Die Erfahrung mit der zurückgenommenen Cloud-Anbindung verdeutlichte die Bedeutung dieses Aspekts. Die Entscheidung für ein lokales, kontingentfreies Modell stellt selbst die grundlegendste Form eines solchen Ausweichmechanismus dar, da sie die Abhängigkeit von externen Anbieterkontingenten vollständig aufhebt.

## 2.4 Grundlegende Validierung der KI-Ausgaben

Ein wesentlicher Beitrag zur Stabilität des Systems liegt in der konsequenten Validierung der Modellausgaben. Da das Sprachmodell ausschließlich Bezeichner, Modifikatoren und Parameterwerte ausgibt – und niemals Code –, kann jede Ausgabe vor ihrer Weiterverarbeitung gegen einen bekannten, geschlossenen Wertebereich geprüft werden. Dadurch werden Syntaxfehler im Compiler beziehungsweise in der Strudel-Engine wirksam verhindert, bevor sie überhaupt entstehen können.

Um das Modell herum wirken mehrere deterministische Schutzschichten:

- **Vorgelagerte Direktbefehlserkennung (`parseDirectCommand`):** Vor jedem Modellaufruf wird geprüft, ob die Eingabe einem expliziten, eindeutigen Befehl entspricht (etwa „set reverb 0.5“). Solche Befehle werden unmittelbar, offline und deterministisch verarbeitet und auf den zulässigen Wertebereich begrenzt.
- **Plan-Validierung (`validate.js` / `validatePlan`):** Im Generierungsmodus wird die Antwort verworfen und durch `null` ersetzt, sofern das JSON fehlerhaft ist, der ausgewählte Bezeichner (`selectedId`) kein Zeichenkettenwert oder nicht im Katalog der jeweiligen Säule enthalten ist, oder numerische Modifikatoren außerhalb der definierten Grenzen liegen (etwa eine Geschwindigkeit außerhalb des Bereichs von 0,25 bis 4,0).
- **Patch-Zusammenführung (`mergeLlmTransformPatch`):** Im Transformationsmodus werden alle Schlüssel verworfen, die für die betreffende Säule nicht zulässig sind, und Werte wie `false` oder `null` als Anweisung zur Entfernung des jeweiligen Effekts normalisiert.

Den Kern dieser Validierung bildet die Prüfung der „IDs-only“-Ausgabe: Indem die Anwendung sicherstellt, dass jeder vom Modell genannte Bezeichner tatsächlich im hartkodierten Katalog existiert, wird die Übergabe ungültiger oder „halluzinierter“ Bezeichner an den Compiler von vornherein ausgeschlossen.

# 3. Erweiterte Funktionalität und UI-Einbindung

## 3.1 Implementierung der KI-Funktionen

Auf Grundlage der beschriebenen Schnittstellen wurden zwei aufeinander abgestimmte KI-gestützte Betriebsmodi vollständig umgesetzt, die der Nutzerin oder dem Nutzer pro Säule zur Verfügung stehen.

Der **Generierungsmodus** (GEN) bestimmt, *welcher* Klang eine Säule spielt. Das Sprachmodell wählt einen Muster-Bezeichner aus dem Katalog der jeweiligen Säule aus und berücksichtigt dabei, was die übrigen Kanäle spielen. Diese Kohärenzwahrung (Cohesion) adressiert das gravierendste Fehlverhalten des Modells, nämlich die Auswahl eines Klangs, der zu den übrigen Spuren nicht passt. Hierzu wird dem Modell ein Kontextblock mit Namen und Schlagworten der aktiven Muster übergeben; zusätzlich markiert ein eigenständiges, rein funktionales Modul (`cohesion.js`) jene Klänge visuell, deren Schlagworte sich mit den bereits aktiven Säulen überschneiden.

Der **Transformationsmodus** (TRX) bestimmt, *wie* der aktive Klang einer Säule klingt. Das Modell liefert ein flaches Effekt-Patch in der Form `{transformId: value}`, das kumulativ in den Zustand der Säule eingefügt wird. Da der Compiler stets aus dem Basismuster und dem aktuellen Transformationszustand neu kompiliert, bleiben bereits gesetzte Effekte erhalten, ohne dass es zu einer unkontrollierten Verkettung von Zeichenketten („String-Drift“) kommt.

Ergänzend wurden die **Emotion Recipes** umgesetzt, eine für Einsteigerinnen und Einsteiger konzipierte Funktion. Anstelle technischer Effektbezeichnungen werden hier Gefühlszustände (etwa „Dark“, „Dreamy“ oder „Gritty“) angeboten, die jeweils auf eine kuratierte, pro Säule abgestimmte Effektkombination abgebildet sind. Bemerkenswert ist, dass dieser Pfad das Sprachmodell bewusst umgeht: Die Anwendung der Rezepte erfolgt deterministisch, unmittelbar und offline. Die zugrunde liegenden Kohärenzoperationen, namentlich die Quantisierung auf eine gemeinsame Tonleiter (`lock_to_scale`) sowie die pegelreduzierende Kopplung an die Bassdrum (`apply_sidechain`), gewährleisten dabei den musikalischen Zusammenhalt des Gesamtstücks.

## 3.2 Integration in die Benutzeroberfläche

Die KI-Funktionalität ist unmittelbar in die als Säulenkarten gestaltete Benutzeroberfläche eingebettet. Jede Säulenkarte verfügt über einen Umschalter zwischen dem Generierungs- und dem Transformationsmodus, dessen Stellung den weiteren Interaktionsablauf bestimmt.

Die Interaktion erfolgt über zwei einander ergänzende Wege. Zum einen steht ein freies Texteingabefeld zur Verfügung, über das fortgeschrittene Nutzerinnen und Nutzer beliebige Prompts an das Modell richten können. Zum anderen bietet eine modusabhängige Schaltflächenreihe (Chips) einen geführten Zugang: Im Generierungsmodus erzeugt jeder Klang des Katalogs eine eigene Schaltfläche; ein Klick fügt den Namen des Musters in das Eingabefeld ein und fokussiert dieses, wobei die Eingabe bewusst nicht automatisch versendet wird, damit das Sprachmodell weiterhin als interpretierende Instanz wirkt. Im Transformationsmodus erscheinen die zuvor beschriebenen Emotions-Schaltflächen, die unmittelbar – und unter Umgehung des Modells – angewandt werden.

Jede Anwendung einer KI-Funktion durchläuft einen Vorschaumechanismus: Das Resultat wird zunächst angezeigt und kann von der Nutzerin oder dem Nutzer bestätigt (apply) oder verworfen (dismiss) werden, wobei im letzteren Fall der vorherige Zustand wiederhergestellt wird.

## 3.3 Behandlung von Randfällen und Fehlerszenarien

Besondere Aufmerksamkeit wurde der Behandlung von Randfällen gewidmet, die sich aus der probabilistischen Natur von Sprachmodellen ergeben:

- **Unvollständige oder fehlerhafte Antworten:** Liefert das Modell ein fehlerhaftes oder unvollständiges JSON-Objekt, schlägt die Validierung an, der Aufruf liefert `null`, und der Zustand der Säule bleibt unverändert.
- **Halluzinierte Bezeichner:** Nennt das Modell einen Bezeichner, der im Katalog der Säule nicht existiert, wird die Antwort verworfen. Hierdurch wird verhindert, dass ungültige Verweise den Compiler erreichen.
- **Unpassende Prompts:** Eingaben, die sich keiner sinnvollen Auswahl oder Transformation zuordnen lassen, führen zu keiner schädlichen Veränderung, da entweder kein gültiger Bezeichner zurückgegeben wird oder die nicht zulässigen Schlüssel bei der Patch-Zusammenführung verworfen werden.
- **Fehlerhafte Kompilierung:** Liefert der Compiler aufgrund eines Randfalls eine leere Zeichenkette, wird die betreffende Spur beim Zusammensetzen des `stack()`-Ausdrucks übersprungen, und ein zuvor gesicherter Transformationszustand wird wiederhergestellt.

# 4. Qualitätssicherung und Tests der KI-Komponenten

Die Qualitätssicherung der KI-Komponenten konzentriert sich auf zwei Schwerpunkte: die Stabilität der Schnittstellen und die Korrektheit der deterministischen Validierungs- und Schutzlogik. Da die Ausgaben des Sprachmodells selbst nicht deterministisch sind, liegt der Fokus der automatisierten Tests bewusst auf den deterministischen Schichten, die das Modell umgeben und absichern.

Die Testausführung erfolgt über das Framework Vitest. Die Tests überprüfen insbesondere die folgenden Aspekte:

- **Validierungslogik (`validatePlan`):** Es wird sichergestellt, dass gültige Pläne akzeptiert und sämtliche definierten Fehlerfälle – etwa unbekannte Bezeichner oder Modifikatoren außerhalb des zulässigen Wertebereichs – zuverlässig zurückgewiesen werden und den Wert `null` ergeben.
- **Schutzschicht der Patch-Zusammenführung (`mergeLlmTransformPatch`):** Es wird geprüft, dass für eine Säule unzulässige Schlüssel verworfen und Deaktivierungswerte korrekt als Entfernung des Effekts interpretiert werden.
- **Deterministische Rezepte (Emotion Recipes):** Für jedes Rezept wird verifiziert, dass dessen Effekte eine Teilmenge der für die jeweilige Säule zulässigen Transformationen bilden und dass alle Werte innerhalb der definierten Grenzen liegen.
- **Schnittstellenstabilität:** Es wird bestätigt, dass die Funktionen der LLM-Anbindung im Fehlerfall den Wert `null` zurückgeben und keine unbehandelten Ausnahmen nach außen dringen lassen.

Auf diese Weise wird die Stabilität des Gesamtsystems unabhängig von der Qualität einer einzelnen Modellantwort gewährleistet: Selbst eine vollständig fehlerhafte Ausgabe des Sprachmodells kann das System nicht in einen ungültigen Zustand versetzen.

# 5. Fazit und Ausblick

Mit dem zweiten Meilenstein wurde die zentrale Wertschöpfung des Projekts SemanticBeats realisiert: die Übersetzung natürlichsprachlicher musikalischer Absicht in klingende Resultate. Die Anbindung eines lokalen Sprachmodells, die Implementierung stabiler und gekapselter Schnittstellen sowie die Umsetzung der Betriebsmodi Generierung und Transformation samt der einsteigerfreundlichen Emotion Recipes bilden ein funktionsfähiges und in die Benutzeroberfläche integriertes Gesamtsystem.

Als tragende Erkenntnis dieser Phase erweist sich die strikte architektonische Trennung zwischen dem interpretierenden Sprachmodell und dem ausführenden, deterministischen Compiler. Indem das Modell ausschließlich strukturierte Bezeichner und Parameter ausgibt und jede Ausgabe gegen einen geschlossenen Wertebereich validiert wird, konnte ein robustes System geschaffen werden, das die inhärente Unzuverlässigkeit eines Sprachmodells wirksam einhegt. Die im Projektverlauf gesammelten Erfahrungen – insbesondere die Rücknahme der cloudbasierten Anbindung aufgrund unzureichender Kontingente – flossen unmittelbar in die getroffenen Entwurfsentscheidungen ein.

Für die folgenden Arbeitsschritte bietet sich eine Reihe von Weiterentwicklungen an. Hierzu zählen die Verfeinerung der Kohärenzheuristik von einer binären Schlagwort-Überschneidung hin zu einer gewichteten Bewertung, der mögliche Ausbau der Emotionsvokabulare und der pro Säule verfügbaren Rezepte sowie eine fortlaufende Optimierung der Prompts zur weiteren Verbesserung der Trefferqualität des Modells. Damit ist das Fundament für die abschließende Reifung und Verfeinerung der Anwendung gelegt.
