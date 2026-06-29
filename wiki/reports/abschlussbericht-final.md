---
title: "Abschlussbericht Übung 2: SemanticBeats"
subtitle: "Kurs: Angewandte LLMs – Verfasser: Marc Gusev"
author: Marc Gusev
date: 2026-06-29
lang: de
documentclass: scrartcl
papersize: a4
fontsize: 11pt
geometry: margin=2.5cm
toc: true
toc-depth: 2
numbersections: false
header-includes:
  - \usepackage{parskip}
  - \usepackage{microtype}
  - \usepackage{xcolor}
  - \definecolor{codebg}{RGB}{245,245,245}
  - \lstset{breaklines=true,breakatwhitespace=false,basicstyle=\ttfamily\footnotesize,columns=fullflexible,keepspaces=true,showstringspaces=false,frame=single,framerule=0pt,backgroundcolor=\color{codebg},xleftmargin=4pt,xrightmargin=4pt,aboveskip=8pt,belowskip=8pt}
---

# 1. Beschreibung der durchgeführten Arbeiten

Dieser Abschlussbericht fasst die Arbeit an SemanticBeats zusammen, die ich im Rahmen der zweiten Übung des Moduls „Angewandte LLMs“ bei Prof. S. v. Klinski entwickelt habe. Das Projekt läuft intern unter dem Verzeichnisnamen `musicAgent`; beide Namen meinen dasselbe. SemanticBeats ist eine reine Browser-Anwendung, die Texteingaben in live erzeugte Techno-Musik übersetzt. Im Folgenden gehe ich die drei Meilensteine chronologisch durch – vom technischen Fundament über die KI-Integration bis zur fertigen, getesteten Anwendung.

## 1.1 Projektsetup und Einrichtung der Entwicklungsumgebung

Den Anfang machte ein bewusst schlanker Tech-Stack, der komplett im Browser läuft. Die App ist eine clientseitige Single-Page-Application auf Basis von Vanilla JavaScript mit ES-Modulen. Auf ein großes Framework habe ich verzichtet – das hält die Abhängigkeiten klein und gibt mir die volle Kontrolle über den State und die Anbindung der Audio-Engine. Als Build-Tool und Dev-Server dient Vite, dessen schneller Hot-Reload das iterative Arbeiten deutlich beschleunigt hat. Die Tests laufen von Anfang an über Vitest, sodass ich die deterministische Logik testgetrieben entwickeln konnte.

Eine zentrale Architekturentscheidung war der Verzicht auf ein eigenes Backend. Sowohl die Audioverarbeitung als auch die Interpretation der Eingaben laufen vollständig lokal – im Browser bzw. über einen lokal installierten Modelldienst. Das spart Betriebsaufwand, macht die App unabhängig von externer Server-Infrastruktur und sorgt nebenbei für Datenschutz, weil die Eingaben das System nie verlassen.

Zum Tech-Stack gehört vor allem die Strudel-Engine, eine Live-Coding-Umgebung für Musik, die direkt im Browser läuft. Ich spreche sie über ein eigenes Wrapper-Modul an, das Initialisierung des Web-Audio-Kontexts, Wiedergabe und Stop kapselt. Browser starten den Web-Audio-Kontext aus Missbrauchsschutz erst nach einer echten Nutzerinteraktion – deshalb ist die Initialisierung der Engine an die erste Geste des Nutzers gekoppelt. Auch wenn der Code überwiegend reines JavaScript ist, habe ich ihn typsicher gedacht: klare Schnittstellen, dokumentierte Funktionssignaturen und eng gefasste Wertebereiche. Das hat sich über alle drei Meilensteine hinweg in der Wartbarkeit ausgezahlt.

## 1.2 Versionskontrolle und Projektstruktur

Versioniert wird durchgängig mit Git, in kleinen, thematisch sauber getrennten Commits. Jeder Schritt ist damit nachvollziehbar und im Zweifel einzeln zurückrollbar. Wie wertvoll das ist, hat sich konkret beim gescheiterten Cloud-Experiment gezeigt: Vor der testweisen Anbindung des Cloud-Modells hatte ich einen sauberen Commit als Wiederherstellungspunkt gesetzt. Als der Versuch an der API-Quota scheiterte, konnte ich präzise dorthin zurück – ohne die anbieterunabhängigen Verbesserungen wieder zu verlieren.

