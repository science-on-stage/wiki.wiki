Welcome to the science-on-stage wiki!

Here you can find all the information you need to understand how to run the scripts included in this repository and what kind of reports are generated. 

## General information
### File types
**Note:** It is highly recommended to use RStudio to open and run these scripts. 
There are five main file types we used here: 
* *.R: R scripts which can be run by selecting small subsets of code and clicking on "Run" in Rstudio, or by simply telling RStudio to run the whole script. Note that many of the R files require some user input, so the script being run will pause until that input is provided.
* *.Rmd: another kind of R file called "R Markdown" file. This type of file enables the generation of HTML, PDF and Microsoft Word reports and consists of individual code "chunks" which are run one at a time, so that the output of each chunk appears beneath it. This type of file makes it easier to check on the progress of data cleaning when there is a lot of missing data to be eliminated and/or when it is necessary to check that certain variable operations have been successful because the output is displayed directly in the Rmd document. To generate a report, enter the desired output format at the top of the document and click on "knit" in RStudio. 
* *.html/pdf/docx: The reports can be generated in each of these formats, based on the user's needs. 
* *.csv: The datafiles used in many R files are in csv format (always semi-colon-delimited for compatibility with German devices, which use the colon to separate decimals). These can be opened in both Microsoft Excel and R/RStudio.
* *.xlsx: for ease of access for non-R users, all data is also saved as .xlsx Workbooks so that users can work with the data in Microsoft Excel if needed. 

### Directory structure
[insert image/summary] of final folder structure here.]