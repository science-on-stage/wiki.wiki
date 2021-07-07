* Deciders: Malte, Daniela 
* Date: 2021-07-07 

## Summary

### Context and Problem Statement (Issue)

Im *Surveymonkey*-Datenfluss werden zunächst die Daten aus verschiedenen Quelldateien zusammengefasst (siehe [[Daten zusammenfügen|Daten zusammenfügen]]). Der prozessual nächste Schritt ist die Auswertung der Rohdaten. Bislang geschah dies weitestgehend unsystematisch und manuell. Anliegen dieses Teilprozesses ist es, diesen Prozess zu (teil-)automatisieren.

### Decision Outcome

parametrisierter R-Markdown-Report, um gängige Auswertungen automatisiert zu ermöglichen. Dies beinhaltet vor allem einzelne Webinare, aber auch aggregierte Auswertungen bzw. Vergleiche zwischen Webinaren. Reports werden als `.html` oder `.docx` ausgegeben.

### Relating Script or Report

`scripts/surveymonkey/02_write_report.R`
`scripts/surveymonkey/helpers.R`
`scripts/surveymonkey/Survey.Rmd`
`scripts/ci.R`
`scripts/SonS_design.css`

### Required Input

`data/processed/surveymonkey/collectors.csv`
`data/processed/surveymonkey/responses.csv`

### Outcome

`data/reports/html/*.html`
`data/reports/word/*.docx`

-------------------------

## Context and Problem Statement (Issue)

Zu jedem Seminar legt *Science on Stage* bis zu 3 anonymisierte Umfragen bei *Surveymonkey* an und versendet die Links an Teilnehmer des Webinars:

1. Bewertung des Webinars unmittelbar nach der Durchführung. Versand an alle Teilnehmer.
2. Langzeitevaluation nach 3 Monaten. Versand nur an Teilnehmer, die der  Langzeitevaluation zugestimmt haben.
3. Langzeitevaluation nach 6 Monaten. Versand nur an Teilnehmer, die der  Langzeitevaluation zugestimmt haben.

[[Daten zusammenfügen|Daten zusammenfügen]] dokumentiert, wie die *Surveymonkey*-Daten aus verschiedenen Quellen eingelesen, bereinigt und zusammengefügt werden. Das Ergebnis sind zwei `.csv`-Dateien, die im Verzeichnis `data/processed/surveymonkey` liegen. Das Auswerten dieser Daten stellt den prozessual nächsten Schritt dar.

## Umsetzung

**TBD** (Umsetzung noch nicht 100% klar)

## Relating Script or Report

**TBD** (Umsetzung noch nicht 100% klar)

## Required Input

**TBD** (Umsetzung noch nicht 100% klar)