Der Code ist flach und modular organisiert. Die wichtigsten Module sind: Wrapper der Audio-Engine, die hartkodierte Sound-Library, der deterministische Compiler, die LLM-Anbindung, die UI und die Anwendungssteuerung, die den gemeinsamen State hält und alles verdrahtet. Das Herzstück ist die Säulenarchitektur, auf die ich in Kapitel 2 genauer eingehe. Diese klare Trennung der Zuständigkeiten hat mehrere tiefe Umbauten überstanden, ohne dass das Gesamtsystem instabil wurde.

Das folgende Diagramm zeigt, wie das Projekt aufgebaut ist. Die Anwendungssteuerung (`app.js`) bildet den Kern und verbindet die übrigen Module.

```mermaid
flowchart TD
    APP["app.js<br/>Anwendungssteuerung · State"]
    UI["UI<br/>Säulenkarten, Chips, Regler"]
    LLM["llm.js<br/>LLM-Anbindung"]
    VAL["validate.js<br/>Validierung"]
    LIB["soundLibrary.js<br/>Sound-Library"]
    COMP["compiler.js<br/>Compiler"]
    ENG["Audio-Engine-Wrapper<br/>Strudel-Engine"]

    APP --- UI
    APP --- LLM
    APP --- VAL
    APP --- COMP
    APP --- ENG
    COMP --- LIB
```

*Abbildung 1: Modulaufbau von SemanticBeats. Die Anwendungssteuerung verbindet UI, LLM-Anbindung, Validierung, Compiler und Audio-Engine; der Compiler greift auf die Sound-Library zu.*

## 1.3 Implementierung der nicht-KI-gestützten Basisfunktionalität (Meilenstein 1)

Meilenstein 1 ging um das deterministische Fundament: Audio-Engine, Sound-Library, Compiler und die Basis-UI mit Onboarding. Die Tonausgabe läuft über die Strudel-Engine, angesprochen durch den Wrapper. Die Wiedergabe nutzt Hot-Patching – die laufende Schleife wird live aktualisiert, ohne sie neu zu starten. Tempo-Änderungen behandle ich separat und reiche sie direkt an die Engine durch, ohne den ganzen Klangstapel neu aufzubauen.

Alle abspielbaren Muster liegen in einer hartkodierten, nach Säulen sortierten Sound-Library. Jedes Muster hat eine eindeutige ID, einen Anzeigenamen, Tags und den eigentlichen Strudel-Code. Diese Library ist die zentrale Leitplanke des Projekts: Das später angebundene LLM wählt nur IDs daraus aus und schreibt zu keinem Zeitpunkt selbst Code. Der Compiler baut aus dem State pro Säule die finale Code-Zeichenkette – vom Basismuster über die strukturellen Modifikatoren bis zu den Reglerwerten und der Transformationsschicht. Vor jeder Wiedergabe läuft der erzeugte Code noch durch eine Validierungsschicht, die leere Eingaben, Markdown-Reste, unausgeglichene Klammern und unbekannte Funktionen abfängt.

Schon in dieser Phase gab es zwei wichtige Kurskorrekturen. Erstens: weg von reiner Oszillator-Synthese, hin zu echten Samples – Aufnahmen der klassischen Drumcomputer Roland TR-808 und TR-909 plus Instrumentensounds aus etablierten Libraries. Zweitens: die Rolle des LLM Schritt für Schritt von „generiert Code“ auf „gibt nur strukturierte Daten aus“ zurückgestutzt. Beide Richtungswechsel beschreibe ich in Kapitel 3 ausführlich.

## 1.4 Schrittweise Integration der KI-Schnittstellen (Meilenstein 2)

