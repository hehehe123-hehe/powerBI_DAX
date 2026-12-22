# [Use the SWITCH function to show program viewing figures in bands](https://www.wiseowl.co.uk/power-bi/exercises/dax/calculated-columns/4411/)
This exercise is provided to allow potential course delegates to choose the correct Wise Owl Microsoft training course, and may not be reproduced in whole or in part in any format without the prior written consent of Wise Owl.

Before you can do this exercise, you'll need to download and unzip this file .
Open the Power BI desktop file in the above folder to see:

GBBO data
Your task will be to divide the series into viewing figure bands.

In the underlying table, create a new column called Viewing Band which uses the SWITCH function to allocate series to different bands according to these rules:

Million viewers	Band
Up to and including 5	Niche
6 to 8	Mainstream
9 to 12	Cult
More than 12	National treasure
The syntax of the SWITCH function is usually:

=SWITCH ( TRUE(), First condition, what if it's true, ... , Last condition, what if it's true, What to do if none of the conditions was true )
Turn the report's table into a matrix and use it to count how many series there were in each band for each channel:

Viewing figures
Channel 4 aren't national treasure level yet ...

Save this file as There was only one Rahul, then close it down. 
