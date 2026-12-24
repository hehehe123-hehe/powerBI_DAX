# [Use the ALLEXCEPT function to remove multiple filters in a DAX measure in Power BI Desktop.](https://www.wiseowl.co.uk/power-bi/exercises/dax/filtering/5137/)
This exercise is provided to allow potential course delegates to choose the correct Wise Owl Microsoft training course, and may not be reproduced in whole or in part in any format without the prior written consent of Wise Owl.

Before you can do this exercise, you'll need to download and unzip this file .
Open the Music Tours - All Except.pbix file in the folder shown above. You will find a matrix displaying a count of shows for each year, quarter and month.

A matrix visual in Power BI Desktop showing a DAX measure and date hierarchy.
The matrix has been sorted in descending order of date.

The aim is to create a measure which calculates the count of shows as a percentage of the year total. One quite long-winded way to do this would involve removing the filters applied by the Month and Quarter fields of the date hierarchy, as well as their associated sorting fields. Here's what the measure might look like:

A DAX measure removing several filters from a date hierarchy in Power BI Desktop.
It's easy to forget about the MonthNo and QuarterNo fields!

An easier approach would be to remove every filter except for the one applied by the Year field. Create a measure which uses a combination of the DIVIDE, CALCULATE and ALLEXCEPT functions to calculate the count of shows as a percentage of the year total.

A matrix visual in Power BI Desktop grouping by a date hierarchy and showing the results of a DAX measure.
The results should look something like this.

Save and close the report.

