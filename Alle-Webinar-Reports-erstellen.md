* Deciders: Malte, Daniela 
* Date: 2021-07-21

## Summary

### Context and Problem Statement (Issue)

Im *Surveymonkey*-Datenfluss werden zunächst die Daten aus verschiedenen Quelldateien zusammengefasst (siehe [[Daten zusammenfügen|Daten zusammenfügen]]). [[Automatisierte Reports|automatisierte Reports]] dokumentiert die Anwendung und Programmlogik zur manuellen Erstellung einzelner, parametrisierter Reports. Dieses Dokument beschreibt die Option, eine Reihe von Reports in einem Schritt zu erstellen.

### Decision Outcome

minimales Skript, um für alle Webinare, zu denen es *Surveymonkey*-Daten gibt, einen Report mit Default-Einstellungen zu erstellen, sofern noch keiner existiert. Die Erstellung solcher Reports ist nur mit Standard-Einstellungen möglich (die einzige Variable ist das jeweilige Webinar). Für abweichende Parametrisierungen muss auf [[automatisierte Reports|automatisierte Reports]] zurückgegriffen werden.

### Relating Script or Report

`scripts/surveymonkey/03_render_all_individual.R`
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