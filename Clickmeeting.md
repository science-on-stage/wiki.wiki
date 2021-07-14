## Daten bereinigen und zusammenfügen
* Deciders: Daniela, Angela, Flo, Tim
* Datum: 2021-07-14

## Zusammenfassung
### Context and Problem Statement (Issue)
Problems/Questions: 
1. Who are SonS Webinar attendees and what are they interested in? 
1. How can webinar times/dates be optimized for maximum attendance?
1. Semi-automatisation of data compilation, processing/cleaning and report generation.

**Note:** Clickmeeting (and Microsoft Teams) data concerns registrations and attendees of SonS Webinars. All data from these sources contains personal information about attendees and is subject to GDPR data protection regulations. Neither the raw, nor the cleaned data can be synced to Github or any other (unsecured) database and these datasets must be protected at all times. Only the final report can be freely shared.


### Decision Outcome
**Workflow:** 
1. **Download data from Clickmeeting API using `scrape_clickmeeting_data.R`.** This generates an aggregated list of all meetings (i.e., webinars), sessions, registrations, attendees and related data (e.g., subjects they are interested in, country of origin, device used...) in the `raw` subfolder (path: `data`/`raw`/`Webinare`/`api_clickmeeting`) called `registrations_attendees_all.csv` (always semi-colon-separated for compatibility with German devices). It also generates a list of all downloaded meetings and sessions in the same folder (`meetings_and_sessions.csv`). It also creates a folder called `registrations_attendees_einzelner_meetings`which contains CSV files with registration and attendee data for each individual meeting. Each file name contains the prefix "CM" for Clickmeeting, followed by the date of the meeting and a session number, as well as the name of the meeting. Files for Microsoft Teams data start with "MT" to indicate their source.
1. **Process and clean data using `process_data_clickmeeting.Rmd`.** Unlike the webscraping script, this script is an Rmd (R Markdown) file, so it is split into code chunks which can be run individually and the output displayed below each chunk. This facilitates checking variable names and missing values. This script cleans up variable names, missing data when applicable, country and subject interest data, etc. It outputs cleaned data as CSV and XLSX files/worksheets to the `clean` subfolder in `api_clickmeeting`. The clean data CSV is called `registrations_attendees_clean.csv` and the Excel Workbook `webinar_registrations_data.xlsx`. This file contains 6 sheets: ´raw_data` , `clean_data` , `newsletter_abo_DE` , `newsletter_abo_EU` , `langzeiteval_DE` and `langzeiteval_EU` . The first two contain the raw and cleaned data, respectively, and the others are lists of participants who indicated they wanted to receive the German or international SonS newsletter, and those who indicated they were willing to be contacted for long-term evaluation of the webinar(s) they attended. 
**Pending:** Data from Teams will be manually merged with Clickmeeting data for now, due to late development of the Teams' API.
1. **Analyse data and generate report using `analysis_data_clickmeeting.Rmd`** This script is also an Rmd file, which makes generating reports in HTML, Microsoft Word or PDF format easier. This script summarises the data to answer questions 1. and 2. through filterable HTML tables and additional (but not essential) graphs. The report and Rmd file will be saved to the `reports`/`html` and `reports`/`Rmd`subfolders, respectively. 
**Pending:** The user will be able to decide how much data each iteration of the report should analyse, i.e., whether to select all data from the past year, past 6 months or other duration, and/or whether only one or a selection of meetings should be selected. This will be implemented using a GUI so that these basic reporting functions can be accessible to non-R users. 

### Overview of Scripts and Reports

1. `scrape_clickmeeting_data.R`
2. `process_data_clickmeeting.Rmd`
3. `analysis_data_clickmeeting.Rmd`and `analysis_data_clickmeeting.html/pdf/docx`


