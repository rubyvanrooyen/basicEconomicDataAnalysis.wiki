# View data
 - Display all data from file neatly  
`python quicklook.py -f data/ESF_DATA_ORIG.csv --table`
 - Display indicators and variable  
`python quicklook.py -f data/ESF_DATA_ORIG.csv --indicators --columns`

# Display selected variable for quick data investigation
 - Show column names containing variables  
`python quicklook.py -f data/ESF_DATA_ORIG.csv --columns`
 - Plot variable for visual inspection  
`python quicklook.py -f data/ESF_DATA_ORIG.csv --colidx 4 -v`
 - Safe plot of variable to png  
`python quicklook.py -f data/ESF_DATA_ORIG.csv --colidx 4 -o`
<Column_Access_to_Electricity.png>

# Sorting order for indicators
 - Show indicators and note the index number  
`python quicklook.py -f data/ESF_DATA_ORIG.csv --indicators`
 - List index numbers in the order you want the indicators  
`python quicklook.py -f data/ESF_DATA_ORIG.csv -s 0,1,2 --table`
 - Default sort is _['Region', 'Sub Region', 'Country']_  
`python quicklook.py -f data/ESF_DATA_ORIG.csv -s 1,2,0 --table`

# Visualising data
## Regional plots
 - Show available regions  
`python quicklook.py -f data/ESF_DATA_ORIG.csv --regions`
 - Display data from a selected region  
`python quicklook.py -f data/ESF_DATA_ORIG.csv --region 'East Asia and Pacific' --table`
 - Plot data from a selected region  
`python quicklook.py -f data/ESF_DATA_ORIG.csv --region 'East Asia and Pacific' -v`
 - Save output graphs to PNG image (300 dpi)  
`python quicklook.py -f data/ESF_DATA_ORIG.csv --region 'East Asia and Pacific' -o`

## Subregional plots
 - Show available subregions  
`python quicklook.py -f data/ESF_DATA_ORIG.csv --subregions`
 - Display data from a selected subregion  
`python quicklook.py -f data/ESF_DATA_ORIG.csv --subregion 'Pacific' --table`
 - Plot data from a selected subregion  
`python quicklook.py -f data/ESF_DATA_ORIG.csv --subregion 'Pacific' -v`
 - Save output graphs to PNG image (300 dpi)  
`python quicklook.py -f data/ESF_DATA_ORIG.csv --subregion 'Pacific' -o`

## All data plots
 - Display data over all regions and subregions  
`python quicklook.py -f data/ESF_DATA_ORIG.csv -v`
 - Save output graphs to PNG image (300 dpi)  
`python quicklook.py -f data/ESF_DATA_ORIG.csv -o`


