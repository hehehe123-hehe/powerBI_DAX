# [Show the average Brexit REMAIN votes by creating a couple of simple measures](https://www.wiseowl.co.uk/power-bi/exercises/dax/basic-measures/4092/)
This exercise is provided to allow potential course delegates to choose the correct Wise Owl Microsoft training course, and may not be reproduced in whole or in part in any format without the prior written consent of Wise Owl.

Before you can do this exercise, you'll need to download and unzip this file .
Create a new Power BI file, and load the Excel workbook from the above folder; you can go to the original Electoral Commission source data from a link here or at http://bit.ly/2IPA9JS.

Create a measure to show for any filter context the total remain vote divided by the total electorate.  Here's what this should show:

Remain votes first
The first few rows of a table showing our measure by area (note that we've formatted it as a percentage).

 
The measure should be a simple calculation of the form SUM(X) / SUM(Y).

Too easy?  Create another measure to show the total value for any filter context of the difference between the leave and remain votes, to get something like this:

Total leave surplus
Although it was only the 5th highest in the remain votes table by proportion of electorate, City of Edinburgh contributed by far the most votes to the remain cause.

 
Use the SUMX function to sum the expression X - Y over the Voting table, where X = the number of leave votes and Y = the number of remain votes.

Save this as Water under the bridge, then close down the Power BI instance you're using.
