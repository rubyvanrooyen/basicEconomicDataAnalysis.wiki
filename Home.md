
View data
Display all data from file neatly
python quicklook.py -f data/ESF_DATA_ORIG.csv --table

Display indicators and variable
python quicklook.py -f data/ESF_DATA_ORIG.csv --indicators --columns

...data (changing/sorting)
changing the sort order of indicators
 - show indicators and note the index number
> python quicklook.py -f data/ESF_DATA_ORIG.csv --indicators
 - list index numbers in the order you want it sort
> python quicklook.py -f data/ESF_DATA_ORIG.csv -s 0,1,2 --table
 - default sort is ['Region', 'Sub Region', 'Country']
> python quicklook.py -f data/ESF_DATA_ORIG.csv -s 1,2,0 --table


Visualising data
display data from a selected region
> python quicklook.py -f data/ESF_DATA_ORIG.csv --regions
> python quicklook.py -f data/ESF_DATA_ORIG.csv --region 'East Asia and Pacific' --table
> python quicklook.py -f data/ESF_DATA_ORIG.csv --region 'East Asia and Pacific' -v

display data from a selected subregion
> python quicklook.py -f data/ESF_DATA_ORIG.csv --subregions
> python quicklook.py -f data/ESF_DATA_ORIG.csv --subregion 'Pacific' --table
> python quicklook.py -f data/ESF_DATA_ORIG.csv --subregion 'Pacific' -v


display data over all regions and subregions

