---
title: "Arbeitsbericht – Meilenstein 3: Fertige Anwendung"
author: Marc Gusev
date: 2026-06-29
---

[TOC]

# 1. Einleitung und Projektkontext

Der vorliegende Abschlussbericht dokumentiert den finalen Zustand der Anwendung SemanticBeats (intern unter dem Verzeichnisnamen `musicAgent` geführt), die im Rahmen des Moduls „Angewandte LLMs“ bei Prof. S. v. Klinski entwickelt wurde. SemanticBeats ist eine vollständig clientseitige Webanwendung, die natürlichsprachliche Eingaben in live erzeugte Techno-Musik übersetzt. Die Nutzerin oder der Nutzer formuliert musikalische Absichten als Texteingaben oder durch das Antippen vordefinierter Schaltflächen; ein lokal betriebenes Sprachmodell interpretiert diese Absicht, und die Audioausgabe erfolgt unmittelbar im Browser über die Strudel-Engine.

Während der erste Meilenstein das technische und architektonische Fundament errichtete und der zweite Meilenstein die Anbindung der künstlichen Intelligenz sowie die zugehörige Validierungsschicht realisierte, verfolgt der dritte und abschließende Meilenstein zwei Ziele: zum einen die Gesamtfertigstellung der Anwendung durch die Zusammenführung aller Teilkomponenten zu einem schlüssigen Produkt, zum anderen ein tiefgehendes Testing, das sowohl die erwartungsgemäße Nutzung als auch das Verhalten des Systems bei fehlerhaftem oder unerwartetem Verhalten der künstlichen Intelligenz umfasst.

Der Bericht weist zunächst die Vollständigkeit des implementierten Funktionsumfangs nach, dokumentiert anschließend die durchgeführten Tests entlang des erwarteten Nutzungspfades sowie der Fehler- und Randfälle, unterzieht das System einer kritischen Evaluation hinsichtlich seiner Schwächen und Verbesserungspotenziale und schließt mit einem Gesamtfazit über den vollständigen Entwicklungszyklus.

# 2. Gesamtimplementierung und vollständiger Funktionsumfang

Zum Abschluss des Projekts sind sämtliche im Projektkonzept beschriebenen Funktionen vollständig implementiert und in einem kohärenten Gesamtsystem zusammengeführt. Die Anwendung ist als rein clientseitige Single-Page-Application auf Basis von Vanilla JavaScript mit ES-Modulen umgesetzt; als Build-Werkzeug dient Vite, die automatisierte Testausführung erfolgt über Vitest. Auf ein eigenes Backend wird bewusst verzichtet, da sowohl die Audioverarbeitung als auch die Interpretation der musikalischen Absicht vollständig lokal ablaufen.

Das Zusammenspiel der vier zentralen Teilsysteme bildet den Kern der fertigen Anwendung:

- **Benutzeroberfläche:** Die Oberfläche ist als horizontale Reihe von Säulenkarten gestaltet, von denen jede eine Anzeige des kompilierten Codes, Effektregler, einen Chat-Bereich, eine modusabhängige Schaltflächenreihe sowie Bedienelemente für Stummschaltung und Solo umfasst. Gestalterisch folgt die Oberfläche einem brutalistischen Thema im Stil eines Underground-Techno-Plakats (reines Schwarz, ein einzelner korallenroter Akzent, kondensierte Schrift, scharfe Kanten, Körnungs-Overlay). Eine Erstnutzerführung leitet neue Anwenderinnen und Anwender bei der ersten Verwendung an.
- **Strudel-Engine:** Die Tonerzeugung obliegt der im Browser ausgeführten Strudel-Engine, die durch ein eigenes Modul gekapselt ist und die Initialisierung, Wiedergabe und das Anhalten der Klangausgabe verantwortet.
- **Deterministischer Compiler:** Der Compiler (`src/compiler.js`) erzeugt für jede Säule deterministisch die finale Strudel-Zeichenkette aus dem Zustand: Basismuster → strukturelle Modifikatoren → Regler-Ebene → Effekt-Transformationen. Da bei jeder Änderung vollständig aus dem Zustand neu kompiliert wird, entsteht kein unkontrolliertes Anwachsen der Zeichenketten („String-Drift“).
- **Validierte KI-Pipeline:** Die im zweiten Meilenstein etablierte Sprachmodell-Pipeline (lokales `qwen2.5:7b` über Ollama) ist vollständig in das System eingebettet und durch mehrere deterministische Schutzschichten abgesichert.

Die architektonische Grundlage bildet die Säulenarchitektur. Ein Musikstück wird in fünf unabhängige Klangebenen zerlegt:

