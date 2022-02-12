2018-2021 Supply Chain Impact on Project Deployments
Google Data Analysis Certification Capstone Project

Ken Muckey
02.11.2022




INTRODUCTION
This is the capstone documentation for the Google Data Analysis Certification Capstone Project - “Track 2: choosing your own questions and dataset”.

HYPOTHESIS
The supply chain issues brought about by the COVID pandemic have been the lead contributor to deployed installations in standard projects at my workplace. 
STAKEHOLDERS
All project team members for timeline updates.
Procurement teams.
Sales team members to set expectations. 
DATA OVERVIEW
Four datasets were selected.  
2018 project
2019a and 2019b projects
2021 project
Each were from rollout schedules
DATA
Dataset
Format
Data columns
2018 project
XLMS
Model, Order date, install date
2019a and 2019b projects
XLMS
Model, Order date, install date
2022 project
XLMS
Model, Order date, install date

DATA PREPARATION
The data came from separate projects from separate project managers.  Cleaning required as well as standardization of column headers. Steps below. The data is stored within the R cloud and is direct from the organization. 
Before upload, strip sensitive data via a spreadsheet application (delete all unnecessary columns).

DATA PROCESS
The Data Analysis was performed within R studio as that is where the course content work was performed.  Google Sheets was also used for preparation. Data integrity was ensured by checking output (via head function) after each processing step.
Import XLMS as dataframe
Filter NA values
Convert data formats (mainly Char to Date)
Standardize column names where applicable
ANALYSIS
Distribution of order-to-install appears to be similar among all years.

After finding the mean for each year, we see the obvious difference.

SUMMARY
In 2022, the time between ordering equipment and installing within a project more than doubled on average. This was what our teams assumed 
