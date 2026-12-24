# [Remove the filter context using the CALCULATE function in a measure](https://www.wiseowl.co.uk/power-bi/exercises/dax/filtering/4415/)
This exercise is provided to allow potential course delegates to choose the correct Wise Owl Microsoft training course, and may not be reproduced in whole or in part in any format without the prior written consent of Wise Owl.

Before you can do this exercise, you'll need to download and unzip this file .
Open the Power BI file in the above folder.  It shows the following matrix:

Sales matrix
Sales by environment and centre type

Your task is to use the CALCULATE function in an expression to return the following measure:

(Total sales) / (Total sales, but with the Environment constraint removed)
With this in mind, create a new measure in the All measures table called All environment contribution, and change your matrix to display this:

Environment contributions
Reassuringly, your environmental contributions should sum to 100% for each row.

Create and display another measure called Grand total contribution which shows the ratio of sales to sales for all environments and all centre types:

Grand total matrix
Again reassuringly your grand total should be 100%.

You need to use the ALL function twice, to remove the environment constraint and the centre type constraint.

Save this file as No constraints, then close it down.
