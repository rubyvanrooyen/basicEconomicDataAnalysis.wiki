# Usage
For Excel spreadsheet workbooks containing data over multiple years, each sheet must extracted independently to create a CSV file per year. The software makes provision for processing multiple CSV files.  
```
python quicklook.py -h
Usage: python quicklook.py [options] <DATA file>.csv

Options:
  --version             show program's version number and exit
  -h, --help            show this help message and exit
  -o, --output          Save generated graph to PNG format
  -v, --verbose         Display graphs

  Data Grouping:
    -s SORTORDER, --sort=SORTORDER
                        Index list for sorting indicators, e.g. "0,1,2"
    --subregions        List of subregions in data
    --regions           List of regions in data
    --region=REGION     Name of region to display data
    --subregion=SUBREGION
                        Name of subregion to display data
    --colidx=COLIDX     Index of variable column selected

  Column Correlation:
    --ycol=YCOL         Column to plot on the Y-axis
    --xcol=XCOL         Column to plot on the X-axis

  Output/Display Options:
    --indicators        Output indicators to screen
    --columns           Output headers of variable columns to screen
    --table             Display data in file to screen
```  
Typical usage  
`python quicklook.py [options] <filename0.csv> <filename1.csv> ...`  
or  
`python quicklook.py [options] <*.csv>`  
where * is the standard wildcard character that will list all CSV files available

# Output data
* Display indicators and variable (expected to be the same for all CSV files)  
`python quicklook.py --indicators --columns data/SDE_DATA_2014.csv`  
```
indicators:
	 0 - Country
	 1 - Region
	 2 - Sub Region
columns:
	 3 - Road Maintenance
	 4 - Road Network
	 5 - Net Energy Imports
	 6 - Access to Electricity
	 7 - Quality of Electricity Supply
	 8 - Employment to Population Ratio
	 9 - Labor Productivity per Person Employed
	 10 - HDI
	 11 - Population Growth
	 12 - Civil Liberty and Political Freedom
	 13 - Youth Unemployment
	 14 - Media Freedom
	 15 - Corruption Perceptions Index
	 16 - Proximity to conflict
	 17 - Unweighted Rank of Political Variables
	 18 -  Journal Articles 2013
	 19 -  Journal Articles per capita
	 20 - FDI inflows
	 21 - Domestic RnD Expenditure
	 22 - Payments for IP use
	 23 - Charges for IP use
	 24 - Net Charges for IP use
	 25 - Hi Tech Exports
	 26 - GDP Growth
	 27 - GDP Growth per capita
	 28 - Population
	 29 - GDP
```
* Display all data from a file to screen  
`python quicklook.py --table data/SDE_DATA_2014.csv`

* Sorting order for indicators
  * Show indicators and note the index number  
`python quicklook.py --indicators data/SDE_DATA_2014.csv`
  * List index numbers in the order you want the indicators  
`python quicklook.py -s 0,1,2 --table data/SDE_DATA_2014.csv`
  * Default sort is _['Region', 'Sub Region', 'Country']_  
`python quicklook.py -s 1,2,0 --table data/SDE_DATA_2014.csv`


# Variable Plots
Display selected variable for quick data investigation
* The display options requires column numbers associated to the sheet headers.  
To find these indices, select columns as listed  
`python quicklook.py --columns data/SDE_DATA_2014.csv`
* Quick visualisation to evaluate usefulness or completeness of variable
  * Plot variable for all countries (note the `-v` option required to display the graphs generated)  
