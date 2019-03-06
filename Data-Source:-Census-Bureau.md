# Overview

The CensusData.ipynb contains queries to the US Census Bureau API.  Specifically, the data was taken from the  American Community Survey 1-Year Supplemental Data (2016) in order to examine the income levels for every zip code in the US.  Information about the API provided by the Census Bureau can be found at ([https://www.census.gov/developers/](https://www.census.gov/developers/)).

In order to examine the wealth of a particular zip code the percentage of households that have income of $200,000 or more was calculated from the data and stored in the dataframe.  

# Schema
The income.csv file has the following attributes:
* ZipCode: Location of the business
* Households: number of individual households
* Median Family Income
* Percentage of Households with income in excess of $200,000