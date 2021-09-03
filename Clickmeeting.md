* Deciders: Daniela, Angela, Flo, Tim
* Datum: 2021-07-14

## Zusammenfassung
### Context and Problem Statement (Issue)
Problems/Questions: 
1. Who are SonS Webinar attendees and what are they interested in? 
1. How can webinar times/dates be optimized for maximum attendance?
1. Semi-automatisation of data compilation, processing/cleaning and report generation.

**Note:** Clickmeeting (and Microsoft Teams) data concerns registrations and attendees of SonS Webinars. All data from these sources contains personal information about attendees and is subject to GDPR data protection regulations. Neither the raw, nor the cleaned data can be synced to Github or any other (unsecured) database and these datasets must be protected at all times. Only the final report can be freely shared.

## Workflow summary: scripts and reports

1. `01_scrape_clickmeeting_data.R`: download data from Clickmeeting API ([see Daten herunterladen und bereinigen](Daten-herunterladen-und-bereinigen)).
2. `02_process_data_clickmeeting.Rmd`: merge downloaded datga with Microsoft Teams data, process and clean it so it can be used in the reports ([see Daten herunterladen und bereinigen](Daten-herunterladen-und-bereinigen)).
3. in `reports/Rmd`:`clickmeeting_render_html|word|pdf.R` to run `03_analysis_data_clickmeeting.Rmd`and generate the desired report format (saved in the appropriate subfolders in `reports` ([see Webinar Reports erstellen](Webinar-Reports-erstellen)).