Meilenstein 2 war die Brücke zwischen der nativen Audio-Engine und der eigentlichen KI-Schnittstelle. Kern ist die Anbindung eines Sprachmodells, das Texteingaben entgegennimmt und in strukturierte, maschinenlesbare Anweisungen übersetzt. Als Backend läuft ein lokal über Ollama betriebenes Modell vom Typ `qwen2.5:7b`. Die Kommunikation läuft per HTTP `POST` an den lokalen Endpunkt des Modelldienstes; die Antwort hole ich als kompletten Block, nicht als Stream. Damit der Browser-Client auf den lokalen Dienst zugreifen darf, war eine passende CORS-Freigabe nötig.

Die LLM-Anbindung steckt gekapselt in `src/llm.js` und stellt nach außen stabile Signaturen bereit. Im Kern gibt es zwei Funktionen: `generateTransformationPlan` wählt im Generierungsmodus ein Klangmuster für eine Säule aus, `generateTransformPatch` erzeugt im Transformationsmodus ein Effekt-Patch. Beide geben im Fehlerfall ausnahmslos `null` zurück. Um das Modell herum liegen mehrere deterministische Schutzschichten: eine vorgelagerte Direktbefehlserkennung für explizite Kommandos, die Plan-Validierung im Generierungsmodus und die Patch-Zusammenführung im Transformationsmodus, die unzulässige Keys verwirft. Auf dieser Basis habe ich die beiden Modi sowie die einsteigerfreundlichen Emotion Recipes umgesetzt und in die UI eingebaut.

## 1.5 Finale Test- und Qualitätssicherungsphasen (Meilenstein 3)

Meilenstein 3 hatte zwei Ziele: alle Teile zu einem stimmigen Produkt zusammenführen und gründlich testen – sowohl die normale Nutzung als auch das Verhalten, wenn sich die KI danebenbenimmt. Die automatisierten Tests laufen über Vitest und konzentrieren sich bewusst auf die deterministischen Schichten rund um das nicht-deterministische Modell. Geprüft werden vor allem die Validierungslogik, das Mergen der Effekt-Patches, die Korrektheit der Emotion Recipes und die Stabilität der Schnittstellen im Fehlerfall. Was sich automatisiert schlecht testen lässt – die klangliche Wirkung der Muster und die Darstellung der UI –, habe ich bewusst manuell geprüft. Am Ende dieser Phase war SemanticBeats vollständig, in sich stimmig und gründlich getestet.

# 2. Beschreibung der erreichten Ergebnisse und fertiggestellte Anwendung

Zum Projektende sind alle im Konzept geplanten Funktionen umgesetzt und zu einem zusammenhängenden System verbunden. Mit SemanticBeats lässt sich mit wenigen Worten oder Klicks ein mehrschichtiger Techno-Track in Echtzeit aufbauen, verändern und abspielen. Der folgende Abschnitt beschreibt die fertige App in ihren wichtigsten Facetten.

## 2.1 Die Säulenarchitektur als gedankliches Modell

Die Grundidee: Ein Track besteht aus mehreren unabhängigen Klangebenen – den Säulen (engl. *pillars*). Der Nutzer bearbeitet jeweils eine Ebene und folgt dabei drei Schritten: einen Klang für die Ebene wählen, ihn über Gefühl oder Worte anpassen, alle Ebenen gemeinsam abspielen. Nach mehreren Anpassungen im Projektverlauf besteht der finale Satz aus fünf Live-Säulen:

```
PILLAR_NAMES = ['drums', 'bass', 'percussion', 'melody', 'transitions']
```

Jede Säule hat eine klar abgegrenzte musikalische Rolle. Die Tabelle gibt den Überblick:

| Säule | Musikalische Rolle | Typische Klänge |
|---|---|---|
| `drums` | Rhythmisches Fundament | Kicks, Claps, Hi-Hats |
| `bass` | Tieftonbewegung | Basslinien, Sub, Rumble |
| `percussion` | Rhythmische Textur | Hi-Hats, Rides, Shaker |
| `melody` | Harmonischer Inhalt | Synthesizer, Arpeggios, Leads |
| `transitions` | Atmosphäre und Spannung | Sweeps, Effekte, Auf- und Abbau |

*Abbildung 2: Die fünf Live-Säulen der SemanticBeats-Architektur und ihre musikalischen Rollen.*

