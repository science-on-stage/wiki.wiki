# Separate csv-Dateien aus Surveymonkey zusammenfügen und via Skript in einheitlichen Datensatz verwandeln

* Deciders: Malte, Daniela 
* Date: 2021-07-07 

## Summary

### Context and Problem Statement (Issue)

Problem: Separate Entitäten für einen Datensatz: Die `CollectorList.csv` enthält Metainformationen zu den Webinaren (v.a. Name und Datum des Webinars), `Feedback*.csv` enthält Antworten zu einzelnen Survey-Items. Darüber hinaus liegt eine Trennung zwischen "DE"- bzw. "EU"-Workshops vor. Wie können diese Daten kombiniert werden, um sie dann auszuwerten?

### Decision Outcome

Erstellen eines Skriptes, um die Daten zu kombinieren. Die finale "joined" Tabelle mit Items und Collectors wird als csv und xlsx abgespeichert. Sie dient als Ausgangspunkt für [[automatisierte Reports|automatisierte Reports]] sowie einzelne manuelle *ad hoc*-Reports.

### Relating Script or Report

`scripts/surveymonkey/01_aggregate_surveys.R`
`scripts/surveymonkey/helpers.R`

### Required Input

`data/raw/Webinare/Surveymonkey (DE|EU)/*.csv`

### Outcome

`data/processed/surveymonkey/collectors.csv`
`data/processed/surveymonkey/collectors.xlsx`
`data/processed/surveymonkey/responses_joined.csv `
`data/processed/surveymonkey/responses_joined.xlsx`

-------------------------

## Context and Problem Statement (Issue)

Zu jedem Seminar legt *Science on Stage* bis zu 3 anonymisierte Umfragen bei *Surveymonkey* an und versendet die Links an Teilnehmer des Webinars:

1. Bewertung des Webinars unmittelbar nach der Durchführung. Versand an alle Teilnehmer.
2. Langzeitevaluation nach 3 Monaten. Versand nur an Teilnehmer, die der  Langzeitevaluation zugestimmt haben.
3. Langzeitevaluation nach 6 Monaten. Versand nur an Teilnehmer, die der  Langzeitevaluation zugestimmt haben.

Da wir keinen Zugriff auf die *Surveymonkey API* haben, muss der Export nach wie vor regelmäßig händisch erfolgen. Hierzu werden zwei Typen von `csv`-Dateien auf dem Laufwerk abgelegt:

1. `CollectorList.csv` enthält Metainformationen zu den Webinaren (v.a. Name und Datum des Webinars).
2. `Feedback*.csv`  enthält Antworten zu einzelnen Survey-Items. In einer Datei sind Antworten zu verschiedenen Webinaren enthalten.

Diese Daten liegen für "DE"- bzw. "EU"-Workshops getrennt vor, da auch der manuelle Export von Surveymonkey einzeln erfolgt (@Daniela: stimmt das?). **Prozesstechnisch startet der von Correlaid begleitete *Surveymonkey*-Workstream also erst mit dem Auffinden und Einlesen dieser `.csv`-Dateien.**

Ziel dieses Teilproblems ist es, die Daten, die sich in verschiedenen Quelldateien befinden, einheitlich und *auswertbar* zusammenzuführen, um weitergehende Analysen zu ermöglichen (siehe z.B. [[automatisiertes Reporting|automatisierte Reports]]).

## Umsetzung

