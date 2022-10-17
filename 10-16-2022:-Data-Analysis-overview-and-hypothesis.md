# Project 1. Evolution of databases creations and discontinuations

## Research Aim : 
Understand the evolution from 1995 to 2022 of databases creations and discontinuations.

## Research questions: 

1. What is the evolution over time of the number of new databases published each year?

**Hypothesis** :  The amount of databases published each year is expected to show an increase in publications. 

**Methods** : 
-Look at how much federal funding for genome research grants have increased or decreased per year. 
-This will be done by tracking the frequency of NIH (national human genome research institute) grants and funding per year 


**Potential visualizations**: Comparing frequency of grants given per year to the number of databases created and discontinued. 
Essentially two graphs attempting to show correlation between funding and database creation/discontinuation:
Graph 1: 3 variables 
DB created vs Time 
DB discontinued vs Time 

Graph 2: Frequency of public funding per year in genome research 


2. What is the evolution over time of the number of databases discontinued each year?

**Hypothesis** : The number of databases discontinued each year has decreased because of increased frequency of lack of value 

**Methods** :  Gather data showing rate of citations per database 

**Potential visualizations**: 
Graph showing number discontinued databases that were not cited per year 

3. NAR requires published databases to be maintained for at least 5 years after publication. For databases that are currently discontinued, how long were these databases were available ?

**Hypothesis** :  the number databases maintained expected to last 5 years did not meet that threshold because of maintenance costs

**Methods** : Research increase of costs per maintaining a domain or hosting site.

**Potential visualizations**: Costs increasing or decreasing per year compared to number of databases discontinued per year.

## Dataset description:

2282 entries (1 entry per database). Excluded the Databases never online and the Databases never archived in Wayback Machine.

## Variables included:
- db_id : Unique identifier for the database in JL_DB dataset
- resource_name : Name of the database
- first_publication : Date of the first article publication of the database
- available_2022 : TRUE if the database is available online in 2022, FALSE if not
- last_accessible_year : If the database is not accessible in 2022, date of the last accessible year archived in the wayback machine


****NOTE-Because I was unable to attend the group meeting, this is entirely my own work and will soon be standardized with the rest of the groups hypothesis and other expected methods.