Jedes Säulenobjekt hält neben Name und aktuell kompiliertem Code unter anderem die ID des gewählten Musters, die strukturellen Modifikatoren, die Reglerwerte und den aktiven Transformationszustand. Dank dieser Persistenz lassen sich Regleränderungen neu kompilieren, ohne das LLM erneut aufzurufen. Alle aktiven Säulen werden am Ende zu einem einzigen Strudel-`stack()`-Ausdruck zusammengeführt, der alle Ebenen gleichzeitig abspielt.

## 2.2 Das Zusammenspiel aus Sound-Library, Compiler und Strudel-Engine

Im Zentrum steht der Datenfluss durch drei deterministische Komponenten, der die abstrakte musikalische Absicht in hörbaren Klang übersetzt.

Die **Sound-Library** (`soundLibrary.js`) ist der kuratierte Vorrat aller spielbaren Muster, sortiert nach Säulen. Jedes Muster hat eine ID, einen Anzeigenamen, Tags und den hinterlegten Strudel-Code. Sie ist die einzige Quelle für ausführbaren Code im System. Weil die Muster reine Daten sind, lässt sich der Klangvorrat erweitern oder umbauen, ohne die übrige Logik anzufassen – das hat mehrere klangliche Neuausrichtungen im Projekt enorm erleichtert.

```js
export const soundLibrary = {
  drums: [
    { id: "kick_sine_44", name: "Sine Kick 4/4",
      tags: ["kick", "pounding", "heavy", "hypnotic"],
      code: `s("bd:0*4").bank("RolandTR909")` },
    // ...
  ],
  bass: [ /* ... */ ],
  percussion: [ /* ... */ ],
  melody: [ /* ... */ ],
  transitions: [ /* ... */ ],
};
```

*Listing 1: Aufbau der Sound-Library. Das LLM wählt nur die `id`, der `code` bleibt fest hinterlegt.*

Der **deterministische Compiler** (`src/compiler.js`) baut pro Säule aus dem State die finale Strudel-Zeichenkette. Die Kette ist immer dieselbe: Basismuster → strukturelle Modifikatoren → Regler-Ebene → Effekt-Transformationen. Weil bei jeder Änderung komplett aus dem State neu kompiliert wird, gibt es kein unkontrolliertes Anwachsen oder Auseinanderdriften der Strings („String-Drift“). Zwei zentrale Invarianten: Der Basiscode wird immer geklammert, um Vorrangfehler zu vermeiden, und Stummschaltung wird über einen Gain von 0 abgebildet, statt die Spur aus dem Stack zu werfen.

```js
function compileTrack(plan, pillarName, pillar) {
  const pattern = soundLibrary[pillarName].find(p => p.id === plan.selectedId)
                  ?? soundLibrary[pillarName][0];
  let code = `(${pattern.code})`;                      // Basis immer klammern
  if (mods.slowdown > 1)            code += `.slow(${mods.slowdown})`;
  if (mods.speed && mods.speed !== 1) code += `.fast(${mods.speed})`;  // .fast, nicht .speed (Pitch)
  const effectiveGain = pillar.muted ? 0 : pillar.knobs.gain;          // mute = gain(0)
  code = applyKnobs(code, pillarName, pillar.knobs, effectiveGain);
  code = applyTransforms(code, pillar.transforms ?? {});
  return code;
}
```

*Listing 2: Kern des Compilers. Aus `selectedId` und State entsteht deterministisch die finale Zeichenkette.*

Die **Strudel-Engine** nimmt schließlich die fertige, validierte Zeichenkette und macht Klang daraus. Sie ist im Wrapper-Modul (`src/strudel.js`) gekapselt, das Web-Audio-Init, Wiedergabe per Hot-Patching und Stop übernimmt. Das Ganze ist eine gerichtete Kette: Die Library liefert die Bausteine, der Compiler fügt sie deterministisch zu gültigem Code zusammen, die Engine bringt ihn zum Klingen.