```
PILLAR_NAMES = ['drums', 'bass', 'percussion', 'melody', 'transitions']
```

Jede Säule verfügt über ein eigenes Muster, eigene Effektregler, einen eigenen Modellkontext sowie eigene Zustände für Stummschaltung und Solo. Alle aktiven Säulen werden zu einem einzigen Strudel-`stack()`-Ausdruck zusammengeführt.

Auf der Ebene der KI-gestützten Bedienung sind beide vorgesehenen Betriebsmodi pro Säule vollständig nutzbar. Der **Generierungsmodus** (GEN) bestimmt mithilfe des Sprachmodells, *welchen* Klang eine Säule spielt, und berücksichtigt dabei über eine Kohärenzheuristik, was die übrigen Kanäle spielen. Der **Transformationsmodus** (TRX) bestimmt, *wie* der aktive Klang klingt, indem kumulativ Effekte über ein zustandsbasiertes Patch-Verfahren hinzugefügt werden. Ergänzend stehen die **Emotion Recipes** bereit, die technische Effektbezeichnungen durch Gefühlszustände ersetzen und deterministisch unter Umgehung des Sprachmodells angewandt werden. Die musikalische Kohärenz wird zusätzlich durch die Operationen zur Quantisierung auf eine gemeinsame Tonleiter (`lock_to_scale`) sowie zur pegelreduzierenden Kopplung an die Bassdrum (`apply_sidechain`) gewahrt.

# 3. Umfassendes Testing und Qualitätssicherung

Die Qualitätssicherung der fertigen Anwendung gliedert sich in zwei komplementäre Stränge: die Überprüfung des erwartungsgemäßen Verhaltens entlang des regulären Nutzungspfades sowie die gezielte Erprobung von Fehler- und Randfällen, in denen sich das Sprachmodell nicht erwartungsgemäß verhält. Die automatisierte Testausführung erfolgt durchgängig über das Framework Vitest und konzentriert sich bewusst auf die deterministischen Schichten, die das nicht-deterministische Sprachmodell umgeben.

## 3.1 Tests für die erwartete Nutzung

Der reguläre Nutzungspfad („Happy Path“) beschreibt das Verhalten der Anwendung bei gültigen Eingaben und standardgemäßer Bedienung. Im Generierungsmodus formuliert die Nutzerin oder der Nutzer einen Prompt – etwa über das freie Texteingabefeld oder durch das Antippen einer vorgeschlagenen Klang-Schaltfläche, deren Bezeichnung in das Eingabefeld übernommen wird. Das Sprachmodell wählt daraufhin einen passenden Muster-Bezeichner aus dem Katalog der jeweiligen Säule aus und liefert einen Plan, der einen gültigen `selectedId` sowie optionale strukturelle Modifikatoren enthält. Der Compiler überführt diesen Plan in eine Strudel-Zeichenkette, die zunächst als Vorschau dargestellt wird; nach Bestätigung durch die Nutzerin oder den Nutzer wird das Resultat in den Gesamt-`stack()` übernommen und wiedergegeben.

Im Transformationsmodus liefert das Modell auf einen gültigen Prompt hin ein flaches Effekt-Patch, das in den Transformationszustand der Säule eingefügt wird. Da der Compiler stets aus dem Basismuster und dem aktuellen Zustand neu kompiliert, bleiben bereits gesetzte Effekte erhalten, was die kumulative Bedienlogik einer Mischpult-Metapher widerspiegelt. Der getestete reguläre Ablauf umfasst ferner die unmittelbare, deterministische Anwendung der Emotion Recipes, die Bedienung der Effektregler – welche ohne erneuten Modellaufruf aus dem persistierten Zustand neu kompilieren – sowie die korrekte Verarbeitung expliziter Direktbefehle (etwa „set reverb 0.5“) durch die vorgelagerte Befehlserkennung.

Die zugehörigen automatisierten Tests bestätigen insbesondere, dass gültige Pläne von der Validierungslogik (`validatePlan`) akzeptiert werden, dass die zustandsbasierte Zusammenführung der Effekt-Patches (`mergeLlmTransformPatch`) zulässige Werte korrekt übernimmt und dass jedes Emotion Recipe ausschließlich für die jeweilige Säule zulässige Effekte mit Werten innerhalb der definierten Grenzen verwendet.

## 3.2 Tests bei KI-Fehlverhalten und Edge Cases

