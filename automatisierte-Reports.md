* Deciders: Malte, Daniela 
* Date: 2021-07-07 

## Summary

### Context and Problem Statement (Issue)



### Decision Outcome

parametrisierter R-Markdown-Report, um gängige Auswertungen automatisiert zu ermöglichen. Dies beinhaltet vor allem einzelne Webinare, aber auch aggregierte Auswertungen bzw. Vergleiche zwischen Webinaren. Reports werden als `.html` oder `.docx` ausgegeben.


Die finale "joined" Tabelle mit Items und Collectors wird als csv und xlsx abgespeichert. Sie dient als Ausgangspunkt für [automatisierte Reports](LINK TBD) sowie einzelne manuelle *ad hoc*-Reports.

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

Ziel dieses Teilproblems ist es, die Daten, die sich in verschiedenen Quelldateien befinden, einheitlich und *auswertbar* zusammenzuführen, um weitergehende Analysen zu ermöglichen [siehe z.B. automatisiertes Reporting](LINK TBD).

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