```js
// Init: Sample-Packs einmalig vorladen
await initStrudel({
  prebake: () => Promise.all([
    samples('https://raw.githubusercontent.com/felixroos/dough-samples/main/tidal-drum-machines.json'),
    samples('github:tidalcycles/dirt-samples')
  ])
});

// Wiedergabe als Hot-Patching: aktualisiert die laufende Schleife live, ohne Neustart
export function play(code) {
  evaluate(code, true);
}
```

*Listing 3: Engine-Wrapper. `initStrudel` lädt die Sample-Packs vor; `evaluate(code, true)` patcht den laufenden Loop live.*

## 2.3 KI-gestützte Bedienung und Modi

Beide geplanten Betriebsmodi sind pro Säule voll nutzbar. Der **Generierungsmodus** (GEN) bestimmt mithilfe des LLM, *welchen* Klang eine Säule spielt. Das Modell wählt eine Muster-ID aus dem Katalog der Säule und berücksichtigt über eine Kohärenzheuristik, was die anderen Kanäle gerade spielen. Der **Transformationsmodus** (TRX) bestimmt, *wie* der aktive Klang klingt, indem über ein zustandsbasiertes Patch-Verfahren kumulativ Effekte dazukommen. Ergänzend gibt es die **Emotion Recipes**: Sie ersetzen technische Effektnamen durch Gefühlszustände wie „Dark“, „Dreamy“ oder „Gritty“ und werden deterministisch – unter Umgehung des LLM – angewandt. Den musikalischen Zusammenhalt sichern zusätzlich zwei Operationen: Quantisierung auf eine gemeinsame Tonleiter (`lock_to_scale`) und pegelreduzierende Kopplung an die Bassdrum (`apply_sidechain`).

## 2.4 Benutzeroberfläche und Erstnutzerführung

Die UI ist eine horizontale Reihe von Säulenkarten. Jede Karte zeigt den kompilierten Code, Effektregler, einen Chat-Bereich, eine modusabhängige Button-Reihe (Chips) und Bedienelemente für Mute und Solo. Optisch ist das Ganze brutalistisch im Stil eines Underground-Techno-Plakats gehalten: reines Schwarz, ein einziger korallenroter Akzent, kondensierte Versalien, scharfe Kanten, eine dezente Körnungstextur. Eine wichtige Renderregel sorgt dafür, dass die Regler immer den aktuellen State der Säule lesen und nicht versehentlich auf Defaults zurückspringen.

![Dashboard und Transport-Controls](../../raw/screenshotDashboard.png)
*Abbildung 3: Dashboard und Transport-Controls der fertigen Anwendung.*

Für den Einstieg gibt es ein Onboarding: eine Begrüßungskarte mit dem Titel „SEMANTIC BEATS“ und eine mehrstufige Spotlight-Tour, die direkt über der echten UI die drei Kernschritte erklärt. Weil der Web-Audio-Kontext erst nach einer Nutzergeste starten darf, ist das Onboarding zugleich der Moment, in dem die Web-Audio-Initialisierung ausgelöst wird. Die Tour läuft einmalig, ihr Abschluss landet im lokalen Speicher des Browsers, und sie lässt sich jederzeit über einen Button in der Kopfzeile erneut starten.

![Onboarding und Web-Audio-Initialisierung](../../raw/screenshotOnboarding.png)
*Abbildung 4: Onboarding-Prozess und Web-Audio-Initialisierung.*

# 3. Beschreibung der Probleme und Herausforderungen

Der Weg zu SemanticBeats hatte ein paar harte Brocken, die teils größere architektonische Richtungswechsel erzwungen haben. Die sind wichtig, um die finale Architektur zu verstehen – sie ist nämlich direkt aus diesen Lehren entstanden. Hier die drei prägendsten Probleme und wie ich sie gelöst habe.

## 3.1 Die klanglichen Grenzen reiner Audio-Synthese

Das erste Problem war der Klang selbst. Ursprünglich lief die Klangerzeugung komplett über Oszillator-Synthese, ohne externe Samples. Reizvoll war das, weil es ohne jede Abhängigkeit von Aufnahmen auskam – alles aus reinen Wellenformen. In der Praxis klang es aber einfach schlecht: dünn, steril, ohne die Wucht und Wärme echter Techno-Produktionen. Gerade die genretypischen Drums ließen sich rein synthetisch nicht überzeugend nachbauen.

