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
1. **Download data from Clickmeeting API using `01_scrape_clickmeeting_data.R`.** This script defines four functions for downloading data from the Clickmeeting API. CSV-files created with these are always semi-colon-separated for compatibility with German devices.
    1. `download_meetings_and_sessions()` generates a list of all meetings and sessions that can be downloaded from the API in the `raw` subfolder (path: `data`/`raw`/`Webinare`/`api_clickmeeting/meetings_and_sessions.csv`). 
    2. `download_registrations_and_attendees()` downloads registration and attendee data (e.g., subjects they are interested in, country of origin, device used...) for an individual webinar. It takes a `meeting_id` and a `session_id` as input (these can be taken from `meetings_and_sessions.csv` for example). The data are saved in `data`/`raw`/`Webinare`/`api_clickmeeting/sessions`. Each file name contains (in this order): 
        1. Date of the meeting
        2. Meeting-ID
        3. Number of session within this particular meeting
        4. Session-ID
        5. Abbreviated meeting name
    3. `update_registrations_and_attendees()` synchronizes registration and attendee data in `sessions` with the API. If there are webinars available in the API whose registration and attendee data haven't been downloaded, they will be downloaded. If there are registration and attendee data in `sessions` that are not available in the API, no action will be taken (i.e. they will not be deleted). If any data are downloaded incorrectly the can be redownloaded using `download_registrations_and_attendees()`.
    4. `merge_all_registrations_and_attendees_data()` aggregates all individual files contained in `sessions` (i.e. registration and attendee data for individual webinars) into one file named `registrations_attendees_all.csv` in `data`/`raw`/`Webinare`/`api_clickmeeting`.

1. **Process and clean data using `02_process_data_clickmeeting.Rmd`.** Unlike the webscraping script, this script is an Rmd (R Markdown) file, so it is split into code chunks which can be run individually and the output displayed below each chunk. This facilitates checking variable names and missing values. This script cleans up variable names, missing data when applicable, country and subject interest data, etc. It outputs cleaned data as CSV and XLSX files/worksheets to the `clean` subfolder in `api_clickmeeting`. The clean data CSV is called `registrations_attendees_clean.csv` and the Excel Workbook `webinar_registrations_data.xlsx`. This file contains 6 sheets: `raw_data` , `clean_data` , `newsletter_abo_DE` , `newsletter_abo_EU` , `langzeiteval_DE` and `langzeiteval_EU` . The first two contain the raw and cleaned data, respectively, and the others are lists of participants who indicated they wanted to receive the German or international SonS newsletter, and those who indicated they were willing to be contacted for long-term evaluation of the webinar(s) they attended. 
Data from Teams will be manually merged with Clickmeeting data for now, due to late development of the Teams' API.
**Note:** You do NOT need to knit this Rmd file - its point is not to generate a report but to display the information relevant to data cleaning and processing under each chunk of code.
1. **Analyse data and generate report by running `03_analysis_data_clickmeeting.Rmd`_indirectly (see section 4.)._** This script is also an Rmd file, which enables the generation of HTML, Microsoft Word or PDF reports. This script summarises the data to answer questions 1. and 2. through filterable HTML tables and additional (but not essential) graphs. Each report will be saved to the `reports`/`html|word|pdf` subfolders as applicable. 
Through a user interface generated after initializing the report compilation, the user can decide how much data each iteration of the report should analyse, i.e., whether to select all data from the past year, past 6 months or other duration, and/or whether only one or a selection of meetings should be selected. 
      * **How the filtering user interface works:** 
          1. Select the desired language of the report (DE: Deutsch, EN: English).
          2. Choose whether you want to filter the webinars by title (instead of just using a date range or webinar type, e.g., DE/EU). Choose TRUE if this the case, otherwise choose FALSE.
          3. If you chose TRUE, click on the drop-down menu (by default it will say "Unspecified (NULL)"), and click on "use a custom value." This will make the drop-down menu empty. Click on it again to select the desired webinar titles from the list. To remove any selected option, click on the selection to remove and press the delete key. If you don't care about filtering by webinar title, you can skip this step and leave the selection on "Unspecified (NULL)." **Next is an important step.** 
          4. **Important:** If you want to filter ONLY by webinar title, choose "by title only" at this step. Choosing this option will override all the following parameters and generate a report containing only the webinars selected, ignoring any other filtering options. If you want to filter by webinar title as well as by webinars from a certain source, which occurred within a specific date range, at certain start times, with certain durations, and/or by the target region of the webinar (DE: Deutschland, EU: international), make sure you selected TRUE and specified the desired webinar titles at steps 2. and 3., and select the AND option at this step. If you don't want to filter by title at all, and only want to use the other parameters to select the content of the report, choose AND at this step and make sure you selected FALSE at step 2. 
         5. Once you're satisfied with your selections, click on `Save` to generate the report and return to the Console in RStudio.
**Coming soon:** We may include the option to name your output file before step 5. If no input is given for the file name, the report will be named the same as the RMarkdown file in the appropriate subfolder. 

1. As mentioned in section 3., the script `03_analysis_data_clickmeeting.Rmd` should be called _indirectly,_ because there are several short scripts which allow you to generate the report in the desired format (html, word, or pdf [_You can also generate an html report by choosing `knit with parameters` in the `knit` button from `03_analysis_data_clickmeeting.Rmd` but you cannot choose a different output format if you do this, and the report will then be saved in the same folder as the .Rmd file_]). There are 3 R scripts (.R) for this purpose in the `reports/Rmd` subfolder: `clickmeeting_render_html.R` for html reports (this format allows for interactive filtering within the generated tables and overall looks better), `clickmeeting_render_word.R` for reports in Microsoft Word (.docx) format, using the template in the `misc` subfolder, and `clickmeeting_render_pdf.R` for pdf reports (these are the most difficult to format so you may want to save the .docx reports as pdf to preserve the nicer formatting).   

### Overview of Scripts and Reports

1. `01_scrape_clickmeeting_data.R`
2. `02_process_data_clickmeeting.Rmd`
3. in `reports/Rmd`:`clickmeeting_render_html|word|pdf.R` to run `03_analysis_data_clickmeeting.Rmd`and generate the desired report format (saved in the appropriate subfolders in `reports`.

