# View data
 - Display all data from file neatly  
`python quicklook.py --table SDE_STATS_CS.csv`
 - Display indicators and variable  
`python quicklook.py --indicators --columns SDE_STATS_CS.csv`

# Display selected variable for quick data investigation
 - Show column names containing variables  
`python quicklook.py --columns SDE_STATS_CS.csv`
 - Plot variable for visual inspection  
`python quicklook.py --colidx 6 -v SDE_STATS_CS.csv`  
or  
`python quicklook.py --colidx 8 -v SDE_DATA_*`
 - Save output graphs to PNG image (300 dpi)  
`python quicklook.py --colidx 6 -o SDE_STATS_CS.csv`
![](https://github.com/rubyvanrooyen/basicEconomicDataAnalysis/blob/master/output/Column_Access_to_Electricity.png)
`python quicklook.py --colidx 8 -o SDE_DATA_*.csv`
![](https://github.com/rubyvanrooyen/basicEconomicDataAnalysis/blob/master/output/Column_Employment_to_Population_Ratio.png)


# Simple correlation evaluation between columns
 - Select columns from list  
`python quicklook.py --columns SDE_STATS_CS.csv`
 - Plot two variables against each other for visual inspection  
`python quicklook.py --xcol 13 --ycol 8 -v SDE_STATS_CS.csv`  
or  
`python quicklook.py --xcol 13 --ycol 8 -v tmp/SDE_DATA_*.csv`
 - Save output graphs to PNG image (300 dpi)  
`python quicklook.py --xcol 13 --ycol 8 -o SDE_STATS_CS.csv`
![](https://github.com/rubyvanrooyen/basicEconomicDataAnalysis/blob/master/output/Youth_Unemployment_vs_Employment_to_Population_Ratio.png)
`python quicklook.py --xcol 13 --ycol 11 -o tmp/SDE_DATA_*.csv`
![](https://github.com/rubyvanrooyen/basicEconomicDataAnalysis/blob/master/output/Youth_Unemployment_vs_Population_Growth.png)

# Sorting order for indicators
 - Show indicators and note the index number  
`python quicklook.py -f SDE_STATS_CS.csv --indicators`
 - List index numbers in the order you want the indicators  
`python quicklook.py -f SDE_STATS_CS.csv -s 0,1,2 --table`
 - Default sort is _['Region', 'Sub Region', 'Country']_  
`python quicklook.py -f SDE_STATS_CS.csv -s 1,2,0 --table`

# Visualising data
## Regional plots
 - Show available regions  
`python quicklook.py -f SDE_STATS_CS.csv --regions`
 - Display data from a selected region  
`python quicklook.py -f SDE_STATS_CS.csv --region 'East Asia and Pacific' --table`
 - Plot data from a selected region  
`python quicklook.py -f SDE_STATS_CS.csv --region 'East Asia and Pacific' -v`
 - Save output graphs to PNG image (300 dpi)  
`python quicklook.py -f SDE_STATS_CS.csv --region 'East Asia and Pacific' -o`
![](https://github.com/rubyvanrooyen/basicEconomicDataAnalysis/blob/master/output/Region_East_Asia_and_Pacific_Variable_Employment_to_Population_Ratio.png)

## User defined regions
 - African Space Nations: Algeria, Angola, Egypt, Kenya, Morocco, Nigeria, South Africa, Tunisia  
`python quicklook.py -f SDE_STATS_CS.csv --region 'African Space Nations' --table`
 - SKA Africa: Botswana, Ghana, Kenya, Madagascar, Mauritius, Mozambique, Namibia, South Africa, Zambia  
`python quicklook.py -f SDE_STATS_CS.csv --region 'SKA Africa' -v`
 - SKA Organisation: Australia, Canada, China, India, Italy, Netherlands, New Zealand, South Africa, Sweden, United Kingdom  
`python quicklook.py -f SDE_STATS_CS.csv --region 'SKA Organisation' -v`

## Subregional plots
 - Show available subregions  
`python quicklook.py -f SDE_STATS_CS.csv --subregions`
 - Display data from a selected subregion  
`python quicklook.py -f SDE_STATS_CS.csv --subregion 'Pacific' --table`
 - Plot data from a selected subregion  
`python quicklook.py -f SDE_STATS_CS.csv --subregion 'Pacific' -v`
 - Save output graphs to PNG image (300 dpi)  
`python quicklook.py -f SDE_STATS_CS.csv --subregion 'Pacific' -o`

## All data plots
 - Display data over all regions and subregions  
`python quicklook.py -f SDE_STATS_CS.csv -v`
 - Save output graphs to PNG image (300 dpi)  
`python quicklook.py -f SDE_STATS_CS.csv -o`
![](https://github.com/rubyvanrooyen/basicEconomicDataAnalysis/blob/master/output/Variable_Youth_Unemployment.png)
