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

[Visualisation tools](https://github.com/rubyvanrooyen/basicEconomicDataAnalysis/wiki/Visualisation)
```
Typical usage  
python quicklook.py [options] <filename0.csv> <filename1.csv> ...  
or  
python quicklook.py [options] <*.csv>  
where * is the standard wildcard character that will list all CSV files available
```
