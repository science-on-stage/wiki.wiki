## [[numbered] short title of solved problem and solution]

* Status: [proposed] <!-- optional -->
* Deciders: Daniela, Linn, Hauke <!-- optional -->
* Date: 2021-08-13 <!-- optional -->

### Context and Problem Statement (Issue)

How many people downloaded pdf documents that relate to certain categories (or topics)? Use web tracking data reporting downloads of individual documents over time and aggregate them by website (EU vs. DE), category, year, month. Also put offline purchases of print documents into the mix.


### Decision Outcome



### Resulting Script or Report

#### Primary Outcome

The `data/processed/Unterrichtsmaterialien/`[Matomo.csv](https://github.com/CorrelAid/science-on-stage/blob/main/data/processed/Unterrichtsmaterialien/Matomo_output.csv) file is our primary outcome. It reports the number of downloads on both websites (SonS.de as well as SonS.eu) and orders of print documents aggregated by 

- category [`Ali_DE`, `Code_DE`,...] , 
- year [`YYYY`], 
- month [`MM`],
- SAP [`TRUE`, `FALSE`].

#### Secondary Outcomes

The file is created by rendering `reports/Rmd/`[updateDownloads.Rmd](https://github.com/CorrelAid/science-on-stage/blob/main/reports/Rmd/updateDownloads.Rmd), which also renders a secondary outcome: the equally named html file stored in `repots/html/`.

The workflow described below also requires some manual input: The [Labelliste](https://github.com/CorrelAid/science-on-stage/blob/main/data/processed/Unterrichtsmaterialien/Labelliste%20DE%20Website_inkl%20SAP.xlsx), which maps so called Labels (i.e. paths to pdf documents) to categories, needs to be adjusted whenever there are new pdf documents that are not yet matched with categories. These adjustments will be saved such that the `Labelliste` is overwritten. As such, the `Labelliste` is both an input as well as an output.

The same logic applies to data stored in `data/processed/Unterrichtsmaterialien/`[Matomo_input.csv](https://github.com/CorrelAid/science-on-stage/blob/main/data/processed/Unterrichtsmaterialien/Matomo_input.csv) which lists the downloads per pdf document over time. Everytime the process is executed, new data are queried using the [Matomo API](https://developer.matomo.org/api-reference/reporting-api). These data are then appended to the input such that they do not need be queried once more.

### Inputs

- [Matomo_input.csv](https://github.com/CorrelAid/science-on-stage/blob/main/data/processed/Unterrichtsmaterialien/Matomo_input.csv) as described above.
- [Labelliste](https://github.com/CorrelAid/science-on-stage/blob/main/data/processed/Unterrichtsmaterialien/Labelliste%20DE%20Website_inkl%20SAP.xlsx) as described above.
- [Print_Bestellungen](https://github.com/CorrelAid/science-on-stage/blob/main/data/raw/Website_Unterrichtsmaterialien/Print%20Materialien%202020.xlsx) yields information about print orders by category.
- [Erklaerungen](https://github.com/CorrelAid/science-on-stage/blob/main/data/raw/Website_Unterrichtsmaterialien/Kategorie%20Erkl%C3%A4rung.xlsx) tells us what the category codes actually mean.


### Dependencies

The process requires you to have the permission to use the Matomo API. To put it differently: you need authorization tokens for both websites. [Here](https://matomo.org/faq/general/faq_114/) are some information on how to get them. Having these tokens, you need to store them in your Renvironment. This can be done as follows:
1. Execute `file.edit("~/.Renviron")`. This will open an `.Renviron` file.
2. Add two lines, namely: `MATOMO_TOKEN_DE = "your-de-token-goes-here"` and `MATOMO_TOKEN_EU = "your-eu-token-goes-here"`. And enter your tokens as characters.
3. Re-start R Studio.
4. Done.

The report currently reads two scripts and requires an additional one to be executed beforehand.
1. [scripts/config.R](https://github.com/CorrelAid/science-on-stage/blob/main/scripts/config.R) needs to be executed first as it installs all the packages required that are not yet installed.
2. [scripts/ci.R](https://github.com/CorrelAid/science-on-stage/blob/main/scripts/ci.R) gathers some corporate identity information for visualizations and is executed from within the report.
3. [scripts/viz-functions.R](https://github.com/CorrelAid/science-on-stage/blob/main/scripts/viz-functions.R) gives us some wrapper functions for convenient visualizations and is executed from within the report.

### Workflow

1. Run [scripts/config.R](https://github.com/CorrelAid/science-on-stage/blob/main/scripts/config.R) first to ensure that all packages are installed
2. Knit [reports/Rmd/updateDownloads.Rmd](https://github.com/CorrelAid/science-on-stage/blob/main/reports/Rmd/updateDownloads.Rmd). 
This will prompt a browser window to open in case there are some uncategorized pdf documents.
Enter data, click on synchronize 🔁 and then on *Done*.

#### Under the Hood