`python quicklook.py --colidx 6 -v data/SDE_DATA_2014.csv`  
![](https://github.com/rubyvanrooyen/basicEconomicDataAnalysis/blob/master/output/Column_Access_to_Electricity.png)
or  
`python quicklook.py --colidx 8 -v data/SDE_DATA_*.csv`
![](https://github.com/rubyvanrooyen/basicEconomicDataAnalysis/blob/master/output/Column_Employment_to_Population_Ratio.png)

  * Save output graphs to PNG image (300 dpi)  
`python quicklook.py --colidx 6 -o data/SDE_DATA_2014.csv`  
or  
`python quicklook.py --colidx 8 -o data/SDE_DATA_*.csv`  
Output the image to the current working directory using default naming convension: `Column_<Variable_Name>.PNG`


# Regional Plots
Quick visualisation to inspect relevance of variable across selected regions
* Show available regions  
`python quicklook.py --regions data/SDE_DATA_2014.csv`
```
Data Regions:
	Africa
	Africa (Middle East and North Africa)
	Africa (Sub Saharan Africa)
	East Asia and Pacific
	Europe and Central Asia
	Latin America and Caribbean
	Middle East and North Africa
	South Asia
	The Americas
Additional Regions:
	African Space Nations
	SKA Africa
	SKA Organisation
```
* Display data from a selected region  
`python quicklook.py --region 'East Asia and Pacific' --table data/SDE_DATA_2014.csv`
* Plot data from a selected region  
`python quicklook.py --region 'Africa' -v data/SDE_DATA_2014.csv`  
or  
`python quicklook.py --region 'East Asia and Pacific' -v data/SDE_DATA_*.csv`
![](https://github.com/rubyvanrooyen/basicEconomicDataAnalysis/blob/master/output/Region_East_Asia_and_Pacific_Variable_Employment_to_Population_Ratio.png)
* By replacing the `-v` option with a `-o` option the graphs displayed will the saved as a PNG image (300 dpi) in the current working directory  
`python quicklook.py --region 'East Asia and Pacific' -o data/SDE_DATA_*.csv`

### User defined regions
 - African Space Nations: Algeria, Angola, Egypt, Kenya, Morocco, Nigeria, South Africa, Tunisia  
`python quicklook.py --region 'African Space Nations' --table data/SDE_DATA_2014.csv`
 - SKA Africa: Botswana, Ghana, Kenya, Madagascar, Mauritius, Mozambique, Namibia, South Africa, Zambia  
`python quicklook.py --region 'SKA Africa' -v data/SDE_DATA_2014.csv`  
or  
`python quicklook.py --region 'SKA Africa' -o data/SDE_DATA_*.csv`
![](https://github.com/rubyvanrooyen/basicEconomicDataAnalysis/blob/master/output/Region_SKA_Africa_Variable_Corruption_Perceptions_Index.png)
 - SKA Organisation: Australia, Canada, China, India, Italy, Netherlands, New Zealand, South Africa, Sweden, United Kingdom  
`python quicklook.py --region 'SKA Organisation' -v data/SDE_DATA_*.csv`


# Sub-regional Plots
* Show available subregions  
`python quicklook.py --subregions data/SDE_DATA_2014.csv`
* Output data from a selected subregion  
`python quicklook.py --subregion 'Pacific' --table data/SDE_DATA_2014.csv`
 - Plot data from a selected subregion  
`python quicklook.py --subregion 'Pacific' -v data/SDE_DATA_2014.csv`  
or  
`python quicklook.py --subregion 'Pacific' -v data/SDE_DATA_*.csv`
 - Save output graphs to PNG image (300 dpi)  
`python quicklook.py --subregion 'Pacific' -o data/SDE_DATA_2014.csv`


# Combination Plots
Start to combine options to create more specific plots. Also note the use of both `-v` and `-o` options here to show more complex queries
* Display a single variable for a region  
`python quicklook.py --colidx 13 --region 'SKA Africa' -v -o data/SDE_DATA_*.csv`  
![](https://github.com/rubyvanrooyen/basicEconomicDataAnalysis/blob/master/output/Column_Youth_Unemployment.png)

* To display multiple variables a list of column indices can be provided.  
Note: all variables used in the display must have the same unit else the display will be useless  
Example display both Population Growth and Youth Unemployment variables  
`python quicklook.py --colidx 11,13 --region 'SKA Africa' -v data/SDE_DATA_2014.csv`

* To show this over multiple years cause a lot of clutter on the graph and thus a legend will not be displayed.  
Rather refer to the output to know what each marker on the graph represent  
`python quicklook.py --colidx 11,13 --region 'SKA Africa' -v data/SDE_DATA_*.csv --nolegend`

## Simple correlation evaluation between columns
* Plot two variables against each other for visual inspection  
`python quicklook.py --xcol 13 --ycol 8 -v -o data/SDE_DATA_2014.csv`  
![](https://github.com/rubyvanrooyen/basicEconomicDataAnalysis/blob/master/output/Youth_Unemployment_vs_Employment_to_Population_Ratio.png)
or  
`python quicklook.py --xcol 13 --ycol 8 -v data/SDE_DATA_*.csv --linefit`
![](https://github.com/rubyvanrooyen/basicEconomicDataAnalysis/blob/master/output/Youth_Unemployment_vs_Employment_to_Population_Ratio_dates.png)

## Regional correlation
* Consider various options for evaluating correlation between Youth Unemployment and Population Growth  
`python quicklook.py --xcol 13 --ycol 11 -v data/SDE_DATA_*.csv`  
![](https://github.com/rubyvanrooyen/basicEconomicDataAnalysis/blob/master/output/Youth_Unemployment_vs_Population_Growth_dates.png)

For small regions there is not a lot of data and the `--linefit` option may be selected to help clear up where the data lies  
`python quicklook.py --xcol 13 --ycol 11 -v --region 'SKA Africa' data/SDE_DATA_*.csv --linefit`  
You can do it for larger data sets as well  
`python quicklook.py --xcol 13 --ycol 11 -v data/SDE_DATA_*.csv --linefit`

Per year evaluation  
`python quicklook.py --xcol 13 --ycol 11 -v data/SDE_DATA_2014.csv`  
or  
`python quicklook.py --xcol 13 --ycol 11 -v --region 'Africa' data/SDE_DATA_2014.csv`

# All Data Plots
* Display data over all regions and subregions  
`python quicklook.py -v data/SDE_DATA_2014.csv`
* Save output graphs to PNG image (300 dpi)  
`python quicklook.py -o data/SDE_DATA_2014.csv`
![](https://github.com/rubyvanrooyen/basicEconomicDataAnalysis/blob/master/output/Variable_Youth_Unemployment.png)
