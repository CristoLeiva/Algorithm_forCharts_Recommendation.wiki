* [System Overview](#system-overview)
* [Tutorial](#tutorial)
    * [How to get ChartAdvisor?](#how-to-get-chartadvisor)
    * [How to generate a recommendation?](#how-to-generate-recommendation)
* [Charts](#charts)
* [System Requirements](#system-requirements)

## System Overview
Chart Advisor is a standalone software that process an Input RDF Dataset and produce as result a ranked list of recommended visualization tools (charts) such as Pie, Column, Line charts (and [others](#charts)). The software's core algorithm is intended to be used by Linked Data Projects ([LinDa](http://linda-project.eu/)) and similar solutions.

## Tutorial
In order to start this tutorial first you must check the [System Requirements](#system-requirements) section and verify if your computer has all required programs to run ChartAdvisor. Once this process is done, follow the next sections to learn where to get ChartAdvisor and how to generate charts recommendations with this software. 

### How to get ChartAdvisor?
To get CharAdvisor go to the following link (here) on the GitHub account of the project and download `chartadvisor.zip` compressed file. Therefore, extract the executable file and resources folder in your preferred directory. 

![add](https://github.com/CristoLeiva/Algorithm_forCharts_Recommendation/blob/master/wiki_resources/user_manual/downloadprogram.gif)

### How to generate a recommendation?
**Step 1:** Lets start running ChartAdvisor.jar file (JAVA Executable), remember that the folder `/resource` must be in the same directory as the `.jar` executable file. After running the file, ChartAdvisor's graphic interface will show up. 

![add](https://github.com/CristoLeiva/Algorithm_forCharts_Recommendation/blob/master/wiki_resources/user_manual/runprogram.gif)

**Step 2:** Proceed to click in button "Open" from the main screen or select the menu item "File/Open" in the MenuBar. A file selector window will appear, proceed to select the input .rdf file. Remember that this software ONLY ACCEPTS .rdf file formats as input, any other format will be rejected and an error will be shown. Moreover, continue to open the file. Therefore, all properties included in selected input will appear o the list of checkbox properties (main screen). 

![add](https://github.com/CristoLeiva/Algorithm_forCharts_Recommendation/blob/master/wiki_resources/user_manual/openfile.gif)  

**Step 3:** Select the properties you want to consider for processing and generated the recommendation list of charts. NOTE: To ensure the correct functionality of the software and its recommendation algorithm, select no more than 4 properties and no less that 2. In case that the selection of properties is not satisfactory for a correct and accured list generation, a warning will be shown on screen.  

![add](https://github.com/CristoLeiva/Algorithm_forCharts_Recommendation/blob/master/wiki_resources/user_manual/selectproperties.gif) 

**Step 4:** Select the properties you want to consider for processing and generated the recommendation list of charts. NOTE: To ensure the correct functionality of the software and its recommendation algorithm, select no more than 4 properties and no less that 2. In case that the selection of properties is not satisfactory for a correct and accured list generation, a warning will be shown on screen. 
 
## Charts
In order to start this tutorial first you must check the [Run Requirements](#run-requirements) section and verify if your computer has all required programs to run ChartAdvisor. Once this process is done, follow the next section to learn how to generate charts recommendations with this software.

## System Requirements