Aufgrund der probabilistischen Natur von Sprachmodellen kommt der Erprobung jener Szenarien, in denen sich die künstliche Intelligenz *nicht* erwartungsgemäß verhält, besondere Bedeutung zu. Die tragende Konstruktionsregel lautet, dass jeder Pfad der Modellanbindung im Fehlerfall den Wert `null` zurückgibt und niemals eine unbehandelte Ausnahme auslöst; sämtliche nachgelagerten Komponenten sind darauf ausgelegt, diesen Wert zu tolerieren. Die folgenden Fehler- und Randfälle wurden gezielt betrachtet:

- **Halluzinierte Bezeichner:** Nennt das Modell einen `selectedId`, der im Katalog der Säule nicht existiert, weist die Validierung (`validatePlan`) die Antwort zurück und liefert `null`. Dadurch wird verhindert, dass ein ungültiger Verweis den Compiler erreicht und dort einen Syntaxfehler in der Strudel-Engine verursacht. Der Zustand der Säule bleibt unverändert.
- **Unvollständige oder fehlerhafte Antworten:** Liefert das Modell ein syntaktisch fehlerhaftes oder unvollständiges JSON-Objekt, schlägt die Validierung an, der Aufruf liefert `null`, und es findet keine Zustandsänderung statt.
- **Unerwartete oder bereichsverletzende Ausgaben:** Liefert das Modell numerische Modifikatoren außerhalb der zulässigen Grenzen (etwa eine Geschwindigkeit außerhalb des Bereichs von 0,25 bis 4,0), wird die Antwort verworfen. Im Transformationsmodus werden Schlüssel, die für die betreffende Säule nicht zulässig sind, bei der Zusammenführung stillschweigend ignoriert.
- **„Syntax-Creep“:** Da dem Modell grundsätzlich niemals roher Strudel-Code übergeben wird, sondern lediglich die Metadaten der Muster, ist die Wahrscheinlichkeit deutlich verringert, dass das Modell selbst Code statt strukturierter Daten zurückliefert. Sollte dennoch unerwarteter Inhalt auftreten, wird dieser durch die Validierung abgefangen.
- **Nichterreichbarkeit des Modelldienstes und Zeitüberschreitungen:** Ist der lokale Modelldienst nicht verfügbar oder antwortet er nicht in angemessener Zeit, wird der Fehler abgefangen und in den neutralen Rückgabewert überführt, ohne dass die laufende Wiedergabe unterbrochen wird.
- **Fehlerhafte Kompilierung:** Liefert der Compiler aufgrund eines Randfalls eine leere Zeichenkette, wird die betreffende Spur beim Zusammensetzen des Gesamt-`stack()` übersprungen, und ein zuvor gesicherter Transformationszustand wird wiederhergestellt.

Die Reaktion der Benutzeroberfläche auf diese Fälle ist durchgängig nicht-disruptiv gestaltet: Anstatt einen Fehlerzustand sichtbar werden zu lassen, verbleibt die Anwendung im zuletzt gültigen Zustand. Der Vorschau- und Bestätigungsmechanismus stellt zudem sicher, dass eine unerwünschte Veränderung verworfen und der vorherige Zustand wiederhergestellt werden kann, bevor sie wirksam wird. Auf diese Weise bleibt die Stabilität des Gesamtsystems unabhängig von der Qualität einer einzelnen Modellantwort gewahrt; selbst eine vollständig fehlerhafte Ausgabe kann das System nicht in einen ungültigen Zustand versetzen.

# 4. Kritische Evaluation

## 4.1 Mögliche Schwächen und Fehlerquellen

Trotz der erreichten Stabilität stößt das System in mehreren Bereichen an Grenzen, die im Sinne einer offenen Reflexion zu benennen sind.

Eine wesentliche Einschränkung betrifft die **Latenz der Modellaufrufe**. Da nahezu jede Interaktion im Generierungs- und Transformationsmodus einen Aufruf des Sprachmodells auslöst und die Antwort als zusammenhängender Block abgewartet wird, entsteht eine spürbare Verzögerung zwischen Eingabe und hörbarem Resultat. Diese Latenz steht in einem Spannungsverhältnis zum angestrebten unmittelbaren, spielerischen Charakter der Anwendung.

Eng damit verbunden ist die **Abhängigkeit vom Prompt-Design**. Die Qualität der Ergebnisse hängt maßgeblich von der Formulierung der Eingabe sowie von der Gestaltung der hinterlegten Prompts ab. Zwar wurde dieser Einfluss durch eine Produzentenrolle, Beispiel-Eingaben (Few-Shot) und strukturierte Ausgabeschemata abgemildert, doch verbleibt eine Restunsicherheit: Mehrdeutige oder ungewöhnliche Eingaben können zu einer Auswahl führen, die zwar formal gültig ist, der musikalischen Absicht der Nutzerin oder des Nutzers jedoch nicht entspricht.

