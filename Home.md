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
 - safe plot of variable to png  
`python quicklook.py -f data/ESF_DATA_ORIG.csv --colidx 4 -o`
<Column_Access_to_Electricity.png>

...data (changing/sorting)
changing the sort order of indicators
 - show indicators and note the index number
python quicklook.py -f data/ESF_DATA_ORIG.csv --indicators
 - list index numbers in the order you want it sort
python quicklook.py -f data/ESF_DATA_ORIG.csv -s 0,1,2 --table
 - default sort is ['Region', 'Sub Region', 'Country']
python quicklook.py -f data/ESF_DATA_ORIG.csv -s 1,2,0 --table

Visualising data
 - Show available regions
python quicklook.py -f data/ESF_DATA_ORIG.csv --regions
 - display data from a selected region
python quicklook.py -f data/ESF_DATA_ORIG.csv --region 'East Asia and Pacific' --table
 - display output graphs
python quicklook.py -f data/ESF_DATA_ORIG.csv --region 'East Asia and Pacific' -v
 - save output graphs to PNG image (300 dpi)
python quicklook.py -f data/ESF_DATA_ORIG.csv --region 'East Asia and Pacific' -o

display data from a selected subregion
python quicklook.py -f data/ESF_DATA_ORIG.csv --subregions
python quicklook.py -f data/ESF_DATA_ORIG.csv --subregion 'Pacific' --table
python quicklook.py -f data/ESF_DATA_ORIG.csv --subregion 'Pacific' -v

display data over all regions and subregions
python quicklook.py -f data/ESF_DATA_ORIG.csv -v
python quicklook.py -f data/ESF_DATA_ORIG.csv -o


