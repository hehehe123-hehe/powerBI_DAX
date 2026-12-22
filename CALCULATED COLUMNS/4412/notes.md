# [Use COUNTROWS and RELATEDTABLE to count the rows in different tables](https://www.wiseowl.co.uk/power-bi/exercises/dax/calculated-columns/4412/)
This exercise is provided to allow potential course delegates to choose the correct Wise Owl Microsoft training course, and may not be reproduced in whole or in part in any format without the prior written consent of Wise Owl.

Before you can do this exercise, you'll need to download and unzip this file .
Open the Power BI file in the above folder, and go to the quadrant table:

Table of quadrants
This table contains the four quadrants of England!

 
The aim of this exercise is to add 3 new columns to this table, so that you can show this visual:

Three new columns
The aim is to show for each quadrant how many regions it contains, how many towns it contains and what the ratio between the two figures is.

Start by adding two new calculated columns to this table:

Column	What it should contain
Number of regions	The number of regions in the related regions table.
Number of towns	The number of towns in the related towns table.
Use the COUNTROWS function to count how many rows there are in each related table.

Now create a third calculated column which tells you how many towns there are in each region, and use this to show a table of the quadrants in town density order:

Towns by region
Unsurprisingly, the South has the most towns in it (at least in this database).

 
Save this as Go East young woman, then close it down.
