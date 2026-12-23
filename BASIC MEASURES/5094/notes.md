# [Create basic DAX measures to calculate statistics about music tours.](https://www.wiseowl.co.uk/power-bi/exercises/dax/basic-measures/5094/)
This exercise is provided to allow potential course delegates to choose the correct Wise Owl Microsoft training course, and may not be reproduced in whole or in part in any format without the prior written consent of Wise Owl.

Before you can do this exercise, you'll need to download and unzip this file .
Open the Music Tours - Basic Measures.pbix file in the folder shown above. You should see a slicer, card and table visual. The card is populated with a measure which counts the rows of the Album table.

Slicer and card visuals in Power BI Desktop
You can use the slicer to filter the card and table.

Add the following measures to the Music Measures table:

Measure name

What it should do

Count Track

Count the rows of the Track table.

Avg Album Tracks

Divide Count Track by Count Album.

Add the Count Track measure to the card and table visuals, and the Avg Album Tracks measure to the card only.

Visuals and measures in Power BI Desktop
Your report should now resemble this.

Add a measure which calculates the total track length in seconds. To do this, you'll need to calculate the sum of an expression which multiplies the Track mins field by 60 and adds the Track secs field to it.

Add another measure which divides the total track length in seconds by the Count Track measure.

Add these new measures to the card and table visuals.

A card and table visual in Power BI Desktop.
Feel free to give your measures different names to the ones shown here.

Create a new measure which adds the sum of the US sales (m) field in the Album table to the sum of the same field in the Track table. Display this measure in the card and table visuals.

Power BI Desktop card and table visuals displaying DAX measures.
The final visuals should look something like this.

Save and close this file.

