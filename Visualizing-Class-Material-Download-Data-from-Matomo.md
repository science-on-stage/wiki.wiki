## Visualizing Class Material Download Data from Matomo

**Run`Reports/Rmd/visualizeDownloads.Rmd`** 

**Dependencies:**
* `scripts/ci.R`
* `scripts/visualize_downloads.R`

This script `visualizeDownloads.Rmd` is an interactive Rmd file, which generates an `.jpg` image file and might enable the generation of HTML, Microsoft Word or PDF reports **in the future**. This script visualizes the Matomo download data as contained in the file `/data/processed/Unterrichtsmaterialien/Matomo_output.csv` to answer the questions outlined on the [Web Tracking Wiki Page](https://github.com/CorrelAid/science-on-stage/wiki/Update-Unterrichtsmaterialien) homepage, through visualizing graphs and a table based on the parameters chosen by the user. After parameters are chosen, a pop-up window with the graph and table will appear after running the script. 

Each graph shown in the popup-window will be saved as a `.jpg` image to the `/misc/matomo_graph_images` subfolder as applicable. Through a user interface generated after initializing the script, the user can decide how much data from the `Matomo_output.csv` should be analyzed, e.g., whether to select all data from the past year, past 6 months or other duration, and/or whether only one or a selection of categories and countries (DE or EU) should be selected. 

**How the initial filtering process user interface (pop-up) works:** 


1. Select `Knit` -> `Knit with Parameters` to start the Script.
2. A pop-up window with the user interface appears. First choose whether you like to visualize one category, multiple categories or if you want to compare categories. 
3. Based on you previous choice, select those categories that you're interested in comparing. If you previously chose `multiple categories` or `compare categories`, your choice of categories is theoretically unlimited.  Please make sure that **your choice of categories is coherent with the number of categories chosen above**, there's not error checking implemented yet.
4. Choose a starting and end date (date range), to select the time frame in which you like to see the data analyzed. 
5. Finally, filter whether you like to see the Matomo category downloads numbers from EU, DE or both. 
5. If you want to name the output file, write the desired name in the designated textbox. Each new title will have to end with ".jpg" to create an image file. If you do not insert a custom filename, the jpg will automatically be labeled with the given standard text. Note, for files not to overwrite each other, you **have** to change the filename. 
6. Once you're satisfied with your selections, click on `Knit` to generate the `.jpg`. The file will be saved in the `misc/matomo_graph_images/` folder. Next, another popup-window should open, showing the plot and table. 