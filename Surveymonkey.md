# Surveymonkey

Zu jedem Seminar legt *Science on Stage* bis zu 3 anonymisierte Umfragen bei *Surveymonkey* an und versendet die Links an Teilnehmer des Webinars:

1. Bewertung des Webinars unmittelbar nach der Durchführung. Versand an alle Teilnehmer.
2. Langzeitevaluation nach 3 Monaten. Versand nur an Teilnehmer, die der  Langzeitevaluation zugestimmt haben.
3. Langzeitevaluation nach 6 Monaten. Versand nur an Teilnehmer, die der  Langzeitevaluation zugestimmt haben.

Da wir keinen Zugriff auf die *Surveymonkey API* haben, muss der Export nach wie vor regelmäßig händisch erfolgen. Hierzu werden zwei Arten von `csv`-Dateien auf dem Laufwerk abgelegt:

1. `CollectorList.csv` enthält Metainformationen zu den Webinaren (v.a. Name und Datum des Webinars).
2. `Feedback*.csv`  enthält Antworten zu einzelnen Survey-Items. In einer Datei sind Antworten zu verschiedenen Webinaren enthalten.

Darüber hinaus leigt eine Trennung zwischen "DE"- bzw. "EU"-Workshops vor.
**Prozesstechnisch startet der *Surveymonkey*-Workstream dieses Projektes also erst mit dem Auffinden und Einlesen dieser `.csv`-Dateien.**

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

* In der CorrelCloud sind gibt es genau *4* *.csv*-Dateien, die *Surveymonkey* betreffen (`CollectorList.csv` und *Feedback*.csv*, jeweils für **DE** und **EU**.). Ist das im Live-Betriebgleich oder verstecken sich die Daten in einer Vielzahl von  Dateien? Wenn Letzteres, wie konsistent sind diese in den dafür vorgesehenen Ordnern abgespeichert und benannt?
* Unterliegt das Feedback zu einzelnen Webinaren, das an einzelne Dozenten versendet wird auch den *Corporate Design*-Vorgaben oder darf das etwas "lascher" sein?
* **Auswertung**
  * In welcher Form wertet ihr die Daten heute aus (Balkendiagramme, Tabellen...)?
  * Wie wollt ihr das in Zukunft machen (wie vorher auch, andere Wünsche, ist uns überlassen...)
* Die `CollectorID` wird ja von *Surveymonkey* vergeben, ihr könnt aber den `CollectorName` vergeben. Lässt sich dieser im Nachhinein noch ändern?
* Sollen neben den unmittelbaren Bewertungen auch die Langzeitauswertungen an die Dozenten (gefiltert) weitergeleitet werden?
  * Wenn ja, ist es sinnvoll, die Langzeitauswertungen in den gleichen Report zu packen (bzw. 2-3 weitere Parameter zu spezifizieren, die das flexibel machen)
* Werden auch die Langzeitevaluationen immer identische Fragen beinhalten?
* Ausgabeformat: `pdf`, `html`, `doc`, alle als Option?
* Ist es denkbar, sogar einen Mailversand an den Dozenten aus *Markdown* heraus anzustoßen (eher in einer zweiten Iteration)?
* Gibt es Auswertungsanforderungen, die über einen (fast) vollautomatisierten Report **nicht** abgedeckt werden können?

## 2. aggregierte Auswertung der Surveys

#### offene Fragen

* Wertet ihr *Surveymonkey*-Daten überhaupt regelmäßig aggregiert aus bzw. besteht hier Bedarf?
  * Wenn ja, müssten wir die Anforderungen hier nochmal abstecken. Ich kann mir vorstellen, dass die Auswertung dazu etwas flexibler sein muss.

## 3. ad hoc-Auswertungen

#### vorgeschlagene Umsetzung: *R Script* zur Erstellung `.csv`/`.xlsx`

Wir erstellen ein *RScript*, das automatisiert alle Quelldateien (`CollectorList.csv` & `Feedback*.csv`) ausliest und geordnet als `.csv` bzw. `.xlsx` ablegt. Diese Datei kann dann für spezielle Einmal-Auswertungen konsultiert werden. Mitarbeiter von *Science on Stage* müssen lediglich das Skript ausführen, um dann mithilfe der neuen Datei die relevanten Daten herausfiltern.