Die Lösung war der Wechsel zu echten Samples: Aufnahmen der klassischen Drumcomputer Roland TR-808 und TR-909 plus Instrumentensounds aus etablierten Libraries. Entscheidend dafür, dass dieser Umbau schmerzlos blieb, war die schon vorhandene Trennung: Weil die Muster reine Daten in der Sound-Library sind, betraf der Wechsel nur die Library selbst – Compiler, Engine und UI blieben unangetastet. Das war der erste handfeste Beweis, dass die datengetriebene Klangverwaltung sich lohnt.

## 3.2 Das Risiko von Syntaxfehlern bei Raw-Code-Generierung

Das zweite und folgenreichste Problem war die Rolle des LLM. In den frühesten Versionen sollte das Modell direkt rohen Strudel-Code schreiben. Klingt erstmal naheliegend, weil man so die volle generative Kraft des Modells nutzt. In der Praxis kam Murks raus: unausgeglichene Klammern, erfundene Funktionsnamen, syntaktisch unvollständige Ausdrücke. Ein einziger solcher Fehler reicht, um die Strudel-Engine abzuschießen und die laufende Wiedergabe zu killen. Die probabilistische Natur des Modells passt schlicht nicht zu einer Engine, die strikt korrekte Syntax verlangt.

Die Lösung war der Pivot zu einer „IDs-only“-Pipeline. Über mehrere Schritte habe ich die Verantwortung des Modells eingedampft, bis es nur noch strukturierte Daten ausgibt: Muster-IDs plus Modifikatoren bzw. Effekt-Transformationen. Der ganze echte Code bleibt in der Library und im Compiler. Diese strikte Trennung zwischen interpretierender Instanz (LLM) und ausführender Instanz (Compiler) ist das tragende Prinzip der finalen Architektur. Verstärkt wird sie dadurch, dass das Modell nie den rohen Strudel-Code zu sehen bekommt, sondern nur die Metadaten eines Musters. Das verhindert „Syntax-Creep“ – den Effekt, dass ein Modell, das Code sieht, eher selbst Code statt Daten zurückgibt. Dazu kommt die Invariante, dass jede vom Modell genannte ID gegen den geschlossenen Katalog der Säule validiert wird, sodass halluzinierte IDs den Compiler nie erreichen.

## 3.3 Das Quota-Limit der kostenfreien Gemini-API

Das dritte Problem hing an der Wahl des Anbieters und war zugleich technisch und wirtschaftlich. Versuchsweise habe ich das lokale Modell durch Google Gemini ersetzt. Qualitativ war das ein klarer Sprung nach oben – die musikalischen Absichten wurden präziser interpretiert, die Auswahlen waren kohärenter. Das Problem war die API-Quota: Der kostenlose Tarif erlaubt nur 20 Requests pro Tag. Für eine App, in der fast jede Interaktion einen Modellaufruf auslöst, ist das schlicht unbrauchbar. Nach wenigen Minuten normaler Nutzung war das Tageskontingent leer und die Kernfunktion tot.

Die Lösung war, das Experiment temporär zurückzurollen und sauber zu isolieren. Dank des vorab gesetzten Git-Wiederherstellungspunkts konnte ich die Cloud-Anbindung präzise zurücknehmen und auf das lokale Modell zurückgehen, das kostenlos, unbegrenzt und offline läuft. Als finales Backend dient seitdem `qwen2.5:7b` lokal über Ollama. Wichtig: Die anbieterunabhängigen Verbesserungen aus dem Gemini-Versuch – Prompts in einer Produzentenrolle, Few-Shot-Beispiele, strukturierte Ausgabeschemata – habe ich vollständig behalten und ins lokale Setup übernommen. Die Quota-Erfahrung floss direkt in die Fehlerbehandlung ein und hat klargemacht, wie viel ein kontingentfreies lokales Modell als grundlegendster Fallback wert ist.

# 4. Reflexion: Was wurde erreicht, was nicht, warum?

