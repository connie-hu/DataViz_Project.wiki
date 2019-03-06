
### 1 Get Yelp API Key
Yelp requires a API key for use of the endpoints which are free but they are limited to 1,000 requests a day.  All that is required is an email address.  Log into Yelp and in the developer section, create an application. Copy the API key, the Client ID is not used.

https://www.yelp.com/developers/v3/manage_app

![Yelp Developer](https://github.com/connie-hu/DataViz_Project/blob/master/Scott/Images/YelpAPI.png)

### 2 Get Latest for Master
There are two Jupyter Notebooks added to the Master Branch; Scott\YelpDataColleection.ipynb and Scott\Test_SampleZipCode.ipynb. Bring this items to your local computer.

`git checkout Master`  
`git pull git st`

### 3 Create secrets.py
In the Scott folder, create a new file named secrets.py.  The file is to contain a single variable, "yelpKey" with the API key from the Yelp developer website.

![Secrets](https://github.com/connie-hu/DataViz_Project/blob/master/Scott/Images/secrets_py.png)

### 4 Install barnum
If not already done so, install the "Barnum" Python library.  This is done on the BASH command line with "pip install barnum".

https://pypi.org/project/barnum/


### 5 Create Random List of Zipcodes
The Scott\Test_SampleZipCode.ipynb is a copy of the ZipCodesFinal.ipynb that has been updated to export the random zip codes to disk.

  5.1 Open Test_SampleZipCode in Jupyter Notebook.  
  5.2 Update the userName variable with your own; line 22.
 
![Zipcode](https://github.com/connie-hu/DataViz_Project/blob/master/Scott/Images/Test_SampleZipCode.png)
  
  5.3 Change the number of zipcodes if needed; right now it is 50 and that only takes less than a minute.
  5.4 Run the notebook.  The DataFrame is exported into the ScottData\Output folder.  

### 6 Collect Yelp Data from API
The Scott\YelpDataCollection.ipnb contains the Python code to download the zip code data from the Yelp API and it places the data in the Scott\Output folder.

  6.1 Edit the name of the file that contains the name of the zip codes.  This is cell with the heading of "#-- Collect data, multiple datasets".  Change the userName variable to your name; it is on line 4.
  
![UserName](https://github.com/connie-hu/DataViz_Project/blob/master/Scott/Images/YelpDataCollection.png)
  
  6.2 Run the different cells within the notebook starting at the top. The majority of these cells are functions that must be initialized before you call them otherwise there will be a runtime error.  When you get to the "Collect Data, Multiple Datasets" cell, that is when the processing is actual done.  

During the processing, there are messages on the progress.  50 zip codes took less than a minute as most zip codes reported with no businesses.  
  
![Processing](https://github.com/connie-hu/DataViz_Project/blob/master/Scott/Images/YelpDataCollection_Processing.png)

### 7 Merge Datasets
In class we can figure out how to merge the data together.











