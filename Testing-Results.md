* [Test Overview](#test-overview)
    * [Input Criteria](#input-criteria)
* [Tutorial](#tutorial)
    * [How to get ChartAdvisor?](#how-to-get-chartadvisor)
    * [How to generate recommendations?](#how-to-generate-recommendations)
    * [How to add values to dictionary?](#how-to-add-values-to-dictionary)
* [Charts](#charts)
* [System Requirements](#system-requirements)

## Test Overview
In order to test the effectiveness of the recommendation algorithm under the hood of ChartAdvisor, different input selections were performed resulting in a variety of recommendation lists. Moreover, results were compared with recommendations from other tools such as [Microsoft Excel 2013 Chart Recommendation Tool](https://support.office.com/en-gb/article/Create-a-chart-387f3d53-c182-426b-89af-161322ef593f) and also considering the results of a random recommendation. In the following sections more details are given:

### Input Criteria
To consider different test scenarios in ChartAdvisor, 5 (five) diverse input data (data-sets, properties datatype and levels of measurement) were used in the test.  

**1.** Input data: fertilityRates.rdf (download here), Selected properties: ID, Population, Region, FertilityRate, LifeExpectancy. 

   | ID | Population | Region | FertilityRate | LifeExpectancy |
   |--------|--------|--------| --------| --------|
   |DEU| 81902307 | Europe | 1.36 | 79.84 |
   |CAN| 33739900 | North America | 1.67 | 80.66 |
   |DNK| 5523095 | Europe | 1.84 | 78.6 |
   |...| ... | ... | ... | ... |

**2.** Input data: The second input data tested is a variation of the properties selected from previews file fertilityRates.rdf, in this case only the properties ID and Population were considered. 

**3.** Input data: geodata.rdf (download here), Selected properties: NameShort, PopulationYear, PopulationTotal. 

   | NameShort | PopulationYear | PopulationTotal | 
   |--------|--------|--------| 
   |Botswana| 2010 | 2007.0 |
   |Croatia| 2010 | 4403.0 | 
   |Ethiopia| 2010 | 82950.0 | 
   |...| ... | ... | 

**4.** Input data: Newspaper-Articles-Analysis.ttl (download here), Selected properties: label, nrPages. 

   | label | nrPages | 
   |--------|--------|
   |NPA1| 5 | 
   |NPA6| 12 | 
   |...| ... | 

**5.** Input data: Water-Quality-Analysis.ttl (download here), Selected properties: valuePre, month. 

   | valuePre | month | 
   |--------|--------|
   |0.117| 1 | 
   |0.191| 2 | 
   |-0.999| 7 | 
   |...| ... | 

