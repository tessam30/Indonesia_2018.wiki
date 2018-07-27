### How to Join District Information to Admin2 Shapefile

This tutorial shows the steps for joining portfolio data to the BPS_Admin2Boundary_2013.shp. You will need the following datasets to complete the join.
1. IND_investements_dist
2. BPS_Admin2Boundary_2013.shp

__Data Connection in Tableau__
Open Tableau and and connect to the Ind_investments_dist data. This dataset contains portfolio data by fiscal year and implementing mechanism. It has been reshaped so that each row represents a ```IM``` + ```district``` + ```fiscal year```. One the data are loaded, click on the the ```#``` sign on in the ```Kabkot Id``` variable. Change the data type to a string. This is necessary because the matching field in the shapefile reads in as a string.  
![Coerce to string](https://user-images.githubusercontent.com/5873344/43321268-4f063f1c-9179-11e8-91d3-8589d929bf03.png)

Once this step is completed, add the ```BPS_Admin2Boundary_2013.shp``` to the data connection pane. Tableau should automatically detect the common join field (```Kabkot ID``` <--> ```KABKOT ID```). Make sure the Left join option is specified.

![Left Join](https://user-images.githubusercontent.com/5873344/43321762-e75ff536-917a-11e8-9064-5c73600de610.png) 

To verify the connection, open a new sheet in Tableau and verify that the ```Number of Records``` == 1,957. 

_One should be able to connect the ```IND_investements_all.csv``` directly to a shapefile without the extra step of coercing the ```KABKOT Id``` variable to a string.