Zum Abschluss eine ehrliche Einschätzung: Was lief gut, was blieb hinter dem Plan zurück, und warum.

## 4.1 Was funktioniert

In den wesentlichen Punkten trifft SemanticBeats die Ziele. Die **deterministische Audio-Engine** im Zusammenspiel mit Library und Compiler arbeitet zuverlässig und vorhersagbar: Aus einem gegebenen State entsteht immer dieselbe, syntaktisch korrekte Strudel-Zeichenkette, und die Wiedergabe per Hot-Patching läuft ohne Aussetzer. Die **reaktive UI** spiegelt den State jeder Säule sauber wider; die Renderregel verhindert zuverlässig, dass Reglerwerte versehentlich zurückspringen. Besonders gut funktioniert die **fehlerfreie ID-Validierung**: Weil jede vom Modell genannte ID gegen den geschlossenen Katalog geprüft wird, fange ich die Unzuverlässigkeit des LLM komplett ab. Selbst eine grob falsche oder unvollständige Antwort kann das System nicht in einen ungültigen Zustand bringen – sie wird zuverlässig zu `null`, und der letzte gültige State bleibt erhalten. Die strikte Trennung von interpretierender und ausführender Instanz ist damit die tragende Errungenschaft des ganzen Projekts.

## 4.2 Was nicht wie geplant umgesetzt werden konnte

Nicht erreicht habe ich die ursprünglich angedachte Vision: direkte, unlimitierte Live-Generierung über eine starke, frei zugängliche Cloud-API. Die qualitativ überlegene Gemini-Anbindung ist nicht an der Technik gescheitert, sondern an wirtschaftlichen und Quota-Restriktionen des Anbieters. Die 20 Requests pro Tag im Free-Tier stehen in unauflösbarem Widerspruch zum Interaktionsmodell der App, das fast jede Bedienhandlung an einen Modellaufruf koppelt. Der erzwungene Rückgriff aufs lokale Modell ist deshalb beides: pragmatische Lösung und bewusster Kompromiss. Die App gewinnt Unabhängigkeit, Kostenfreiheit und Datenschutz – zahlt aber mit etwas weniger Interpretationsqualität gegenüber den stärksten Cloud-Modellen.

## 4.3 Schwächen und potenzielle Fehlerquellen

Trotz der Stabilität gibt es Grenzen, die ich offen benennen will. Die größte ist die **Latenz der Modellaufrufe**: Weil fast jede Interaktion einen Aufruf auslöst und ich die Antwort als ganzen Block abwarte, liegt eine spürbare Verzögerung zwischen Eingabe und hörbarem Ergebnis. Das beißt sich mit dem eigentlich angestrebten unmittelbaren, spielerischen Charakter. Eng damit verbunden ist die **Abhängigkeit von der Qualität der Sound-Library**: Da das Modell nur IDs aus dem hartkodierten Katalog wählt, ist die klangliche Bandbreite direkt durch dessen Umfang gedeckelt. Das gibt Stabilität, begrenzt die Kreativität aber auf das vorab kuratierte Repertoire. Und die **Kohärenzheuristik** im Generierungsmodus ist nur eine grobe, binäre Tag-Überschneidung – musikalische Passung bildet sie bestenfalls näherungsweise ab. Bei mehrdeutigen Prompts kann eine Auswahl rauskommen, die formal gültig ist, aber nicht das trifft, was der Nutzer eigentlich wollte.

# 5. Lessons Learned und zukünftige Verbesserungen

Über den reinen Funktionsumfang hinaus hat mir das Projekt einiges über das Bauen von Software mit stochastischen Komponenten beigebracht. Diese Erkenntnisse und konkrete nächste Schritte fasse ich hier zusammen.

## 5.1 Software-Engineering mit stochastischen Systemen

