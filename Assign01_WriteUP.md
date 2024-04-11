Welcome to the BIDD330_Spring2024 wiki!
Edna Burton
BIDD 330-Assignment 1
April 9, 2024


Developing Power BI Application
[Assignement01_EBurton040924_500 - Power BI](https://app.powerbi.com/groups/777f92d5-bef3-4145-92de-7ca2a66d192b/reports/e0f4caa1-0761-4c11-bfd7-57c6fd4473de/ReportSection?experience=power-bi)

 

# 

Setting up Power BI for the first time is easy yet complicated if the allotted experience working with the application is not present. It is important to ask for assistance at the onset of development if issues arise. 
However below I will attempt to explain how to build/develop a PBI analysis. 
The steps consist of creating a PBI template connecting to assigned database, 
loading appropriate tables and views if applicable, joining table, creating relationships. In addition, create any measure tables required using appropriate Dax code. When all these steps are accomplished then the design phase of the project begins. These steps will vary depending on the request.

Step 1
Open a new power BI template and create new and log into PBI using associated email address.
 

Step 2
Click SQL server.
Associate database to PBI 
 


NOTE: 
This is where things get tricky take care to verify database location and that all instances of required software are updated and pointing in the correct server location.  
 
Common errors shown below.
 ***Note Be sure to log into PBI using appropriate password
Clear previous connection by choosing options and settings clear all settings

 

After verifying and troubleshooting any errors received a pass-through window will populate add credentials username and password  

 
Step 2  
Navigator window will load to import tables or views required for the report
 below example is how BPI  should look after loading required tables and views

 



Step 3  
Click Enter data creates a new table. 
Dim Country Total Row Count = 
VAR total = CALCULATE(COUNTROWS(DimCountry))
RETURN IF( total = BLANK(),0,total)