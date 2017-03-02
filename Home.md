# Description
Simple python tool to quickly visualise economic indicative parameters.  
Input provided is a spreadsheet<LINK> containing variables selected by the [analyst](mailto:carla@ska.ac.za).

## Expected Layout
Excel sheets has to be extracted as CSV data files to allow easy processing. For this to be successful care should be taken when constructing each sheet in the spreadsheet.

* The first 3 columns are expected to represent [Country, Region, Sub Region]  
The data in these columns are expected to be string formatted and the names of the countries are assumed to be unique. Thus, all data for a country will be listed in the row representing that country.
* Columns 4 to N (where N is the last column) represents a list of selected variables.  
All data in these columns must be numbers with '.' used to indicate the decimals. No other string or special characters are allowed in these columns and empty columns (where there are no data) will be replaced by 0 during processing.  
The default 0 for empty data cells may be updated later.
* The first row contains the headers of each column and assumed to be strings.
* The second row contains contains the units for the respective columns also treated as string formatted characters.

An Excel spreadsheet workbook can contain multiple sheets, each containing data for a specific year
* The name of each sheet must be unique and contain the representative year / date of the data.
* Headers and units across the sheets must be the same, columns with different headers will be discarded.
* Initial implementation expects identical formatting across sheets for easy processing.

Reference: Carla's PhD

# Processing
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

## View data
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

## Display selected variable for quick data investigation
* The display options requires column numbers associated to the sheet headers. To find these indices, select columns as listed  
`python quicklook.py --columns data/SDE_DATA_2014.csv`
* Quick visualisation to evaluate usefulness or completeness of variable, or to inspect relevance of variable across selected regions.
  * Plot variable for all countries (note the `-v` option required to display the graphs generated)  
`python quicklook.py --colidx 6 -v data/SDE_DATA_2014.csv`  
![](https://github.com/rubyvanrooyen/basicEconomicDataAnalysis/blob/master/output/Column_Access_to_Electricity.png)
or  
`python quicklook.py --colidx 8 -o data/SDE_DATA_*.csv`
![](https://github.com/rubyvanrooyen/basicEconomicDataAnalysis/blob/master/output/Column_Employment_to_Population_Ratio.png)

  * Save output graphs to PNG image (300 dpi)  
`python quicklook.py --colidx 6 -o SDE_STATS_CS.csv`  
or  
`python quicklook.py --colidx 8 -o SDE_DATA_*.csv`  
Output the image to the current working directory using default naming convension: `Column_<Variable_Name>.PNG`


## Simple correlation evaluation between columns
 - Show column names containing variables  
`python quicklook.py --columns SDE_STATS_CS.csv`
 - Plot two variables against each other for visual inspection  
`python quicklook.py --xcol 13 --ycol 8 -v SDE_STATS_CS.csv`  
or  
`python quicklook.py --xcol 13 --ycol 8 -v SDE_DATA_*.csv`
 - Save output graphs to PNG image (300 dpi)  
`python quicklook.py --xcol 13 --ycol 8 -o SDE_STATS_CS.csv`
![](https://github.com/rubyvanrooyen/basicEconomicDataAnalysis/blob/master/output/Youth_Unemployment_vs_Employment_to_Population_Ratio.png)
`python quicklook.py --xcol 13 --ycol 11 -o SDE_DATA_*.csv`
![](https://github.com/rubyvanrooyen/basicEconomicDataAnalysis/blob/master/output/Youth_Unemployment_vs_Population_Growth.png)

## Sorting order for indicators
 - Show indicators and note the index number  
`python quicklook.py --indicators SDE_STATS_CS.csv`
 - List index numbers in the order you want the indicators  
`python quicklook.py -s 0,1,2 --table SDE_STATS_CS.csv`
 - Default sort is _['Region', 'Sub Region', 'Country']_  
`python quicklook.py -s 1,2,0 --table SDE_STATS_CS.csv`

## Visualising data
### Regional plots
 - Show available regions  
`python quicklook.py --regions SDE_STATS_CS.csv`
 - Display data from a selected region  
`python quicklook.py --region 'East Asia and Pacific' --table SDE_STATS_CS.csv`
 - Plot data from a selected region  
`python quicklook.py --region 'East Asia and Pacific' -v SDE_STATS_CS.csv`  
or  
`python quicklook.py --region 'East Asia and Pacific' -v SDE_DATA_*.csv`
 - Save output graphs to PNG image (300 dpi)  
`python quicklook.py --region 'East Asia and Pacific' -o SDE_STATS_CS.csv`
![](https://github.com/rubyvanrooyen/basicEconomicDataAnalysis/blob/master/output/Region_East_Asia_and_Pacific_Variable_Employment_to_Population_Ratio.png)

### User defined regions
 - African Space Nations: Algeria, Angola, Egypt, Kenya, Morocco, Nigeria, South Africa, Tunisia  
`python quicklook.py --region 'African Space Nations' --table SDE_STATS_CS.csv`
 - SKA Africa: Botswana, Ghana, Kenya, Madagascar, Mauritius, Mozambique, Namibia, South Africa, Zambia  
`python quicklook.py --region 'SKA Africa' -v SDE_STATS_CS.csv`  
or  
`python quicklook.py --region 'SKA Africa' -o SDE_DATA_*.csv`
![](https://github.com/rubyvanrooyen/basicEconomicDataAnalysis/blob/master/output/Region_SKA_Africa_Variable_Corruption_Perceptions_Index.png)
 - SKA Organisation: Australia, Canada, China, India, Italy, Netherlands, New Zealand, South Africa, Sweden, United Kingdom  
`python quicklook.py --region 'SKA Organisation' -v SDE_DATA_*.csv`

### Subregional plots
 - Show available subregions  
`python quicklook.py --subregions SDE_STATS_CS.csv`
 - Display data from a selected subregion  
`python quicklook.py --subregion 'Pacific' --table SDE_STATS_CS.csv`
 - Plot data from a selected subregion  
`python quicklook.py --subregion 'Pacific' -v SDE_STATS_CS.csv`  
or  
`python quicklook.py --subregion 'Pacific' -v SDE_DATA_*.csv`
 - Save output graphs to PNG image (300 dpi)  
`python quicklook.py --subregion 'Pacific' -o SDE_STATS_CS.csv`

### All data plots
 - Display data over all regions and subregions  
`python quicklook.py -v SDE_STATS_CS.csv`
 - Save output graphs to PNG image (300 dpi)  
`python quicklook.py -o SDE_STATS_CS.csv`
![](https://github.com/rubyvanrooyen/basicEconomicDataAnalysis/blob/master/output/Variable_Youth_Unemployment.png)
