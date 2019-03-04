### Overview
The YelpDataCollection.ipynb contains the code that queries the Yelp API to bring back those business that are within the search zipcode and satisfy the 'gluten_free' category.  The "Business Search" API is used to get the businesses (https://www.yelp.com/developers/documentation/v3/business_search)

The Yelp API only supports bring back 50 records at a time and the code uses an offset methodology to get all of the records that satisfy the query.  The API is limited to bringing back a maximum of 1,000 records.

The code is dependent upon the secrets.py that contains the API key for Yelp. The "Scott" folder contains the .gitignore file that prevents the secrets.py from being uploaded to GitHub.

The "Ouput" folder contains the .CSV of the businesses for the zip code.  This can be loaded into a Pandas dataframe. The search for 92104 returned 119 businesses (https://github.com/connie-hu/DataViz_Project/blob/ScottData/Scott/Output/YelpData_92104.csv).
 
  
### Schema
The .CSV contains the following attributes:
* ID: Unique Yelp ID for the business  
* Name: Name of the business  
* ZipCode: Location of the business  
* Latitude: coordinate of the business location  
* Longitude: coordinate of the business location  
* Price: Price level of the business. Value is one of $, $$, $$$, $$$$ and NA  
* Rating: Rating for this business (value ranges from 1, 1.5, ... 4.5, 5)  
  
### Issue: Post Filtering
When the results are return from the Yelp API call there are two checks to determine if the individual business can be used in the analysis; this is done in the "checkBusinessForUsage" function. The first check is to ensure that the business is within the search zipcode as the results may include business from other zipcodes when a large radius buffer distance is in use.  
  
The second check is to determine if the category of the business includes "gluten_free".  It was found that when this check was used, there were very few businesses. Additionally, it looked to be excluding businesses that should be included.  The check for the "gluten_free" has been removed.  Note that the API includes the "gluten_free" search term.
