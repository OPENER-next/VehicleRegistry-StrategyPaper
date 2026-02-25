# Einleitung

Die Digitalisierung des öffentlichen Personenverkehrs (ÖPV) stellt eine zentrale Voraussetzung für die Mobilitätswende dar. Durch die erweiterte Verfügbarkeit relevanter Daten über Infrastruktur und Fahrzeuge können digitale Dienste wie Fahrgastauskünfte oder betriebliche Planungen signifikant verbessert werden. Vor allem Fahrzeugdaten werden gegenwärtig in der Fahrgastauskunft nur vereinzelt berücksichtigt.

Zur Erreichung einer besseren Verfügbarkeit von Fahrzeugdaten beschreibt dieses Strategiepapier ein Umsetzungs-Konzept für ein deutschlandweites Fahrzeugkataster, das standardisierte Informationen zu ÖPV-Fahrzeugen bereitstellt und in bestehende Dateninfrastrukturen integriert werden kann. Durch den in diesem Zusammenhang verfolgten Open-Source-Ansatz soll nicht nur ein entscheidender Beitrag zur Mobilitätswende, sondern auch zur digitalen Souveränität geleistet werden.

# Ausgangssituation

## Gesetzliche Vorgaben

Gemäß [Personenbeförderungsgesetz (PBefG) § 3a Abs. 1](https://www.gesetze-im-internet.de/pbefg/__3a.html) sind Verkehrsunternehmen dazu verpflichtet statische, dynamische sowie Meta-Daten, die bei der Personenbeförderung im Linien- und Gelegenheitsverkehr entstehen über den Nationalen Zugangspunkt bereitzustellen.
Zu diesen Daten zählen laut PBefG § 3a Abs. 1 Nr. 1 a bzw. Nr. 2 a unter anderem Informationen zur Barrierefreiheit und zum Umweltstandard der eingesetzten Fahrzeuge. Dabei hat laut PBefG die Bereitstellung der genannten Daten in einem maschinenlesbaren Format einmalig bzw. bei Änderung zu erfolgen. Die [VDV-Mitteilung 7038](https://knowhow.vdv.de/documents/7038/) in der Ausgabe 08/2015 nimmt auf das PBefG Bezug und hält fest: "Aus Sicht der Verkehrsunternehmen sollten Aufgabenträger nicht nur ein Kataster über den derzeitigen (barrierefreien) Ausbauzustand der Haltestellen, sondern auch eine Übersicht über die im Einsatz befindlichen Fahrzeuge erstellen."

Auch die [Delegierten Verordnung (EU) 2017/1926](https://eur-lex.europa.eu/legal-content/DE/TXT/?uri=CELEX%3A32017R1926) vom 31. Mai 2017, in der Spezifikationen  für eine grenzüberschreitende Verfügbarkeit von EU-weiten multimodalen Reiseinformationsdiensten festgelegt sind, besagt, dass für Routenberechnungen Informationen von "Fahrzeuge\[n] einschließlich ihrer Zugänglichkeit (z. B. Niederflur, rollstuhlgerecht, kinderwagengerecht) und der Zugänglichkeit von Borddiensten (z. B. Toiletten)" über den Nationalen Zugangspunkt (vgl. Mobilitithek) bereitgestellt werden müssen.

In der Verordnung zum Barrierefreiheitsstärkungsgesetz (BfSGV), welches die [Richtlinie (EU) 2019/882](https://www.gesetze-im-internet.de/bfsg/BJNR297010021.html) umsetzt und am 28. Juni 2025 in Kraft getreten ist, werden in [§ 15](https://www.gesetze-im-internet.de/bfsgv/__15.html) zusätzliche Anforderungen an Personenbeförderungsdienste definiert. Darin heißt es, dass bei Personenbeförderungsdiensten im Luft-, Bus-, Schienen- und Schiffsverkehr (ausgenommen Stadt-, Vorort- sowie Regionalverkehrsdienste) die Bereitstellung von Informationen über die Barrierefreiheit der Verkehrsmittel gewährleistet sein muss.

## Bestehende Datenbanken

Gegenwärtig existiert bereits eine Vielzahl an zentralisierten Fahrzeug-Datenbanken für den öffentlichen Verkehr. So haben alle europäischen Staaten ein nationales Fahrzeugeinstellungsregister (National Vehicle Register (NVR)) für Eisenbahnfahrzeuge eingeführt. Für die Bundesrepublik Deutschland wird dieses vom Eisenbahnbundesamt verwaltet. Im NVR sind technische sowie organisatorische Daten aller Fahrzeuge, die eine Inbetriebnahmegenehmigung benötigen, registriert. Das bedeutet, das (neue bzw. umgerüstete) Fahrzeug darf erst verwendet werden, wenn es im NVR registriert bzw. aktiviert worden ist. Halter sind dabei verpflichtet Änderungen bzgl. registrierter Eisenbahnfahrzeugen direkt elektronisch zu melden, z.B. aufgrund von Umbauten oder Stilllegungen.

Auf europäischer Ebene gibt es zudem das European Centralized Virtual Vehicle Register (ECVVR). Dieses ermöglicht Berechtigten (z.B. Halter, Eigentümer, Infrastrukturbetreiber, Instandhaltern (ECM)) die registrierten Daten ihrer eigenen Bestandsfahrzeuge einzusehen. Bei den Daten handelt es sich um Informationen zu Eigentümer, Halter, ECM und Fahrzeugnummer sowie den dazugehörigen Status. So können bspw. Eisenbahnverkehrsunternehmen anhand einer Fahrzeugnummer überprüfen, ob die eingetragenen Daten korrekt sind, wer der ECM ist, ob das betroffene Fahrzeug über eine gültige Genehmigung verfügt oder bei Bedarf die Kontaktdaten des Fahrzeughalters ermitteln.

Dabei ist anzumerken, dass zukünftig die bestehende Struktur aus nationalen Fahrzeugeinstellungsregister (NVR) und (virtuellem) europäischen Fahrzeugregister (ECVVR) in das seit 2021 bestehende europäische Fahrzeugeinstellungsregister (European Vehicle Register (EVR)) überführt wird.

Eine weitere Datenbank auf europäischer Ebene ist das Europäische Register genehmigter Fahrzeugtypen (European Register of Authorised Types of Vehicles (ERATV)). Diese wird von der Europäischen Eisenbahnagentur (European Union Agency for Railways (ERA)) verwaltet und enthält öffentlich zugängliche Informationen zur Interoperabilität des Eisenbahnsystems in der Europäischen Union. Zu diesen Informationen gehören neben dem Fahrzeugtyp zahlreiche technische Aspekte, wie Spurweite, Stromsystem, Bremsausrüstung und Angaben zum Verwendungsgebiet oder der (Nicht-)Konformität mit rechtlichen Vorgaben und Regelwerken (z.B. TSI).

Wie aufgezeigt, umfassen die bereits existierenden zentralen Fahrzeug-Datenbanken für den öffentlichen Verkehr nur Eisenbahnfahrzeuge. Außerdem enthalten sie keine oder nur sehr wenige fahrgastrelevante Informationen, die zudem teilweise zugangsbeschränkt sind. Das bedeutet, dass zwar die gesetzlichen Vorgaben bestehen, es aber derzeit in Deutschland keine zentrale Datenbank für alle öffentlichen Verkehrsmittelarten gibt, die (barrierefreiheitsrelevante) Informationen wie Ausstattungsmerkmale, Zugänglichkeiten oder Kapazitäten erfasst. Diese Informationen sind meist nur dem jeweiligen Verkehrsunternehmen bzw. -verbund in internen Datenbanken vorbehalten und häufig nicht interoperabel.

# Ziele

Das Ziel der Umsetzung eines deutschlandweiten Katasters für ÖPV-Fahrzeuge ist nicht nur die allgemeine Verfügbarkeit standardisierter Daten der im ÖPV eingesetzten Fahrzeuge, sondern auch die Ermöglichung neuer Anwendungsfälle und die Verbesserung bestehender Prozesse.

Der primäre Anwendungsfall für das geplante Fahrzeugkataster ist die Verbesserung der Fahrgastauskunft. Allein durch die Berücksichtigung rudimentärer Ausstattungsmerkmale von Fahrzeugen erhalten Reisende eine verbesserte Auskunft barrierefreier Reiseketten. Reisende können dadurch direkte erkennen, ob das Fahrzeug für die geplante Route ihren Bedürfnissen entspricht, wodurch sich ein konkreter Mehrwert für die Fahrgäste ergibt.

Werden im Fahrzeugkataster die Dimensionen der Fahrzeuge und die Positionen der Türen erfasst, ermöglicht das unter Voraussetzung eines klar definierten Haltepunktes (vgl. VDV-Schrift 432) die Navigation von Reisenden bis zur Fahrzeugtür. Vor allem an Bahnhöfen bzw. bei Zügen kann dies abhängig vom Routing-Profil (Rollstuhl, Fahrrad etc.) oder der Sitzplatzreservierung die Zeit des Zustiegs verkürzen.

Ein weiterer Anwendungsfall der durch zusätzliche Fahrzeugdaten verbessert wird, ist die Sitzplatzbuchung bzw. -auswahl selbst. Werden Fahrzeugausstattungen (z.B. Sitze, Toilette, Treppen, Fahrradstellplätze) detailliert in einem Grundriss erfasst, können Fahrgäste differenzierter Sitzplätze auswählen oder buchen, die ihren Bedürfnissen entsprechen, z.B. am Fenster in Fahrtrichtung in der Nähe einer Toilette.

Auch kann das Fahrzeugkataster im Sinne des [PBefG § 3b Abs. 1 Nr. 2 und Nr. 5](https://www.gesetze-im-internet.de/pbefg/__3b.html) die Durchführung von Verkehrsuntersuchungen und Maßnahmen im Bereich des Klimaschutzes und der Fortentwicklung der Barrierefreiheit erleichtern und als weitere Datengrundlage zur Beurteilung von Struktur und Entwicklung des Personennahverkehrs gemäß [Verkehrsstatistikgesetz § 1 Nr. 7](https://www.gesetze-im-internet.de/verkstatg/__1.html) dienen. Das Fahrzeugkataster ermöglicht also eine verkehrsverbundübergreifende und unabhängige Datenanalysen (z.B. ökonomischer oder ökologischer Art), um u.a. mögliche Engpässe in der Fahrgastbeförderung zu finden oder den ökologische Fußabdruck des ÖPV zu ermitteln.
# Anforderungen

Eine wesentliche Anforderung an das Fahrzeugkataster ergibt sich aus der Notwendigkeit sämtliche im öffentlichen Personenverkehr eingesetzten Verkehrsmittel abbilden zu können, dazu zählen Straßen‑ und Schienenfahrzeuge sowie Schiffe im Fährbetrieb. Ein weitere wichtige Anforderung ergibt sich aus der Festlegung der mindestens zu erfassenden Daten. Gesetzlich ist dies festgelegt im PBefG § 3a Abs. 1 Nr. 1 a bzw. Nr. 2 a. Demnach sind "Daten zum Umweltstandard und der Barrierefreiheit der \[im ÖPV] eingesetzten Fahrzeuge" zu erfassen. Präzisiert wird die Anforderung hinsichtlich Barrierefreiheit durch das Handbuch "Barrierefreie Reiseketten in der Fahrgastinformation" des DELFI e.V.

Ein weitere wichtige Anforderung aus technischer Sicht ist die Kompatibilität mit bestehenden Datenintegrations- und Auskunftssystemen. Das bedeutet, damit das zu entwickelnde deutschlandweite Fahrzeugkataster als zentrale Datenbank fungieren kann, muss es über standardisierte Schnittstellen zum Beispiel mit den Systemen der Mentz GmbH, IVU AG und HaCon GmbH kommunizieren können. Die Anforderung wird konkretisiert durch die Mobilitätsdatenverordnung (MDV) § 3 Abs. 1. Demnach müssen Daten bzgl. Umweltstandard und Barrierefreiheit im ÖPV eingesetzter Fahrzeuge (siehe PBefG § 3a Abs. 1) im NeTEx-Format gemäß EU-Profil/VDV-462 (XML) bereitgestellt werden. In MDV § 4 wird zudem nochmals explizit festgelegt, dass bei dem Aufbau von Diensten und Systemen sicherzustellen ist, dass die Interoperabilität gewährleistet ist. Zur Gewährleistung der Zukunftssicherheit, auch hinsichtlich Echtzeit-Daten, sollte das Kataster neben einer NeTEx-Schnittstelle außerdem über eine Schnittstelle gemäß VDV-Schrift 435 verfügen. Nachdem die notwendigen Topic-Strukturen definiert wurden, fungiert das Fahrzeugkataster als Broker und ermöglicht über diese Schnittstelle den Zugriff auf einzelne Daten durch ein Subscribe-Publish-Verfahren.

Darüber hinaus sollte das Fahrzeugkataster als Open-Source-Projekt umgesetzt werden. Durch die Offenlegung des Quellcodes wird einerseits Transparenz geschaffen und andererseits ist die Entwicklung nicht an einzelne Firmen oder Aufgabenträger gebunden. Das bedeutet, die Weiterentwicklung ist unabhängig. Jeder kann Funktionen implementieren bzw. Fehler melden und beheben. Durch die Option sogenannte Forks zu bilden, ermöglicht dieser Ansatz unter anderem die Wiederverwendung der Software in anderen (europäischen) Ländern mit eigenen Anpassungen bzw. Erweiterungen, die direkt zurückfließen können. So wird der allgemeine Entwicklungsaufwand reduziert. Dieser Ansatz wird hinsichtlich Fahrzeugkataster ebenfalls vom norwegischen Verkehrsunternehmen ENTUR AS verfolgt. Durch eine Kooperation könnten die angesprochenen Synergie-Effekte genutzt werden.

Zudem sollte das Fahrzeugkataster über ein Nutzer- bzw. Zugriffsrechte-Management verfügen. Dadurch soll ermöglicht werden, dass bestimmte Nutzer(-gruppen) z.B. nur bestimmte Daten einsehen bzw. bearbeiten können. Außerdem ermöglicht dies nutzerspezifische API-Schlüssel zum Datenzugriff abseits der Web-Oberfläche. In diesem Zusammenhang sollte ein regelmäßig aktualisierter vollständiger Datenbankauszug zur Verfügung gestellt, der ohne Anmeldung abrufbar ist. Dieser kann dann z.B. zu Testzwecken oder zur effizienteren Abfrage und Verarbeitung von Daten verwenden werden. Darüber hinaus ist die Gewährleistung datenschutzrechtlicher Vorgaben gemäß DSGVO als selbstverständlich zu verstehen.

Ein weitere Anforderung ist, dass das Fahrzeugkataster so ausgelegt ist bzw. innerhalb einer solchen Infrastruktur betrieben wird, dass eine hohe Verfügbarkeit (min. 95%) gewährleistet ist; auch im Sinne einer zukünftigen Echtzeitfähigkeit und dass regelmäßige Backups der Datenbank stattfinden.

Zusätzlich sollte das Fahrzeugkataster eine integrierte und differenzbasierte Versionierung der Datenbank-Einträge bereitstellen. In diesem Zusammenhang sollten im Fahrzeugkataster auch Metadaten hinterlegt werden, die unter anderem die Datenprovenienz und Daten zur Erstellung und letzten Änderung beinhalten.

Außerdem ist es erforderlich, dass das dem Fahrzeugkataster zugrundeliegende Datenschema leicht anzupassen ist, um zukünftige Aktualisierungen von NeTEx einfach integrieren zu können. Eine Generierung des Datenbankschemas basierend auf dem NeTEx-Schema ist wünschenswert.  Diesbezüglich wird empfohlen, eine dokumentenorientierte Datenbank zu verwenden, da jedes Fahrzeug für sich betrachtet werden kann und es nicht in Relation zu anderen Fahrzeugen steht. Auch existieren keine übergeordneten Anfragen, bei denen die Daten mehrerer Fahrzeuge verknüpft werden müssten. Eine dokumentenorientierte Datenbank vereinfacht die Abbildung von NeTEx-Daten und ermöglicht einfache Änderungen des Datenschemas in der Zukunft.

Des Weiteren ist eine Anforderung, dass der Aufwand der Datenerfassung und -pflege für Verkehrsunternehmen und -verbünde so gering wie möglich gehalten wird. Erreicht werden soll dies unter anderem durch eine zentrale Datenerfassung und -haltung. Das bedeutet, jeder Nutzer erfasst und pflegt Daten über dasselbe Front-End bzw. Web-Interface und alle Daten werden über die gleiche Schnittstelle verteilt. Durch diesen Ansatz können dieselben Fahrzeugmodelle über verschiedene Verkehrsunternehmen hinweg wiederverwendet werden, wodurch nicht nur Redundanz vermieden, sondern auch die Konsistenz der Daten sichergestellt wird.

In **Tabelle 1** sind die Anforderungen nochmals zusammengefasst dargestellt.

**Tabelle 1:** Anforderungen

| Anforderung                            | Wert                                            |
| -------------------------------------- | ----------------------------------------------- |
| **Quantitativ**                        |                                                 |
| Erfassbare Fahrzeugarten               | Straßen-, Schienen- und Wasserfahrzeuge des ÖPV |
| Mindestens zu erfassende Attribute     | Siehe DELFI-Handbuch                            |
| Schnittstellen für Datenausgabe        | NeTEx / VDV-435                                 |
| Verfügbarkeit des Quellcodes           | Open-Source-Lizenz                              |
| Garantierte Verfügbarkeit              | >95%                                            |
| **Qualitativ**                         |                                                 |
| Quelloffen                             |                                                 |
| Geringer Erfassungs- und Pflegeaufwand |                                                 |
| Versionierung                          |                                                 |
| Anpassbarkeit des Datenschemas         |                                                 |
| Dokumentenorientierte Datenbank        |                                                 |
| Nutzer- bzw. Zugriffsrechte-Management |                                                 |
| Offener API-Endpunkt                   |                                                 |
| Datenschutzgewährleistung              |                                                 |
| Backup-Strategien                      |                                                 |
# Technische Beschreibung

## Fahrzeugdaten

Bei der Entscheidung, welche Fahrzeugdaten im Kataster abgebildet werden können sollen, gibt es drei verschiedene Optionen.

Die erste ist die Erfassung individueller Fahrzeuge. Dies ermöglicht eine präzise Abbildung der Fahrzeugflotte mit den jeweils fahrzeugspezifischen Attributen wie Baujahr, Sonderausstattungen, Nachrüstungen. In der späteren Verknüpfung mit den Fahrplandaten und der Ableitung der Routing-Attribute bringt dieser Ansatz den größten Mehrwert, vor allem wenn sich Fahrzeuge einer Modellreihe in der Ausstattung unterscheiden. Der gravierendste Nachteil dieser Art der Fahrzeugabbildung im Kataster ist der ressourcenintensive Aufwand für die Verkehrsunternehmen, da jedes Fahrzeug einzeln erfasst und gepflegt werden muss. Besonders bei großen Flotten kommt dies zum Tragen. Auch ließe sich bei der exakten Erfassung einzelner Fahrzeuge und der Referenzierung im Sollfahrplan, die Umlaufplanung ableiten, was als Geschäftsgeheimnis gilt. Dadurch ist mitunter die Motivation nicht gegeben, die Daten zu erfassen und aktuell zu halten, z.B. wenn Umrüstungen stattgefunden haben. Auf der anderen Seite würde dieser Ansatz jedoch den größten Mehrwert für Fahrgäste darstellen. Da die im Kataster hinterlegten Fahrzeuge exakt ihrem realen Pendant entsprechen (können), ist der Informationsgehalt für die Fahrgastinformation am größten.

Die zweite Möglichkeit wäre Fahrzeugmodelle bzw. -baureihen zu erfassen. Zum einen kann dadurch weiterhin ein hoher Informationsgehalt erreicht werden, da Fahrzeuge eines Modells grundlegend homogen, d.h. sehr ähnlich wenn nicht sogar identisch, sind. Zum anderen reduziert es den Erfassungsaufwand, da mit der Erhebung eines Fahrzeugmodells viele Fahrzeuge auf einmal abgebildet werden können. Ein Problem kommt allerdings dann zum Tragen, wenn einzelne Fahrzeuge modellunabhängige Sonderausstattungen oder Nachrüstungen haben. Diese Informationen würden in den Daten nicht repräsentiert werden können, da sie fahrzeugspezifisch und nicht fahrzeugmodellspezifisch sind. Eine Lösung zur Abbildung von Nachrüstungen bzw. Sonderausstattungen wäre, ein neues Fahrzeugmodell mit den entsprechenden Änderungen zu erstellen.

Die dritte Möglichkeit wäre eine weitere Abstraktion und würde bedeuten nur Fahrzeugtypen im Kataster zu speichern. Fahrzeuge könnten nach verschiedenen Kriterien, wie Kapazität, in Typen kategorisiert werden. Dies birgt einen wesentlich geringeren Erfassungs- und Pflegeaufwand, da ein Datensatz mehrere Fahrzeuge bzw. Fahrzeugmodelle abdecken würde. Der Nachteil dieses Ansatzes ist die Unschärfe und die Abgrenzung, das heißt, wann wird ein bestimmtes Fahrzeug diesem oder jenem Typ zugewiesen.

Aus der Gegenüberstellung der Optionen ergibt sich, dass keine individuellen Fahrzeuge im Kataster vorgehalten werden sollten, sondern als Kompromiss nur verschiedene Fahrzeugmodelle bzw. -baureihen.

## Meta-Verkehrsmittel

Im Fahrzeugkataster wird jedem Eintrag automatisch ein Meta‑Verkehrsmittel zugewiesen. Die zuordenbaren Meta-Verkehrsmittel basieren dabei auf einer von der rms GmbH erarbeiteten Klassifizierung von Fahrzeugen entsprechend ihres Typs und ihrer Kapazität.

Durch diese standardisierte Zuordnung erhalten Verkehrsunternehmen und -verbünde eine einheitliche Terminologie, sodass unterschiedliche Bezeichnungen für dasselbe Fahrzeug vermieden werden. Dies erleichtert die Kommunikation und verbessert die Interoperabilität.

Bei jeder Änderung eines Eintrags im Fahrzeugkataster wird überprüft, ob das zuvor zugeordnete Meta-Verkehrsmittel noch zutrifft und gegebenenfalls automatisch ein neues zugewiesen. Die zugeordneten Meta-Verkehrsmittel können über die API (VDV-435, NeTEx etc.) des Fahrzeugkatasters ebenso wie alle anderen Fahrzeug-Eigenschaften abgerufen und so in bestehende (Planungs-)Systeme übernommen werden.

## Datenmodell

Basierend auf den gesetzlichen Vorgaben und den dargelegten Anforderungen wird vorgeschlagen, dass das Datenmodell eines zukünftigen Fahrzeugkatasters auf NeTEx basiert. Das Datenmodell umfasst dabei Entitäten für Fahrzeugmodelle (`VehicleModel`), Fahrzeugeigenschaften (`VehicleType`), Ausstattungsmerkmale (`Equipment`) und Grundrisse (`DeckPlan`).

Das Kernelement `VehicleModel` bildet ein konkretes Fahrzeugmodell ab, dabei enthält es vorrangig kennzeichnende Daten wie ID oder den Namen des Fahrzeugmodells. Zusätzlich verweist es auf ein `EquipmentProfile` und `VehicleType` (siehe **Abbildung 1**).

Das `EquipmentProfile` enthält alle im Fahrzeugmodell vorhandenen Ausstattungen (`Equipment`), sowie deren jeweilige Anzahl. Mittels `Equipment` kann die Beschaffenheit von Ausstattungen wie Rampen, Türen, Toiletten oder Sitzplätzen detailliert beschrieben werden.

Fahrzeugeigenschaften wie Größe, Kapazität oder Antriebsart werden mittels `VehicleType` beschrieben. Zusätzlich erlaubt es den Verweis auf ein `DeckPlan` Element, welches eine detaillierte Beschreibung des Fahrzeuginnenraums ermöglicht.

Die Modellierung mittels `DeckPlan` umfasst Etagen, Räume, Türen, Fenster, Sitzplätze, Gepäckablagen, Stellflächen sowie Pfade. Die Modellierung der DELFI-Attribute ist mit und ohne `DeckPlan` möglich, wobei die genaue Verortung mittels `DeckPlan` weitere Anwendungsfälle ermöglicht und daher zu bevorzugen ist. Die detaillierte Dokumentation des Datenformats ist online unter https://opener-next.github.io/VehicleRegistry-DataStructure/ verfügbar, einschließlich zweier [Referenzmodelle für die Abbildung der DELFI-Attribute](https://github.com/OPENER-next/VehicleRegistry-DataStructure/tree/main/examples).

```mermaid
graph TD;
    VehicleModel-->VehicleType;
    VehicleModel-->VehicleEquipmentProfile;
    VehicleType-->DeckPlan;
    VehicleEquipmentProfile-->Equipment;
```
**Abbildung 1**: Datenmodell

## Systemarchitektur

Nicht zuletzt auf Grund einer einfacheren Anpassbarkeit bzw. Wartbarkeit wird empfohlen, dass die Systemarchitektur eines zukünftigen Fahrzeugkatasters sich aus drei Hauptkomponenten zusammensetzt: *Core*, *Module* und *Benutzeroberflächen*.

Der *Core* besteht dabei aus einer Datenbank, die alle relevanten Daten wie Fahrzeug- und Nutzerdaten enthält, sowie einer Base-API zum Lesen und Schreiben der Datenbank-Einträge. Die Base-API stellt typische Grundfunktionen wie das Erstellen, Lesen, Aktualisieren und Löschen (CRUD) der Datenbankeinträge bereit. Die API-Definition und -Implementierung sollte mittels GraphQL erfolgen, welches verschiedene Vorteile bietet. Ein Vorteil ist die typisierte Definition eines API-Schemas. Dadurch können automatisch "bindings" für die jeweilige Programmiersprache erzeugt werden, was Fehlerquellen reduziert und die Entwicklung beschleunigt. Weitere Vorteile sind, dass "Over-fetching" (es werden unnötig viele Daten zurückgegeben) und "Under-fetching" (es werden zu wenige Daten zurückgegeben, wodurch weitere Abfragen nötig sind) reduziert werden, indem in der Abfrage exakt definiert wird, welche Daten benötigt werden, und verschiedene Abfragen kombiniert werden können. Da die Base-API das Fundament bildet, sollten für alle Endpunkte entsprechende Unit-Tests erstellt werden, um die korrekte Funktionalität sicherzustellen.

*Module* bilden den zweiten Baustein der Architektur. Vereinfacht gesagt, stellen sie weitere Funktionalitäten bereit, die auf der Base-API aufbauen und bei Bedarf integriert werden können. Sie sind rein serverseitig und dienen beispielsweise zur Entwicklung weiterer Schnittstellen oder zur Ausführung wiederkehrender Aufgaben. Als Module sollte neben der NeTEx- z.B. auch eine VDV-435-Schnittstelle angedacht werden sowie ein regulärer NeTEx-Datenbankabzug. Die NeTEx-API ermöglicht das Exportieren (unter Angabe der ID) oder Importieren eines konkreten Fahrzeugmodells im NeTEx-Format. Es handelt sich dabei immer um den kompletten Datensatz eines Fahrzeugmodells. Im Gegensatz dazu ermöglicht die VDV-435-Schnittstelle die Abfrage einzelner Werte oder Eigenschaften. Dies ist sparsamer und z.B. für die Auswertung von Echtzeitdaten relevant.

Die *Benutzeroberfläche* des Katasters sollte als Weboberfläche umgesetzt werden, die die Base-API für alle grundlegenden Funktionen verwendet. Zusätzlich sollte ein `DeckPlan`-Modul umgesetzt werden. Dieses sollte aus einem Editor zur Erstellung bzw. Bearbeitung von `DeckPlan` bestehen und einem Renderer, der es auch unabhängig vom Kataster ermöglicht, visuelle Darstellungen basierend auf `DeckPlan` zu erzeugen. Das Modul sollte schließlich nahtlos in das Kataster integriert werden. Zusätzlich können Software‑ und Systemanbieter, die Fahrplan‑ oder Flottenmanagement‑Lösungen bereitstellen, eigene Erfassungs‑Tools entwickeln und diese an die Base-API oder NeTEx-API anbinden, so dass diese direkt in betriebliche Prozesse integriert werden können.

## Funktionsweise

### Datenerfassung und -pflege

Die Erfassung von Daten im Fahrzeugkataster geschieht über das webbasierte Front-End des Fahrzeugkatasters. Hier können die Daten entweder manuell eingeben oder importiert werden, wobei die Datenfelder automatisch ausgefüllt werden. Beim Anlegen eines neuen Eintrags besteht zudem die Möglichkeit entweder einen existierenden Eintrag zu duplizieren, wobei es keine Abhängigkeiten zum Ursprungs-Element gibt, oder einen komplett neuen Eintrag anzulegen.

Der Name eines neu angelegten Eintrags im Fahrzeugkataster wird bei **Straßenfahrzeugen** unter anderem aus der Angabe der **Herstellerschlüsselnnummer (HSN)** und der **Typenschlüsselnummer (TSN)** generiert, die im jeweiligen Fahrzeugschein zu finden sind. Bei **Schienenfahrzeugen** wird **Hersteller** und **Typ** angegeben, wie sie auch im **ERATV** hinterlegt sind. 

Wird ein neues Fahrzeug im Kataster angelegt, erhält der Datensatz eine Versionsnummer und zunächst den Status "Entwurf". Solange ein Eintrag diesen Status besitzt, ist er nicht referenzierbar. Sind bei der Erfassung alle automatischen Überprüfungen der Plausibilität erfolgreich, kann der Status auf "Veröffentlicht" geändert werden.

Bei der erstmaligen Veröffentlichung wird vom Fahrzeugkataster automatisch eine ID generiert. Änderungen an bereits bestehenden Einträgen führen zu einer neuen Version, die ebenfalls zunächst den Status "Entwurf" hat. Erst nach erneuter Veröffentlichung kann die aktualisierte Version referenziert werden. Einmal veröffentliche Versionen können nicht wieder den Status "Entwurf" herhalten.

Darüber hinaus können Verkehrsunternehmen nicht selbst erstellte Fahrzeugmodelle im web-basierten Front-End des Fahrzeugkatasters abonnieren. Alle abonnierten und selbst erstellten Fahrzeugmodelle werden in einer Übersicht dargestellt, sodass Verkehrsunternehmen einen Überblick darüber haben, auf welche Fahrzeugmodelle verwiesen wird, wenn Echtzeit-Informationen über ihre Fahrzeuge im Rahmen der Fahrgastinformation abgerufen werden. Für abonnierte Fahrzeugmodelle, werden sie automatisch informiert, sobald diese angepasst wurden und es eine neue Version gibt. Sie können dann entscheiden, ob sie in Zukunft die neue Version referenzieren, d.h. die im IBIS bzw. ITCS hinterlegte Versionsnummer entsprechend anpassen, oder bei der bisherigen Version bleiben wollen. Dieser Ansatz könnte auch erweitert werden, sodass ein Fahrzeugmodell automatisch abonniert wird, sobald dessen im IBIS eines Fahrzeugs hinterlegte ID durch die Fahrgastinformation abgefragt wird.

### Fahrzeugmodell-ID-Generierung

Die eindeutige Identifikation jedes Fahrzeugmodells ist ein zentraler Bestandteil des Fahrzeugkatasters. Die dafür notwendige ID kombiniert eine fortlaufende, systemweit eindeutige Nummer mit einer Prüfziffer, die die Erkennung von Eingabefehlern ermöglicht (vgl. International Bank Account Number (IBAN)).

Die Generierung und Vergabe der Fahrzeugmodell-IDs erfolgt automatisch und ausschließlich innerhalb des Fahrzeugkatasters. Manuelle Zuweisungen sind nicht möglich, um Konsistenz und Kollisionsfreiheit zu gewährleisten. Als Basis dient eine fortlaufende 64-Bit-Nummer, die eine hinreichend große Menge an möglichen IDs für alle gegenwärtigen und zukünftigen Fahrzeuge im ÖPV sicherstellt. 

Zur externen Repräsentation wird die Fahrzeugmodell-ID gemäß RFC 4648 § 6 in einem Base32-kodierten String ausgegeben. Zeichen mit hohem Verwechslungsrisiko wie "O" und "0" werden in der Codierung explizit ausgeschlossen, um die Lesbarkeit zu erhöhen und Fehlerquellen zu minimieren.

Für die Base32-kodierte Fahrzeugmodell-ID wird zusätzlich eine Prüfsumme berechnet und angehängt. Diese Prüfsumme wird jedoch nicht in der Datenbank gespeichert, sondern ausschließlich im Rahmen der Kommunikation genutzt, um Tipp- oder Übertragungsfehler zuverlässig zu erkennen. Da auf Trennzeichen zwischen ID und Prüfsumme verzichtet werden soll, muss der Algorithmus zur Berechnung der Prüfsumme eine fixe Zeichenlänge ausgeben, wie z.B. ISO/IEC 7064 MOD 97-10.

Um zu vermeiden, dass böswillig automatisiert eine Vielzahl an Fahrzeugmodell-IDs generiert werden, sollte die Generierung nur Nutzern mit den Rollen "Verkehrsunternehmen", "Verkehrsverbund" und "Administrator" erlaubt sein (siehe [Nutzer-Management](#nutzer-management)). Außerdem sollte ein Mechanismus implementiert werden, der pro API‑Schlüssel bzw. Nutzer eine zuvor definierte maximale Anzahl an Anfragen pro Minute zulässt.

Neben der beschriebenen Fahrzeugmodell-ID, die durch das Fahrzeugkataster vergeben wird, können weitere Referenz-IDs aus bestehenden Registern oder Systemen im Kataster hinterlegt werden. Dies betrifft insbesondere Fahrzeug- und Baureihenbezeichnungen, die im Nationalen Fahrzeugregister (NVR) der Eisenbahn-Bundesamt (EBA) geführt werden. Durch diese Verknüpfung wird beispielsweise der Abgleich von Wagenreihungen bei Zügen ermöglicht, wodurch eine konsistente und interoperable Nutzung der Daten sichergestellt wird.

### Qualitätssicherung

Eine zentrale Funktion zur Qualitätssicherung im Fahrzeugkataster ist die Erstellung einer **vollständigen Versionshistorie (Audit Trail)** für jeden Eintrag im Kataster. Diese dokumentiert Änderungen, Autoren und dazugehörige Zeitstempel. Mit jeder veröffentlichten Änderung erhält der Eintrag auch eine neue Version.

Zur Gewährleistung der Datenqualität werden darüber hinaus direkt bei der Dateneingabe durch **Similarity Matching** die HSN und TSN neuer Einträge mit denen vorhandener abgeglichen, um einerseits Redundanzen zu vermeiden und andererseits eine passende Ausgangsbasis für den eigenen Eintrag zu finden. Darüber hinaus gibt es **Plausibilitätsprüfungen**, um z.B. auf unlogisch hohe oder niedrige Werte hinzuweisen. Auch **Pflichtfelder** sind Teil der Datenerfassung, um pro Fahrzeug ein Mindestmaß an Informationen zu erhalten. Erst nach erfolgter **Validierung der Plausibilität**, gibt es die Möglichkeit, den Status des Eintrags auf "Veröffentlicht" zu stellen. 

Ein weiterer Mechanismus zur Qualitätssicherung ist die Möglichkeit **Fehlermeldungen** abzugeben. Das bedeutet, dass Nutzer fehlerhafte Daten markieren können. Die markierten Fehler werden dem als Datenurheber verantwortlichen Verkehrsunternehmen und dem übergeordnet verantwortlichen Verkehrsverbund gemeldet und in aufbereiteter Form präsentiert. Eine integrierte Lösung ähnlich zum [ZHV-Issue-Tracker](https://github.com/mfdz/zhv-issues/issues) ist für die Umsetzung denkbar.

# Umsetzungsplan

Die notwendigen Schritte von der ersten Spezifikation bis hin zur Aufnahme des Wirkbetriebs des Fahrzeugkatasters sind nachfolgend beschrieben. Die Schritte sind dabei in mehrere Projektphasen gegliedert, welche zur Zeitersparnis teilweise parallel ablaufen und zum Ende wieder zusammengeführt werden können.

**P1: Fahrzeugkataster**
1. Definition der Anforderungen an das Fahrzeugkataster und seiner Schnittstellen
**M1**: Pflichtenheft erstellt (ab hier parallel zu **P2**)
2. Ausschreibung und Vergabe der Entwicklung eines Fahrzeugkatasters
3. Entwicklung des Fahrzeugkatasters 
    - Spezifizierung auf Basis des Pflichtenhefts
    - Realisierung des Back-Ends des Fahrzeugkatasters
        - Datenbank-Strukturen
        - Nutzer-Management
        - Algorithmus zur Generierung der Fahrzeugmodell-ID
        - Versionierung und Metadaten-Generierung
        - Unit-Tests der Base-API
    - Realisierung des Front-Ends des Fahrzeugkatasters
        - Web-basierte Benutzeroberfläche
    - Realisierung der Schnittstellen des Fahrzeugkatasters
        - Base-API
        - NeTEx-API
        - VDV-435-API
4. Interner Test mit Beispieldaten
**M2**: Funktionsfähige Test-Instanz
5. Dokumentation der Funktionen
6. Offene Bereitstellung des Quellcodes

**P2: Externe Systeme**
1. Anpassungen bestehender Fahrplan-, Datenintegrations- und Auskunftssysteme durch die jeweiligen Systemhäuser
    - Realisierung von Schnittstellen zur Kommunikation mit dem Fahrzeugkataster
    - Implementierung neuer Funktionen
    - Anpassung der Nutzeroberfläche
2. Interner Test mit Beispieldaten
**M3**: Mit dem Fahrzeugkataster interoperable Systeme

**P3: Zusammenführung** (nach **M2** und **M3**)
1. Integration der Teilsysteme
2. Interner Test der gesamten Datenkette mit Beispieldaten
    - Test des Datenflusses von Fahrplansoftware bis Auskunft
    - Test der Backup- und Recovery-Strategien
    - Test der Skalierbarkeit
    - Performance-Optimierung
**M4**: Getestete und optimierte Einzel-Komponenten

**P4: Praxiseinführung** (parallel zu **P3**)
1. Ausschreibung und Vergabe des Betriebs des Fahrzeugkatasters
2. Beschaffung und Installation der notwendigen Hardware (nach **M4**)
3. Rollout für zukünftigen Produktivbetrieb
4. Testbetrieb mit einzelnem Verkehrsunternehmen /-verbund
5. Pilotbetrieb mit echten Daten (von mehreren Verbünden)
6. Aufnahme des Wirkbetriebes
**M5**: Fahrzeugkataster im Praxisbetrieb

**P5: Governance** (übergreifend)
 1. Initiierung der Erhebung von Fahrzeugdaten
 2. Bereitstellung von Erfassungsrichtlinien und -hilfsmitteln
 3. Verfassen bzw. Erweitern von Richtlinien (z.B. VDV-Schriften) zur Data Governance

# Data Governance

Die Einführung und der langfristige Betrieb eines deutschlandweiten Fahrzeugkatasters für den öffentlichen Personenverkehr setzen, angesichts der stark fragmentierten ÖPV‑Landschaft, eine klare Koordination zahlreicher Akteure voraus. Deshalb müssen Zuständigkeiten und notwendige Prozesse eindeutig definiert und verbindlich verankert werden.

## Akteure und ihre Aufgaben

Die Hauptverantwortung für die **Erfassung und Pflege** der Daten im Fahrzeugkataster liegt bei den **Verkehrsunternehmen**, da sie über sämtliche relevanten Informationen (wie Baujahr, Barrierefreiheitsmerkmale oder Antriebsart) zu ihrer Fahrzeugflotte verfügen und zumindest einen Teil davon bereits digital vorliegen haben. Dieser Sachverhalt könnte zukünftig rechtssicher in Verkehrsverträgen festgehalten werden. Darüber hinaus sind die Verkehrsunternehmen für die **Eintragung der Meta-Verkehrsmittel in die Sollfahrpläne** und die **Verknüpfung zwischen IBIS bzw. ITCS und Fahrzeugmodell-ID aus Kataster** verantwortlich.

Langfristig sollte erreicht werden, dass **Fahrzeughersteller** bei der **Erfassung** unterstützend mitwirken. Zum Beispiel indem sie im Rahmen der Neuanschaffung von Fahrzeugen vertraglich dazu verpflichtet werden, die Daten in einem entsprechenden digitalen Austauschformat bereitzustellen bzw. direkt ins Fahrzeugkataster einzupflegen.

Die **Verkehrsverbünde** sind für die **Integration der mit Fahrzeuginformationen angereicherten Sollfahrpläne** verantwortlich. Durch die möglichst frühe Integration in der Datenverarbeitungskette wird die Häufigkeit der Anfragen an das Fahrzeugkataster gleichmäßiger über mehrere Verkehrsverbünde und längere Zeiträume verteilt. Dies reduziert Spitzenlasten, minimiert Antwortzeiten und erhöht die Verfügbarkeit des Fahrzeugkatasters.

 Zugleich sind die **Verkehrsverbünde** für die **Qualitätssicherung** zuständig, d.h. sie kontrollieren die Vollständigkeit und Plausibilität (z.B. fehlende Attribute oder falsche Referenzierungen) der erhaltenen Daten und beheben eventuelle Fehler zeitnah, bevor sie in nachgelagerten Prozessen (z.B. Aufbereitung für Fahrgastinformation) weiterverarbeitet werden. In diesem Zuge sorgen sie auch für die Einhaltung der gesetzlichen Vorgaben. Die angereicherten und validierten Datensätze übermitteln sie nachfolgend an die jeweiligen Landesdatenpools.

Die **Systemhäuser und IT-Dienstleister** (dazu zählen IVU, Mentz, HaCon etc.) sind verantwortlich für die **Erweiterung ihrer Integrations- und Auskunftssysteme** sowie deren Anbindung an das Fahrzeugkataster. Dadurch werden die Datenintegrationssysteme in die Lage versetzt, die Fahrzeugausstattung bei der Festlegung der Routen-Attribute zu berücksichtigen, während die Auskunftssysteme diese Informationen in der Reiseauskunft den Fahrgästen aufbereiten und visualisieren können.

Um die reibungslose Zusammenarbeit zwischen den beteiligten Akteuren sicherzustellen, sollte auf nationaler Ebene eine **Koordinierungsstelle** eingerichtet werden. Es wird vorgeschlagen, diese Stelle beim **DELFI e.V**. zu verankern, der dadurch die Verantwortung über das Fahrzeugkataster übernimmt. Dieser Ansatz hat sich z.B. bereits bei der DELFI-Integrationsplattform (DIP) bewährt. Darüber hinaus gehört zum Aufgabenspektrum, den Austausch zwischen den Akteuren zu moderieren und Richtlinien zu definieren. Des Weiteren schreibt der DELFI e.V. entweder den Auftrag zum dauerhaften operativen Betrieb des Fahrzeugkatasters aus, wie beim zentralen Haltestellenverzeichnis (ZHV), oder übergibt ihn, wie bei der DIP, an ein Vereinsmitglied, d.h. Verkehrsverbund bzw. -gesellschaft.

Der **Fahrgast** fungiert als passiver **Nutzer** der Fahrzeugdaten. Durch eine um Fahrzeug-Informationen angereicherte Fahrgastauskunft kann er fundiertere Entscheidungen bzgl. seiner Reiseplanung treffen.

In **Tabelle 2** sind zur Übersicht nochmals alle Akteure, ihre geplanten Rollen und ihre Verantwortlichkeiten tabellarisch aufgeführt.

**Tabelle 2:** Akteure und ihre Aufgaben

| **Akteur**                           | **Aufgabe**                     | **Beschreibung**                                                                                                                                           |
| ------------------------------------ | ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Verkehrsunternehmen**              | Datenlieferung                  | Erfassung und Pflege der Fahrzeug(typen)daten, Verknüpfung des Sollfahrplans mit Meta-Verkehrsmittel, Verknüpfung von IBIS bzw. ITCS mit Fahrzeugmodell-ID |
| **Fahrzeughersteller**               | Datenlieferung                  | Bereitstellung von Fahrzeugdaten (bei Neuanschaffung)                                                                                                      |
| **Verkehrsverbünde**                 | Integration, Qualitätssicherung | Integration, Kontrolle und Weiterleitung der Daten auf Landesebene, Überwachung gesetzlicher Vorgaben                                                      |
| **Systemhäuser<br>IT-Dienstleister** | Software-Entwicklung            | Weiterentwicklung der Datenintegrations- und Auskunftsplattformen, Schnittstellenmanagement                                                                |
| **DELFI e. V.**                      | Koordinierung                   | Definition von Richtlinien, Moderation zwischen beteiligten Akteuren                                                                                       |
| **Fahrgäste**                        | Indirekte Nutzung               | Nutzung der Daten über Auskunftssysteme                                                                                                                    |
## Datenverarbeitungsprozesse 

Um die Verfügbarkeit und Qualität der Fahrzeugdaten zu gewährleisten, müssen entsprechende Prozesse für die Erfassung, die Speicherung, die Verarbeitung und die Nutzung der Daten definiert und implementiert werden. Da diese Abläufe eng mit der Verortung des Fahrzeugkatasters innerhalb der komplexen ÖPV‑Struktur Deutschlands verknüpft sind, wird eine vereinfachte Übersicht des Datenflusses in **Abbildung 2** dargestellt.

![Integration des Fahrzeugkatasters in den Datenfluss des ÖPV](images/Datenfluss-Kataster.png)
**Abbildung 2**: Integration des Fahrzeugkatasters in den Datenfluss des ÖPV

> [!IMPORTANT]
> Die Kommunikation zwischen Auskunftssystem und Kataster weißt in der gegenwärtig beschriebenen Ausführung nicht die benötigte Geschwindigkeit auf, die für eine schnelle Auskunft mit vielen Zugriffen nötig ist.
> Um dies zu erreichen, müssen die Fahrzeugeigenschaften bereits über die Solldaten in die Auskunft gelangen. Um bei Disposition von Fahrzeugtypen, die den Solldaten unbekannt sind, die Auskunft zu ermöglichen, könnten die gebräuchlichsten Fahrzeugtypen in den Solldaten vorgehalten werden, um direkte Anfragen an da Kataster zu vermeiden. 

Bevor Fahrzeugdaten im Fahrzeugkataster hinterlegt werden können, müssen noch nicht vorliegende Fahrzeuginformationen vor Ort am Fahrzeug erhoben werden, sofern diese nicht bereits in internen Systemen vorliegen. Dies ist im Besonderen dann der Fall, wenn es in den Vorgaben der Nahverkehrspläne oder gesetzlichen Regelungen Ermessensspielräume bzw. zulässige Wertebereiche gibt. Zur Unterstützung der Vor-Ort-Erhebung wird die Entwicklung einer entsprechenden Software bzw. Handy-App empfohlen.

Im Rahmen der Sollfahrplan-Erstellung durch die Verkehrsunternehmen werden idealerweise die für die jeweiligen Verbindungen geplanten Fahrzeuge hinterlegt. Da die Verkehrsunternehmen zum Zeitpunkt der Sollfahrplan-Erstellung meist jedoch noch nicht wissen, welches exakte Fahrzeug tatsächlich zum Einsatz kommen wird, kann in den Sollfahrplandaten auf kein konkretes Fahrzeugmodell aus dem Kataster verwiesen werden. Für die Vorausplanung von Reiseketten ist es aber besonders für Menschen mit Behinderung essentiell, dass Fahrzeugdaten bereits in den Sollfahrplandaten enthalten sind.  Die vorgeschlagene Lösung zur Überwindung der Diskrepanz zwischen Nichtplanbarkeit seitens des Verkehrsunternehmens und Informationsgehalt in der Fahrgastinformation sieht vor, dass Verkehrsunternehmen anhand ihrer Flotte und den Verkehrsverträgen eine Auswahl ihrer potentiell verkehrenden Fahrzeugmodelle je Route bestimmen. Folglich können alle **Gemeinsamkeiten** der ausgewählten Fahrzeugmodelle wie Einstiegshöhe, vorhandene Rampe oder Ansagen in den Sollfahrplandaten und damit auch in der Fahrgastinformation verwendet werden. Dabei gilt, je kleiner die Auswahl und je ähnlicher die Fahrzeugmodelle sind, desto mehr und genauere Daten können berücksichtigt werden.

Nachdem die Sollfahrpläne in den Datenintegrationssystemen der Verkehrsverbünde aggregiert wurden, werden diese abhängig von den zuvor festgelegten Fahrzeugmodellen mit Routing-Attributen für die Fahrgastauskunft angereichert. Die angereicherten Sollfahrplan-Daten werden anschließend an die Landesdatenpools und schließlich zur DIP weitergeleitet.

Damit Auskunftssysteme (z.B. HAFAS, DIVA) für Echtzeit-Informationen zu Eigenschaften und Ausstattung eines Fahrzeugs das entsprechende Fahrzeugmodell eindeutig referenzieren können, muss im on-board IBIS der Fahrzeuge die jeweilige Fahrzeugmodell-ID aus dem Fahrzeugkataster hinterlegt werden. Alternativ kann die Fahrzeugmodell-ID von einem off-board System des Verkehrsunternehmens, welches IBIS-Daten anreichert, zugewiesen werden; im Sinne einer Matching-Tabelle zwischen IBIS-Fahrzeug-ID und Fahrzeugmodell-ID des Fahrzeugkatasters. Idealerweise wird zusätzlich eine Versionsnummer des entsprechenden Fahrzeugkataster-Eintrags hinterlegt. Die Angabe beider Werte wird empfohlen, um reproduzierbare Ergebnisse zu erhalten, vor allem wenn Fahrzeugmodelle referenziert werden, die nicht selbst erstellt wurden. Wird die Versionsnummer bei der Referenzierung weggelassen und nur die ID hinterlegt, wird immer die aktuellste veröffentlichte Version des Fahrzeugmodells referenziert. 

Sobald eine geplante Fahrt bedient wird, wird ein konkretes Fahrzeug über das darin verbaute IBIS mit der Route verknüpft, wodurch eine Fahrzeugmodell-ID für die Verbindung zur Verfügung steht. Über diese könne nun detaillierte Informationen aus dem Fahrzeugkataster abgerufen und in der Fahrgastauskunft berücksichtigt werden. **Siehe Anmerkung oben.**

Damit die Auskunftssysteme nicht für jede Verbindung das Kataster anfragen müssen, wird vorgeschlagen, dass die Datenintegrationssysteme in regelmäßigen Abständen den aktuellen Datenbestand des Fahrzeugkatasters (als NeTEx-Export) beziehen und diesen für eine effiziente Auskunft vorprozessieren und lokal vorhalten.

## Nutzer-Management

Das Fahrzeugkataster sollte mit einem Nutzer‑Managementsystem ausgestattet werden, welches u.a. feingranulare Zugriffsrechte sowie rollen‑spezifische Oberflächen ermöglicht. Dabei werden folgende **Grundprinzipien** verfolgt:

- **Registrierungspflicht**: Um abseits des beschränkten offenen API-Endpunkts Zugriff auf das Fahrzeugkataster zu erlangen, muss sich jeder Nutzer registrieren, analog zum Zentralen Fahrzeugregisters (ZHV). Dies ermöglicht nachzuvollziehen, von wem die Daten genutzt werden. 
- **Rechtevergabe**: Bei der Registrierung eines Kontos mit der Rolle "Öffentlichkeit", ist dieses sofort freigeschaltet und erhält automatisch die entsprechenden Zugriffsrechte. Wenn ein Konto mit der Rolle "Verkehrsunternehmen" bzw. "Verkehrsverbund" registriert wird, müssen weitere Kriterien erfüllt werden, um sicherzustellen, dass die Registrierung tatsächlich durch ein Verkehrsunternehmen bzw. -verbund erfolgt ist. Nach der manuellen Überprüfung werden von einem Administrator die entsprechenden zusätzlichen Zugriffsrechte gewährt.
- **API-Authentifizierung**: Jeder Nutzer muss vom Fahrzeugkataster automatisch generierte API-Schlüssel verwenden, um abseits der Weboberfläche und des beschränkten offenen API-Endpunkts auf Daten zugreifen zu können. Dabei können pro Nutzer mehrere API-Schlüssel z.B. für unterschiedliche Anwendungen verwendet werden.
- **Monitoring & Load‑Balancing**: Durch die eindeutige Zuordnung von API‑Schlüsseln lässt das Kataster die Herkunft von Lastspitzen exakt bestimmen und bei Bedarf Zugriffslimits (Rate‑Limits, Tages‑Kontingente) setzen, um die Verfügbarkeit des Fahrzeugkatasters zu gewährleisten.
- **Nutzungsstatistiken**: Zugriffsprotokollierung werden gemäß DSGVO minimal gehalten und nur erfasst, um die Funktionsfähigkeit des Fahrzeugkatasters zu gewährleisten.

Des Weiteren wird das in **Tabelle 3** dargestellte **Rollen-Modell** vorgeschlagen.

**Tabelle 3:** Rollen und ihre Zugriffsrechte

| Rolle                   | Zugriffsrechte                                                                               | Mögliche Funktionen der Nutzeroberfläche            |
| ----------------------- | -------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| **Öffentlichkeit**      | Lesezugriff auf sämtliche offenen Daten (z. B. Fahrzeugmodelle, Barrierefreiheits‑Attribute) | Katalog‑Ansicht, Download‑Optionen                  |
| **Fahrzeughersteller**  | Lesen- und Schreibzugriff auf die eigenen Fahrzeugdaten                                      | Flotten-Übersicht, Eingabe‑ und Editier‑Formulare   |
| **Verkehrsunternehmen** | Lesen- und Schreibzugriff auf die eigenen Fahrzeugdaten                                      | Flotten-Übersicht, Eingabe‑ und Editier‑Formulare   |
| **Verkehrsverbünde**    | Lesen- und Schreibzugriff auf die Fahrzeugdaten aller zugeordneten Verkehrsunternehmen       | Aggregierte Flotten‑Übersichten, Neueste Änderungen |
| **Administrator**       | Lesen- und Schreibzugriff auf alle Fahrzeugdaten, Vergabe von Zugriffsrechten                | Erweiterte Katalog‑Ansicht, Nutzungsstatistiken     |

## Lizenzierung und Open-Data-Strategie

Für das Fahrzeugkataster wird ein **Dual-Licensing-Modell** vorgeschlagen, das sowohl den Anforderungen an eine öffentliche Infrastruktur als auch den Interessen der Privatwirtschaft gerecht wird.

Der **Kern des Systems**, d.h. die zentrale Plattform sowie die Schnittstellen (API), wird wie in [Anforderungen](#anforderungen) festgehalten, unter der **European Union Public Licence (EUPL)** veröffentlicht. Dies gewährleistet:

- die volle Rechtssicherheit im europäischen Kontext,
- die Sicherstellung, dass Weiterentwicklungen und Anpassungen der Kernkomponenten ebenfalls wieder offen zugänglich bleiben (Copyleft-Effekt),
- dass mit öffentlichen Mitteln entwickelte Software auch der Öffentlichkeit dauerhaft zugutekommt.

Für **optionale Module, Integrationen oder spezifische Erweiterungen** kann ein **beliebiges Lizenzmodell** (z. B. MIT, Apache 2.0) gewählt werden. Dadurch können Unternehmen z.B. eigene kommerzielle Zusatzkomponenten entwickeln, ohne ihren Quellcode offenlegen zu müssen. Zugleich bleibt die Möglichkeit bestehen, offene Erweiterungen freiwillig zur Community zurückzugeben.

Dieses Modell verbindet Offenheit durch EUPL im Kern und Flexibilität durch permissive Lizenzierung für Zusatzmodule. Das Lizenzmodell fördert damit die Akzeptanz sowohl bei öffentlichen Akteuren (Aufgabenträger, Verbünde, Verkehrsunternehmen) als auch bei privatwirtschaftlichen IT-Dienstleistern und Systemhäusern, die bestehende Systeme an das Kataster anbinden oder eigene Lösungen entwickeln möchten.

Für die im Fahrzeugkataster gespeicherten Fahrzeugdaten, welches überwiegend **fahrgastrelevante Informationen** sind, wird empfohlen, sie als Open Data unter der Lizenz **Creative Commons Namensnennung 4.0 International (CC BY 4.0)** bereit zu stellen. Damit wird nicht nur die Integration in Fahrgastinformationssysteme ermöglicht, sondern zugleich eine breite Nachnutzung durch Forschung, Wirtschaft und zivilgesellschaftliche Akteure gefördert. Voraussetzung hierfür ist, dass Datenlieferanten, d.h. Verkehrsunternehmen und Fahrzeughersteller, das entsprechende Nutzungsrecht gewähren. Die Zustimmung dafür kann im Registierungsprozess abgefragt werden.

## Weiterentwicklung und Interoperabilität

Die Daten des Fahrzeugkatasters sind nicht statisch, sondern unterliegen kontinuierlichen Veränderungen. Diese ergeben sich einerseits aus neuen technischen Anforderungen und gesetzlichen Vorgaben, andererseits aus der Erschließung neuer Anwendungsfälle, etwa im Bereich der Fahrgastinformation oder der Barrierefreiheit. Daraus ergibt sich, dass sowohl das Fahrzeugkataster selbst als auch dessen zugrunde liegendes Datenmodell weiterentwickelt werden müssen. Diese Weiterentwicklung muss stets auf der Nutzung bestehender Standards beruhen, wodurch die Interoperabilität mit bestehenden und zukünftigen Systemen gewährleistet wird.

Daher wird nahegelegt, dass die Koordinierungsstelle bzw. der Betreiber des Fahrzeugkatasters sich auf europäischer Ebene aktiv in den CEN-Gremien an der Standardisierung von NeTEx beteiligt. Durch eine Mitwirkung kann sichergestellt werden, dass die Anforderungen des Fahrzeugkatasters in der Weiterentwicklung des Standard Berücksichtigung finden.

Bei der Weiterentwicklung des Fahrzeugkatasters selbst ist ebenfalls stets sicherzustellen, dass Interoperabilität im europäischen und damit implizit nationalen Kontext gewährleistet bleibt. Nur so kann vermieden werden, dass parallele Insellösungen (in verschiedenen Ländern) entstehen, die die angestrebte Harmonisierung im Bereich der ÖPV-Fahrzeugdaten unterlaufen würden.

# Risiken und Herausforderungen

Ein deutschlandweites, zentrales Fahrzeugkataster für ÖPV-Fahrzeuge hätte viele Vorteile. Dessen Einführung bzw. Betrieb ist aber auch mit diversen Risiken und Herausforderungen verbunden.

## Technisch

- **Heterogenität der Datenerhebung**: Verkehrsunternehmen bzw. -verbünde erfassen Fahrzeugdaten, vor allem numerische, mit unterschiedlichen Methoden, wodurch z.B. "Einstiegshöhe" nicht gleich "Einstiegshöhe" ist. Daher müssen Vorgaben und Beschreibungen definiert und an die Hand gegeben werden.
- **Datenqualität und -verfügbarkeit**: Unvollständig oder fehlerhaft erfasste Daten (z. B. zur Barrierefreiheit oder zu Umweltstandards) mindern den Nutzen des Katasters. Daher müssen Verfahren implementiert werden zur (automatisierten) Qualitätssicherung.
- **Überführung ins Datenmodell**: Ohne klare Definition wie bestimmte Eigenschaften im Datenmodell (NeTEx) hinterlegt werden, besteht die Gefahr mangelnder Interoperabilität bzw. erhöhter Konvertierungs-/Interpretierungsaufwand. Aus diesem Grund werden alle Daten über das gleiche Web-Interface eingetragen und gepflegt.
- **Standardisierung**: Neue Fahrzeugtypen und -technologien (z. B. E-Busse, Wasserstoffzüge) erfordern Anpassungen am Datenmodell. Das verwendete Datenmodell NeTEx ist jedoch so ausgelegt, dass im gewissen Maße Erweiterungen eingebracht werden können und die Abwärtskompatibilität dennoch erhalten bleibt.
- **Skalierbarkeit und Performance**: Ein deutschlandweites Kataster muss Daten von hundert bis tausend Fahrzeugarten und -modellen (Busse, Bahnen, Straßenbahnen, Fähren etc. in unterschiedlichen Ausstattungsvarianten) verarbeiten und zur Verfügung stellen, mit entsprechend hohen Anforderungen an IT-Infrastruktur. Daher wird die Anzahl der zu erwartenden Anfragen im Vorfeld abgeschätzt und die Systeme für den Praxisbetrieb entsprechend ausgelegt mit der Option dieses einfach zu erweitern.

## Organisatorisch

- **Komplexität der ÖPV-Strukturen und verteilte Zuständigkeiten**: Unterschiedliche Verkehrsunternehmen und -verbünde müssen miteinander abgestimmt werden, wodurch es zu Verzögerungen bei der Umsetzung kommen kann. Hier ist es wichtig, durch entsprechende Kommunikation seitens des VDV und DELFI e.V. alle Involvierten frühzeitig mitzunehmen.
- **Akzeptanzprobleme und fehlende Anreize**: Der Mehrwert des Fahrzeugkatasters ergibt sich primär für den Fahrgast (z.B. barrierefreie Reiseplanung) und hinsichtlich der Homogenisierung der Daten für übergeordnete Planungsprozesse. Verkehrsunternehmen könnten wenig Motivation haben, detaillierte Daten zu erfassen, da der direkte Nutzen für sie nicht unmittelbar ersichtlich ist. Um diese Hemmnisse abzubauen, sollten zwei Handlungsbereiche adressiert werden. Erstens muss die Erfassung in unterschiedlichen Detailgraden ermöglicht werden. Die sich jeweils ergebenden neuen Anwendungsfälle sowie der (un-)mittelbare Nutzen (u.a. verbesserte Service‑Qualität, höhere Kundenzufriedenheit, Wettbewerbsvorteile, Flotten‑Management) sollten klar als Mehrwert kommuniziert werden, um eventuelle Widerstände abzubauen. Zweitens müssen Vorgaben zur Datenlieferung geschaffen werden entweder direkt in Ausschreibungen oder rechtlich verbindlich z.B. durch Anpassungen im BfSG, PBefG bzw. in der MDV.
- **Governance-Struktur**: Es könnte unklar sein, wer die Verantwortung für Pflege, Weiterentwicklung und Qualitätssicherung des Fahrzeugkatasters übernimmt (Bund, Länder, DELFI e.V., VDV). Die Definition von Rechten und Pflichten aller Akteure ist entscheidend für eine klare Aufgabenverteilung.

## Rechtlich

- **Lizenzen und Zugriffsrechte**: Auch wenn das Fahrzeugkataster keine sensiblen Fahrzeugdaten enthalten wird, müssen vorab ein klares Lizenzmodell und Zugriffsrechte definiert werden, wodurch festgelegt wird, wer auf diese Daten Zugriff hat und was mit den Daten gemacht werden darf. Dabei muss die Balance gefunden werden zwischen Open-Data-Verpflichtungen und Informationsschutz.

## Finanziell

- **Betriebskosten**: Kontinuierliche Wartung, Hosting der IT-Infrastruktur und das dafür notwendige Personal müssen dauerhaft finanziert werden. Daher ist es das Ziel, das Fahrzeugkataster beim DELFI e.V. anzusiedeln (vgl. ZHV, DIP), um die Kosten aus den Mitgliederbeiträgen zu decken.
- **Nachhaltigkeit und Verstetigung**: Es besteht das Risiko, dass das Kataster nach einer initialen Projektförderung (z. B. mFUND) nicht dauerhaft betrieben wird. Dies ist ein weiterer Grund das Fahrzeugkataster beim DELFI e.V. anzusiedeln.
- **Erfassungs- und Pflegeaufwand**: Verkehrsunternehmen haben mitunter nicht ausreichend Mittel für die Datenerfassung und -pflege zur Verfügung. Zur Unterstützung wird vorgeschlagen, entsprechende Förderprogramme bzw. Zuschüsse einzurichten, die die zusätzlichen Aufwendungen kompensieren. Darüber hinaus ist es erforderlich, dass das Fahrzeugkataster eine effiziente Erfassung von Fahrzeugdaten ermöglicht. Ein Software-Tool sollte bereitgestellt werden, dass die Datenerhebung vor Ort erleichtert.

Die Hauptherausforderungen liegen in der Standardisierung der Datenmodelle und -flüsse, der Gewährleistung der Datenerfassung, Sicherstellung der Datenqualität sowie der rechtlichen Verankerung. Ohne klare Abläufe, Verantwortungen und Finanzierungsmodelle besteht das Risiko, dass ein Fahrzeugkataster nur unvollständig befüllt wird und sein Nutzen für Fahrgastinformation und Planung eingeschränkt bleibt.

# Zusammenfassung

Ein deutschlandweites Fahrzeugkataster für den öffentlichen Personenverkehr stellt einen entscheidenden Baustein für die digitale Transformation des ÖPV dar. Die vorliegende Strategie verdeutlicht, dass die gegenwärtige Situation, die geprägt von fehlender Standardisierung, fragmentierten Datenbeständen und unzureichender Berücksichtigung fahrgastrelevanter Fahrzeugmerkmale ist, nicht den gesetzlichen Anforderungen und den Erwartungen an moderne Mobilitätsdienstleistungen entspricht.

Die gesetzlichen Vorgaben des PBefG, der EU-Verordnung 2017/1926 und des Barrierefreiheitsstärkungsgesetzes schaffen bereits heute eine klare Verpflichtung zur Bereitstellung von Fahrzeugdaten, insbesondere zur Barrierefreiheit und zum Umweltstandard. Gleichzeitig fehlt es bislang an einer zentralen Datenbank, die diese Informationen für alle Verkehrsträger, d.h. Schiene, Straße und Wasser, bereitstellt. Bestehende Register wie das NVR oder ECVVR erfassen lediglich Eisenbahnfahrzeuge und konzentrieren sich auf technische statt fahrgastrelevante Merkmale.

Das vorgeschlagene Fahrzeugkataster schließt diese Lücke durch eine Kombination aus technischer Entwicklung und organisatorischer Koordination. Als Open-Source-Lösung gewährleistet es nicht nur Transparenz und digitale Souveränität, sondern schafft auch die Voraussetzungen für eine breite Akzeptanz, eine nachhaltige Weiterentwicklung und eine Nutzung in anderen Ländern. 

Die strategische Bedeutung des Fahrzeugkatasters zeigt sich in drei zentralen Wirkungsbereichen:

1. **Für Fahrgäste**: Durch die Berücksichtigung von Fahrzeugeigenschaften und -ausstattung entstehen konkrete Verbesserungen bei der Planung barrierefreier Reiseketten, der Navigation bis zur Fahrzeugtür und einer differenzierten Sitzplatzwahl.
2. **Für Verkehrsunternehmen**: Die zentrale Datenhaltung reduziert Redundanzen, verbessert die Datenkonsistenz und schafft neue Möglichkeiten für datenbasiertes Flotten-Management.
3. **Für Entscheidungsträger**: Als Grundlage für verkehrsverbundübergreifende Analysen leistet das Kataster einen Beitrag zur Optimierung der Flottenplanung, zum Klimaschutz und zur Fortentwicklung der Barrierefreiheit im ÖPV.

Die Umsetzung dieses Vorhabens erfordert jedoch eine klare Koordination aller beteiligten Akteure. Die stark fragmentierte ÖPV-Landschaft in Deutschland macht es notwendig, Zuständigkeiten präzise zu definieren und Prozesse eindeutig zu verankern. Die Hauptverantwortung für die Erfassung und Pflege der Daten liegt bei den Verkehrsunternehmen, die über die relevanten Informationen verfügen. Die Verkehrsverbünde sind für die Integration in die Sollfahrpläne und die Qualitätssicherung zuständig, während Systemhäuser wie IVU, Mentz und HaCon die notwendigen Anpassungen an bestehenden Systemen vornehmen müssen. Als zentrale Koordinierungsstelle empfiehlt sich der DELFI e.V., der bereits mit dem Zentralen Haltestellenverzeichnis (ZHV) und der DELFI-Integrationsplattform (DIP) erfolgreich vergleichbare Infrastrukturen betreibt.

Die vorgeschlagene Umsetzungsstrategie mit ihren klaren Meilensteinen und parallelen Arbeitssträngen bietet einen realistischen Weg, das Fahrzeugkataster schrittweise in den operativen Betrieb zu überführen. Besonders entscheidend ist dabei die frühzeitige Einbindung aller Stakeholder, um Akzeptanzprobleme abzubauen und die Motivation der Verkehrsunternehmen zu stärken. Der rechtliche Rahmen muss klare Anreize schaffen, während gleichzeitig der Erfassungsaufwand durch effiziente Tools und Prozesse minimiert wird.

Bund, Länder, Verkehrsverbünde, Verkehrsunternehmen und Systemhäuser müssen sich aktiv an der Umsetzung dieses Vorhabens beteiligen. Nur durch eine gemeinsame Anstrengung kann das Potenzial eines deutschlandweiten Fahrzeugkatasters vollständig genutzt werden; für einen inklusiven, digital vernetzten ÖPV, der den Anforderungen der Mobilitätswende gerecht wird. Mit dem vorliegenden Strategiepapier liegt ein konkreter Fahrplan vor, der nun in die Tat umgesetzt werden muss.