Die wichtigste Lehre betrifft den Unterschied zwischen deterministischen und stochastischen Bausteinen in einem System. Ein LLM ist von Natur aus probabilistisch: Es liefert keine garantierten, nur wahrscheinliche Ausgaben, und selbst bei gleicher Eingabe kann das Ergebnis variieren. So eine Komponente direkt an etwas zu hängen, das strikte Korrektheit verlangt – hier eine Engine, die nur gültigen Code frisst –, führt zwangsläufig zu Instabilität. Konsequenz: Das stochastische Element darf nie direkt auf das deterministische System wirken. Dazwischen gehört eine übersetzende, prüfende Schicht.

Daraus folgt die übergeordnete Einsicht, die Rolle des Modells so eng wie möglich zu fassen. Statt ihm die volle Freiheit der Codeerzeugung zu lassen, war die Beschränkung auf die reine Auswahl aus einem geschlossenen Vorrat der Schlüssel zur Beherrschbarkeit. Damit wird das Modell von einem unzuverlässigen Codegenerator zu einem zuverlässigen Interpreten musikalischer Absicht – einer Aufgabe, die seinen Stärken viel besser liegt. Die generative Kraft bleibt erhalten, läuft aber in geordneten Bahnen.

## 5.2 Warum strikte Validierungsschichten überlebenswichtig sind

Direkt damit verbunden ist die Bedeutung einer strikten Validierungsschicht vor dem Compiler bzw. der ausführenden Instanz. Die ist keine Nice-to-have-Vorsichtsmaßnahme, sondern überlebenswichtig. Sie ist die undurchlässige Grenze zwischen der unsicheren Welt der Modellausgaben und der sicheren Welt des deterministischen Codes. Indem jede Ausgabe gegen einen bekannten, geschlossenen Wertebereich geprüft wird – jede ID gegen den Katalog, jeder Zahlenwert gegen seine Grenzen, jeder Effekt-Key gegen die erlaubten Keys –, fange ich Fehler ab, bevor sie überhaupt entstehen. Die durchgängige Regel „im Fehlerfall immer `null`, nie eine unbehandelte Exception“ macht das System robust gegen jede denkbare Fehlausgabe. Genau diese Fail-safe-Architektur ist die Voraussetzung dafür, ein unzuverlässiges LLM überhaupt verantwortbar in eine produktive App zu stecken.

## 5.3 Zukünftige Verbesserungen

Aus den Erkenntnissen und Schwächen ergeben sich konkrete nächste Schritte.

Gegen die **Latenz** würde ich das lokale Modell-Deployment weiter optimieren: kompaktere, quantisierte oder aufgabenspezifisch feinabgestimmte Modelle, die bei geringerem Ressourcenbedarf schneller antworten, ohne viel Interpretationsqualität zu verlieren. Genauso ließen sich häufige Antworten cachen oder die Ausgabe streaming-basiert verarbeiten, um die gefühlte Verzögerung zu drücken.

Bei der **Funktionsvielfalt** wäre ein Ausbau der Transformationsmodi naheliegend: zusätzliche Effekttypen, mehr Emotion Recipes pro Säule oder ein größerer Klangkatalog. Die modulare, registry-basierte Struktur der Transformations- und Sound-Bibliotheken macht solche Erweiterungen leicht, ohne die übrigen Komponenten anzufassen.

Und die musikalische Kohärenz ließe sich durch **feingranulareres Harmonic-Locking** stärken. Statt der heutigen binären Tag-Überschneidung wäre eine gewichtete Bewertung der klanglichen Passung denkbar, dazu eine engere Verzahnung der tonleiter- und sidechain-basierten Operationen mit den KI-Modi, damit harmonische und rhythmische Stimmigkeit über alle Säulen noch zuverlässiger sitzt.

## 5.4 Fazit

SemanticBeats zeigt exemplarisch, wie sich ein LLM als interpretierende Schicht in eine kreative App einbetten lässt, ohne Vorhersagbarkeit und Stabilität des Gesamtsystems zu opfern. Der Weg von der reinen Synthese über die Eingrenzung der Modellrolle bis zum Umgang mit der API-Quota war iterativ, kritisch und an den jeweiligen Erkenntnissen ausgerichtet. In seinem jetzigen Zustand erfüllt das Projekt die Anforderungen aus dem Konzept und steht als funktionsfähige, robuste und sauber dokumentierte Anwendung zum Abschluss bereit.
