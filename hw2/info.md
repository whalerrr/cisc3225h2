
skip to main content
2026 SP [1] CISC. 3225 MW11 [16090] Data Tools and Algorithms [Lecture] [Brooklyn College]
Update alerts - You have new alerts
Course Home
Announcements
Content
Discussions
Grades
Classlist
Groups
Assignments
Assignment #2 (AQI Analysis)
Assignment #2 (AQI Analysis)
Instructions
	

You work for a city that tracks daily air quality index (AQI) readings across neighborhoods.

The city monitors air quality (AQI) daily across 28 neighborhoods.

AQI scale:

    0–50: Good

    51–100: Moderate

    101+: Unhealthy

ALL PRINT STATEMENTS SHOULD INCLUDE SOME IDENTIFYING INFO.

Part I - Generate the Data

    Use NumPy to generate 28 AQI readings from a normal distribution width:
        mean = 75
        standard deviation = 20
    Convert the values to integers.
    Print the full array.

Part II - Basic Summary

Compute and print:

    Mean AQI
    Maximum AQI
    Minimum AQI
    The number of neighborhoods with AQI  >= 100
    The number of neighborhoods with AQI < 50

Part III - Identify High-Risk Areas

    Create a Boolean mask for neighborhoods with AQI>=100.
    Print the mask.
    Use the mask to print only those AQI values.
    Print how many neighborhoods fall into the "Unhealthy" category.

Part IV - Targeted Intervention

The city installs air filtration systems in neighborhoods at indices: [ 2,7,14,21]

    Reduce AQI in those neighborhoods by 15.
    Print the updated AQI values.
    Recompute the mean AQI.

Did the intervention significantly change the city-wide average?
Why might local improvements not strongly affect global averages?

Part V - Ranking Severity (EXTRA CREDIT IF SUBMITTED BY DUE DATE, OTHERWISE, YOU MAY SKIP)

    Sort the AQI values in ascending order.
    Print:
        The 5 lowest AQI readings (in ascending order).
        The 5 highest AQI readings (in descending order).

Is ranking neighborhoods by AQI useful?
Is it always fair to focus only on the worst 5?
What information is lost when we sort?

Part VI - Outlier Scenario

Set one neighborhood's AQI value to 250 (an extreme pollution event).

    Recompute the mean.

How sensitive is the mean to extreme values?
Should a single outlier influence city-wide policy?

Submit:

    Python file.
    Output (screenshot is OK).
    Written responses in file or comments.
    All relevant AI chats.

	
Due on Mar 2, 2026 11:59 PM
Available until May 20, 2026 11:59 PM. Access restricted after availability ends.
Submit Assignment
Files to submit
	
(0) file(s) to submit

After uploading, you must click Submit to complete the submission.
	
	
Comments
	