Eine dritte Grenze ergibt sich aus den **Einschränkungen der Sound-Library**. Da das Sprachmodell ausschließlich Bezeichner aus einem hartkodierten Katalog auswählt, ist die klangliche Ausdrucksvielfalt der Anwendung unmittelbar durch den Umfang dieses Katalogs begrenzt. Diese bewusste Entscheidung gewährleistet zwar die Stabilität, beschränkt jedoch die kreative Bandbreite auf das im Vorfeld kuratierte Repertoire. Ferner ist die Kohärenzheuristik im Generierungsmodus als grobe, binäre Überschneidung von Schlagworten ausgelegt und kann musikalische Passung daher nur näherungsweise abbilden.

## 4.2 Mögliche Verbesserungen

Aus den genannten Schwächen lassen sich konkrete Ansätze für künftige Optimierungen ableiten.

Zur Verringerung der **Latenz** bietet sich eine weitere Optimierung des lokalen Modell-Deployments an, etwa durch den Einsatz quantisierter oder kleinerer, aufgabenspezifisch feinabgestimmter Modelle, durch das Vorhalten häufiger Antworten oder durch eine streaming-basierte Verarbeitung der Modellausgabe. Bereits die im Projektverlauf getroffene Entscheidung für ein lokales Modell anstelle einer cloudbasierten Anbindung hat die Latenz- und Verfügbarkeitssituation gegenüber einem externen Dienst entscheidend verbessert.

Im Hinblick auf die **Funktionsvielfalt** ist eine Erweiterung der Transformationsmodi denkbar, etwa durch zusätzliche Effekttypen, durch eine größere Auswahl an Emotion Recipes pro Säule oder durch eine Ausweitung des Klangkatalogs. Die modulare, registry-basierte Struktur der Transformations- und Klangbibliotheken begünstigt eine solche Erweiterung, ohne dass die übrigen Komponenten angepasst werden müssten.

Schließlich könnte die musikalische Kohärenz durch ein **feingranulareres Harmonic-Locking** weiter gestärkt werden. Anstelle der gegenwärtig binären Schlagwort-Überschneidung wäre eine gewichtete Bewertung der klanglichen Passung denkbar, ebenso eine engere Verzahnung der tonleiter- und sidechain-basierten Kohärenzoperationen mit den KI-gestützten Modi, sodass harmonische und rhythmische Stimmigkeit über alle Säulen hinweg noch zuverlässiger gewährleistet wird.

# 5. Gesamtfazit und Projektabschluss

Mit dem dritten Meilenstein erreicht SemanticBeats den Zustand einer vollständig implementierten, in sich schlüssigen und gründlich getesteten Anwendung. Der Entwicklungszyklus führte von der Errichtung des technischen Fundaments und der Säulenarchitektur über die Integration und Absicherung der künstlichen Intelligenz bis hin zur Gesamtfertigstellung und umfassenden Qualitätssicherung.

Als tragende Erkenntnis des gesamten Vorhabens erweist sich die strikte architektonische Trennung zwischen dem interpretierenden Sprachmodell und dem ausführenden, deterministischen Compiler. Indem das Modell ausschließlich strukturierte Bezeichner und Parameter ausgibt und jede Ausgabe gegen einen geschlossenen Wertebereich validiert wird, gelang es, die inhärente Unzuverlässigkeit eines Sprachmodells wirksam einzuhegen und gleichzeitig dessen interpretierende Stärke nutzbar zu machen. Die im Projektverlauf gesammelten Erfahrungen – insbesondere die schrittweise Eingrenzung der Modellrolle von der Codeerzeugung hin zur reinen Auswahl strukturierter Bezeichner sowie die Rücknahme der cloudbasierten Anbindung aufgrund unzureichender Kontingente – haben die finale Architektur maßgeblich geprägt.

Das Projekt zeigt exemplarisch, wie ein Sprachmodell als interpretierende Schicht in eine kreative Anwendung eingebettet werden kann, ohne die Vorhersagbarkeit und Stabilität des Gesamtsystems zu gefährden. Die benannten Schwächen und Verbesserungspotenziale eröffnen tragfähige Anknüpfungspunkte für eine künftige Weiterentwicklung. In seinem gegenwärtigen Zustand erfüllt SemanticBeats die im Projektkonzept formulierten Anforderungen und steht als funktionsfähige, robuste und nachvollziehbar dokumentierte Anwendung zum Abschluss bereit.