Das zentrale Element ist das Skript `scripts/surveymonkey/01_aggregate_surveys.R`. Es sucht zunächst in den Verzeichnissen `data/raw/Webinare/Surveymonkey DE` sowie `data/raw/Webinare/Surveymonkey EU` rekursiv nach **allen** `.csv`-Dateien, und liest diese ein. Dabei werden nur Dateien, die exakt `CollectorList.csv` genannt sind, als Webinar-Metainformationen eingelesen. **Alle anderen** `.csv`'s werden als Antworten zu Surveys eingelesen und im entsprechenden Format erwartet. Demnach sollten in den obig genannten Ordnern nur `.csv's` abgelegt werden, die über einen Export bei Surveymonkey generiert wurden (@Daniela: die Umsetzung mit der Namen-Dichotomie richtet sich an der Projekt-Ordnerstruktur aus. Das lässt sich aber relativ leicht anpassen.). Die Daten dieses zweiten Typs werden auch gleich bereinigt. Dafür wird die Funktion `load_svm_export` aus dem *Low Level-Skript* `helpers.R` verwendet. Beim Import je Datensatz wird eine zusätzliche Spalte erstellt, die den *EU/DE*-Scope kennzeichnet.

In *R* werden Dateien des gleichen Typs *zeilenweise* aneinandergehängt, sodass - analog zu den zwei Dateitypen in den Quellverzeichnissen - 2 "große" Datensätze entstehen:

1. Datensatz mit Metainformationen zu den Webinaren (eine Zeile entspricht einem Webinar)
2. Datensatz mit Antworten zu einzelnen Survey-Fragen (eine Zeile entspricht einem Webinar-Teilnehmer)

Anschließend bringt das Skript die beiden Datentypen über einen *Join* zusammen. Dabei wird die von *Surveymonkey* vergebene *Collector ID* als *Join-Variable* verwendet. Der dadurch entstehende Datensatz wird unter dem Namen `responses_joined` als `.csv` und `.xlsx` im Pfad `data/processed/surveymonkey` abgespeichert. Auch der Datensatz mit Metainformationen zu den Webinaren wird dort unter dem Namen `collectors` abgelegt. Die abgelegten Dateien können für ad-hoc-Anfragen und Auswertungen verwendet werden, sollten aber vorzugsweise nicht verändert oder verschoben werden.

## Relating Script or Report

* `scripts/surveymonkey/01_aggregate_surveys.R`: enthält die [oben beschriebene](#umsetzung) *High-Level-Logik*, um die Daten einzulesen, zu reinigen, zusammenzuführen und abzuspeichern.
* `scripts/surveymonkey/helpers.R`: enthält *Low-Level-Funktionen*, die u.a. in `scripts/surveymonkey/01_aggregate_surveys.R` ausgeführt werden. Dazu gehört ein *Wörterbuch*, dass es ermöglicht, Fragen auf Deutsch und Englisch zusammenzufassen.

## Required Input

* `data/raw/Webinare/Surveymonkey DE/*.csv`: Daten in diesem Ordner werden als `DE`-Webinare gekennzeichnet.
* `data/raw/Webinare/Surveymonkey EU/*.csv`: Daten in diesem Ordner werden als `EU`-Webinare gekennzeichnet.

***


## Auswertungsbedarf/Anforderungen

Die Umfragen auf Surveymonkey eröffnen drei (?) Arten von Auswertungsmöglichkeiten:

1. Auswertung einzelner Webinare für interne Zwecke und als Feedback für Dozenten
2. (regelmäßige) aggregierte Auswertung der Surveys (z.B. wie erfahren die Leute von den Webinaren) über verschiedene Workshops hinweg
3. ad hoc-Auswertungen

## 1. Auswertung/Feedback einzelne Webinare

#### Beschreibung

Nach Abschluss eines Online-Webinars evaluiert *Science on Stage* das über *Surveymonkey* eingesammelte Feedback. Die "Insights" werden dann gefiltert (!) an den Dozenten des Webinars weitergeleitet. Da die Umfragen zwischen den Webinaren gleich sind, lassen sich standardisierte Plots und Tabellen definieren und generalisiert implementieren.

#### vorgeschlagene Umsetzung: *RMarkdown*

Wir erstellen eine *RMarkdown*-Datei mit einem Parameter, der ein bestimmtes Webinar eindeutig identifiziert (z.B. `CollectorName` oder `CollectorID`). Mit dieser Information durchsucht *R* die `.csv`-Dateien auf dem Laufwerk nach allen Antworten zu diesem Webinar und erstellt einen Bericht mit (noch detailliert zu definierenden) Plots und Tabellen. Da nicht alle Informationen an den Dozenten weitergeleitet werden, ist es denkbar, zwei Versionen zu erstellen, eine für interne Zwecke, eine zum Weiterversand. Mitarbeiter von *Science on Stage* müssen zur Erstellung des automatisierten Reports lediglich den Webinar-Parameter anpassen und die Datei dann ausführen.



#### offene Fragen

**Q:** In der CorrelCloud sind gibt es genau *4* *.csv*-Dateien, die *Surveymonkey* betreffen (`CollectorList.csv` und *Feedback*.csv*, jeweils für **DE** und **EU**.). Ist das im Live-Betriebgleich oder verstecken sich die Daten in einer Vielzahl von  Dateien? Wenn Letzteres, wie konsistent sind diese in den dafür vorgesehenen Ordnern abgespeichert und benannt?
> **A:** Es gibt noch ältere Daten bei denen es eine csv je Webinar gibt, aber die müssen nicht unbeding eingebunden werden. Letztendlich sollte es je 4 Dateien pro "Art" der Umfrage (Direkt danach, 3 Monate danach, 6 Monate danach"). Die Bennenung können wir selber wählen. Irgendwie sollte man noch die Daten mit den Webinardanwesendheitsdaten matchen.


**Q:** Unterliegt das Feedback zu einzelnen Webinaren, das an einzelne Dozenten versendet wird auch den *Corporate Design*-Vorgaben oder darf das etwas "lascher" sein? 
> **A:** Die Farben sollten passen und irgendwo unser Logo drauf sein, aber insgesamt nicht so streng.


**Q:** In welcher Form wertet ihr die Daten heute aus (Balkendiagramme, Tabellen...)? 
> **A:** Balkendiagramme bisher bzw. Kreisdiagramme. Die Frage nach der Uhrzeit haben wir nur in der Gesamtauswertung angeschaut und dann gruppiert nach Uhrzeiten.
**Q:** Wie wollt ihr das in Zukunft machen (wie vorher auch, andere Wünsche, ist uns überlassen...) 
> **A:** Wir sind hier offen für anderes.


**Q:** Die `CollectorID` wird ja von *Surveymonkey* vergeben, ihr könnt aber den `CollectorName` vergeben. Lässt sich dieser im Nachhinein noch ändern? 
> **A:** ja, lässt sich ändern.


**Q:** Sollen neben den unmittelbaren Bewertungen auch die Langzeitauswertungen an die Dozenten (gefiltert) weitergeleitet werden? 
> **A:** Nein, aber wir sollten schon die Möglichkeit haben auch zu sehen wie die Webinare im Vergleich hier abschneiden
  * Wenn ja, ist es sinnvoll, die Langzeitauswertungen in den gleichen Report zu packen (bzw. 2-3 weitere Parameter zu spezifizieren, die das flexibel machen)

**Q:** Werden auch die Langzeitevaluationen immer identische Fragen beinhalten? 
> **A:** Idealerweise ja, aber da wir uns ja auch in dem Bereich Impact Measurement weiterentwickeln, könnten sich natürlich auch die Surveys weiterentwickeln


**Q:** Ausgabeformat: `pdf`, `html`, `doc`, alle als Option? 
> **A:** html als einziges Ausgabeformat eher nein. Bericht für Referenten muss auch editierbar sein.


**Q:** Ist es denkbar, sogar einen Mailversand an den Dozenten aus *Markdown* heraus anzustoßen (eher in einer zweiten Iteration)? 
> **A:** Nein, ist immer ein persönlicher Versand, der auch durch unterschiedliche Personen bei uns erfolgt.

**Q:** Gibt es Auswertungsanforderungen, die über einen (fast) vollautomatisierten Report **nicht** abgedeckt werden können? 
> **A:** Ich denke bei der offenen Frage am Ende (Kommentare, Feedback, Themenvorschläge) kann man jetzt nicht viel auswerten, das müssen wir uns immer anschauen, aber sonst fällt mir jetzt nichts ein


## 2. aggregierte Auswertung der Surveys

#### offene Fragen

**Q:** Wertet ihr *Surveymonkey*-Daten überhaupt regelmäßig aggregiert aus bzw. besteht hier Bedarf? 
> **A:** hier habe ich eine Beispieldatei in Slack geschickt
  * Wenn ja, müssten wir die Anforderungen hier nochmal abstecken. Ich kann mir vorstellen, dass die Auswertung dazu etwas flexibler sein muss.

## 3. ad hoc-Auswertungen

#### vorgeschlagene Umsetzung: *R Script* zur Erstellung `.csv`/`.xlsx`

Wir erstellen ein *RScript*, das automatisiert alle Quelldateien (`CollectorList.csv` & `Feedback*.csv`) ausliest und geordnet als `.csv` bzw. `.xlsx` ablegt. Diese Datei kann dann für spezielle Einmal-Auswertungen konsultiert werden. Mitarbeiter von *Science on Stage* müssen lediglich das Skript ausführen, um dann mithilfe der neuen Datei die relevanten Daten herausfiltern.

