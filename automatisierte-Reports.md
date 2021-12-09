* Deciders: Malte, Daniela 
* Date: 2021-07-21

## Summary

### Context and Problem Statement (Issue)

Im *Surveymonkey*-Datenfluss werden zunächst die Daten aus verschiedenen Quelldateien zusammengefasst (siehe [[Daten zusammenfügen|Daten zusammenfügen]]). Der prozessual nächste Schritt ist die Auswertung der Rohdaten. Bislang geschah dies weitestgehend unsystematisch und manuell. Anliegen dieses Teilprozesses ist es, diesen Prozess zu (teil-)automatisieren. Dieses Dokument beschreibt den Vorgang zur Erstellung eines **einzelnen** Reports und die zugrunde liegenden Mechaniken. [[Alle Webinar-Reports erstellen|Alle Webinar-Reports erstellen]] dokumentiert die Erstellung eines Reports zu jedem vorhandenen Webinar in einem einzigen Schritt.

### Decision Outcome

parametrisierter R-Markdown-Report, um gängige Auswertungen automatisiert zu ermöglichen. Dies beinhaltet vor allem einzelne Webinare, aber auch aggregierte Auswertungen bzw. Vergleiche zwischen Webinaren. Die Parametrisierung ermöglicht es, den gewünschten Report zu *customizen* (siehe unten). Reports werden als `.html` oder `.docx` ausgegeben.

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

## Anwendung

Das R-Skript `02_write_report.R` im Pfad `scripts/surveymonkey/` muss geöffnet werden. Nach einem kurzen Setup, in dem die externen *Setup*-Skripte geladen werden, lassen sich die Funktionen `render_html` sowie `render_docx` ausführen, um einen Report im *HTML* bzw. *Word*-Format zu erstellen. In beiden Fällen öffnet sich zunächst ein neues Fenster, um den Report zu parametrisieren. Die Optionen umfassen:
 
* Die Sprache, in der der Report geschrieben werden soll (Default: Deutsch)
* Eine Auswahl mit den Namen der auszuwertenden Webinaren. Es sind alle Webinare gelistet, die in der Datei `data/processed/surveymonkey/collectors.csv` existieren. (um diese Datei mit neueren Einträgen zu versehen, siehe [[Daten zusammenfügen|Daten zusammenfügen]]). Es können mehrere Seminare gleichzeitig ausgewählt werden.
* Eine Multi-Auswahl, die es ermöglicht, Webinare nach Datum und Region zu filtern. 
* Ein Operator, der die beiden Auswahlen miteinander verknüpft (Details siehe [Auwahl](#auswahl)).
* eine Option, um zu kontrollieren, ob Webinare aggregiert oder einzeln angezeigt werden sollen (bislang nicht umgesetzt).
* Optional: Eine *Kapitel*-Auswahl, die den Ausschluss einzelner Plots/Tabellen ermöglicht.
* Optional: Ein Feld, um den Namen der Output-Datei anzupassen (Details siehe [Dateiname](#dateiname))

Nach Auswahl der Parameter und einem Klick auf den `Save`-Button, erstellt R einen Report in einem der Verzeichnisse `reports/html/` bzw. `reports/word/`.

### Auswahl

Webinare können einzeln oder in Gruppen ausgewählt werden. Der Code prüft auf beide Bedingungen, was es erforderlich macht, die beiden Auswahlen zu verknüpfen (das ist etwas hässlich, aber dafür relativ mächtig). Der dafür vorgesehene Operator umfasst drei Optionen: `AND`, `OR` sowie `NOT`.

* `AND` wählt alle Webinare aus, die SOWOHL in der namensspezifischen Auswahl explizit ausgewählt sind ALS AUCH in die Filter der Multiauswahl fallen. Dies ist die Standardoption und eignet sich zur Auswahl einzelner Webinare (als Default sind beide Regionen und ein großer Zeitraum ausgegeben, sodass quasi nur die explizite, namensspezifische Auswahl relevant ist).

* `OR` wählt alle Webinare aus, die ENTWEDER in der namensspezifischen Auwwahl explizit ausgewählt sind ODER in die Filter der Multiauswahl fallen. Zum Beispiel kann die namensspezifische Auswahl leer bleiben (kein Webinar explizit ausgewählt), sodass nur die Multiauswahl (Region und Zeit) ausschlaggebend ist.

* `NOT` wählt alle Webinare aus, die ZWAR in der namensspezifischen Auswahl explizit ausgewählt sind, ABER NICHT in den Filter der Multiauswahl fallen. Die Option ist wahrscheinlich selten nützlich.

Wenn die gemeinsame Auswahl keine Webinare beinhaltet, wird trotzdem ein Report erstellt, der eine Fehlermeldung enthält:

> Your selection does not include any webinars. Make sure to choose the correct operator! The analysis below is invalid.

(Damit die Reporterstellung überhaupt stattfinden kann, werden zufällig 10 Antworten aus verschiedenen Seminaren gewählt, um die Plots zu generieren.)

### Dateiname

Der Nutzer/Die Nutzerin kann optional einen Namen der Output-Datei angeben. Wenn das Feld leer bleibt, greift folgende Logik:

* Ist genau ein Webinar ausgewählt: der Name der Output-Datei ist eine bereinigte Version dieses Webinars
* Ist mehr als ein Webinar ausgewählt: der Name der Output-Datei ist ein *Timestamp*, z.B. `x2021_07_21_15_57_56.html`

**Achtung:** Beim Knitten innerhalb `scripts/surveymonkey/Survey.Rmd` wird der generierte Report unter `scripts/surveymonkey/temporary` abgespeichert. Dies kann z.B. zwecks *Troubleshooting* nützlich sein. Generell ist jedoch die Nutzung der Funktionen `render_html` und `render_docx` empfohlen. Diese
verschieben den Report in die dedizierten Verzeichnisse `reports/html/` bzw. `reports/word/` und führen die oben beschriebene Logik zur Datei-Umbenennung durch.

## Umsetzung

Dieses Kapitel beschreibt die technische Umsetzung des Reports im Detail. Der Inhalt ist für die reine Anwendung der Applikation nicht notwendig.



**TBD** (Umsetzung noch nicht 100% klar)

## Relating Script or Report

* `scripts/surveymonkey/02_write_report.R`: enthält die [oben beschriebene](#anwendung) *High-Level-Logik*, um das Parametrisierungs-Fenster aufzurufen sowie den angeforderten Reports zu generieren und abzuspeichern.
* `scripts/surveymonkey/Survey.Rmd`: enthält das "Rezept", um einen Report zu generieren. 
* `scripts/surveymonkey/helpers.R`: enthält *Low-Level-Funktionen*, die u.a. in `scripts/surveymonkey/Survey.Rmd` ausgeführt werden. Dazu gehört ein *Wörterbuch*, dass es ermöglicht, Fragen auf Deutsch und Englisch zusammenzufassen.
* `scripts/ci.R`: Projektübergreifende Visualisierungsstandards (ausschließlich Optik).
* `scripts/SonS_design.css`: allgemeine Stylinginformationen zum Report (ausschließlich Optik).

### Required Input

* `data/processed/surveymonkey/collectors.csv`: Wird erstellt in [[Daten zusammenfügen|Daten zusammenfügen]]
* `data/processed/surveymonkey/responses.csv`: Wird erstellt in [[Daten zusammenfügen|Daten zusammenfügen]]
