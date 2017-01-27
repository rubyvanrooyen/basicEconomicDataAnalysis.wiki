# View data
 - Display all data from file neatly  
`python quicklook.py -f SDE_SATS_DATA_RvR_CS.csv --table`
 - Display indicators and variable  
`python quicklook.py -f SDE_SATS_DATA_RvR_CS.csv --indicators --columns`

# Display selected variable for quick data investigation
 - Show column names containing variables  
`python quicklook.py -f SDE_SATS_DATA_RvR_CS.csv --columns`
 - Plot variable for visual inspection  
`python quicklook.py -f SDE_SATS_DATA_RvR_CS.csv --colidx 4 -v`
 - Save output graphs to PNG image (300 dpi)  
`python quicklook.py -f SDE_SATS_DATA_RvR_CS.csv --colidx 4 -o`
![](https://github.com/rubyvanrooyen/basicEconomicDataAnalysis/blob/master/output/Column_Access_to_Electricity.png)

# Simple correlation evaluation between columns
 - Select columns from list  
`python quicklook.py -f SDE_SATS_DATA_RvR_CS.csv --column`
 - Plot two variables against each other for visual inspection  
`python quicklook.py -f SDE_SATS_DATA_RvR_CS.csv --xcol 11 --ycol 6 -v`
 - Save output graphs to PNG image (300 dpi)  
`python quicklook.py -f SDE_SATS_DATA_RvR_CS.csv --xcol 11 --ycol 6 -o`
![](https://github.com/rubyvanrooyen/basicEconomicDataAnalysis/blob/master/output/Youth_Unemployment_vs_Employment_to_Population_Ratio.png)

# Sorting order for indicators
 - Show indicators and note the index number  
`python quicklook.py -f SDE_SATS_DATA_RvR_CS.csv --indicators`
 - List index numbers in the order you want the indicators  
`python quicklook.py -f SDE_SATS_DATA_RvR_CS.csv -s 0,1,2 --table`
 - Default sort is _['Region', 'Sub Region', 'Country']_  
`python quicklook.py -f SDE_SATS_DATA_RvR_CS.csv -s 1,2,0 --table`

# Visualising data
## Regional plots
 - Show available regions  
`python quicklook.py -f SDE_SATS_DATA_RvR_CS.csv --regions`
 - Display data from a selected region  
`python quicklook.py -f SDE_SATS_DATA_RvR_CS.csv --region 'East Asia and Pacific' --table`
 - Plot data from a selected region  
`python quicklook.py -f SDE_SATS_DATA_RvR_CS.csv --region 'East Asia and Pacific' -v`
 - Save output graphs to PNG image (300 dpi)  
`python quicklook.py -f SDE_SATS_DATA_RvR_CS.csv --region 'East Asia and Pacific' -o`
![](https://github.com/rubyvanrooyen/basicEconomicDataAnalysis/blob/master/output/Region_East_Asia_and_Pacific_Variable_Employment_to_Population_Ratio.png)

## Subregional plots
 - Show available subregions  
`python quicklook.py -f SDE_SATS_DATA_RvR_CS.csv --subregions`
 - Display data from a selected subregion  
`python quicklook.py -f SDE_SATS_DATA_RvR_CS.csv --subregion 'Pacific' --table`
 - Plot data from a selected subregion  
`python quicklook.py -f SDE_SATS_DATA_RvR_CS.csv --subregion 'Pacific' -v`
 - Save output graphs to PNG image (300 dpi)  
`python quicklook.py -f SDE_SATS_DATA_RvR_CS.csv --subregion 'Pacific' -o`

## All data plots
 - Display data over all regions and subregions  
`python quicklook.py -f SDE_SATS_DATA_RvR_CS.csv -v`
 - Save output graphs to PNG image (300 dpi)  
`python quicklook.py -f SDE_SATS_DATA_RvR_CS.csv -o`
![](https://github.com/rubyvanrooyen/basicEconomicDataAnalysis/blob/master/output/Variable_Youth_Unemployment.png)
