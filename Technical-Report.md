## Technical Report
### US Hate-Crime Reportings <br/>
Code name: Operation_awareness <br>
Team member: Hanzhang Hu, Nyamsuren Delger <br>

Info-201: Technical Foundations of Informatics<br>
The Information School<br>
University of Washington<br>
Autumn 2019<br>

### 1.0 Introduction
&emsp;&emsp;**1.1 *Problem situation.*** 
>Hate crimes are an ongoing concern in the United States, as thousands are being targeted and attacked based on their race, gender, sexuality or religion. Individuals who are directly impacted by this fall under minority groups such as people of color, LGBTQ+, etc. With the climate in the United States, reasons for hate crimes occurring stem from one’s personal prejudice and hatred for another individual that are a member of these groups. In the United States, the number and types of hate crime are collected by the FBI to help inform law enforcement and the general population.  
  
&emsp;&emsp;**1.2 *What is the problem?***  
> Crime statistics are important to see where more or fewer resources may be needed and to understand what is happening in our communities. Keeping track of specific types of crime, like bias-motivated crimes, is especially important to this understanding of not just our communities, but also our country as a whole. <br/>  

&emsp;&emsp;**1.3 *Why does it matter?***  
>Hate crime is characterized by violent actions that are bias-motivated including but not limited to one’s race, gender, sexual orientation, political belief, disability, or religion (FBI). The impact of hate-crime on victims and the victim’s family is devastating. It disrupts their psychological well-being and creates distress, also sends a message that these people are unwelcome and unsafe in the community (Noelle, 2002).  
  
&emsp;&emsp;**1.4 *How will it be addressed?***  
>With our project, we hope to use our data visualizations and statistics we collected to highlight the average hate crime rate in each state with their possible underlying reasons. Using our visualizations, we can pinpoint what type or category of hate crime is happening the most in Seattle area. Also which city/region in Seattle has the highest hate crime rate? 

### 2.0 Research questions
>1) Examine if there is correlation between average crime rate and Trump voters, average crime rate and average income by each state? 
>2) Find data for different types of hate crimes happened in Seattle for each month in 2018. And find which type of hate crimes had the highest frequency. 

### 3.0 The data sets
| # | hate_crimes.csv | hate_crimes_Seattle.csv | 
| --- | --- | --- |
| 1 | https://data.fivethirtyeight.com/ Unfortunately the creators of this data set did not explain the reason doing it. But it was found that low median income was related to higher hate crime rate. This person collected the data from the FBI, Kaiser Family Foundation, Census Bureau, and United States Election Projects | [Monthly hate crime data in Seattle](https://www.seattle.gov/police/information-and-data/bias-crime-unit/bias-crime-dashboard) Seattle Police Department created this data set. |
| 2 | To find the relation between low median income and average hate crime rate. | This data is provided to the Federal Bureau of Investigation, which maintains bias crime statistics, and is shared with the Mayor's Office and the Seattle City Council. |
| 3 | It is on github | From the website of Seattle Police department, which is a sub-page of Seattle government's website |
| 4 | Fifty state names. | Specific bias type for each hate crime in Seattle, 2018. |
| 5 | Each observation have variables like median household income, Trump voters rate, average crime rate, high school graduation rate, etc., | Type, date, number of incidents, location, etc. |
| 6 | I could not obtain the information about it | The data set used in my project is a sub-set of a large data set. The sub data set is the data of hate crimes in Seattle that happened in 2018, and the whole data set is the data of hate crimes in Seattle that happened from 2012 to the current month of 2019.  |
| 7 | I could not obtain the information about it | People who had been in a hate crime. The type of the hate crimes happened on them were recorded.|

### 4.0 Information Visualizations  
We used a bar chart to see which type of category had the highest rate in which month. You can choose a month from the dropbox and the bar graph reacts accordingly.

### 5.0 Technical description of Shiny application 
1) The data sets were loaded using _read.csv_ function. 
2) The following libraries were used for P2 _ggplot2_, _shiny_, _leaflet_ and _dplyr_.
3) We have our app.R under the repo, and all the datasets in a file called 'data'.
4) hate_crimes_Seattle.csv file was used to look at the rate of different categories of bias-motivated crimes in different month in Seattle, 2018. Using the hate_crimes.csv file, we wanted to know if hate crime rate in each state is related to how many percent voted for the President Trump? Also, we would like to see whether the average amount of income is related to average hate crime. 

### 6.0 Conclusion
1)  The strength is we were lucky to work on the data would answer our questions. The sources of the datasets are credible is also one of the strengths for us. 
2) It was actually shocking that Seattle was one of the city that has the highest hate crime rate. 
3) If there is datasets about programs that has been done to reduce average hate crime. It would be essential to evaluate the effectiveness of the works. If found to have positive influence then implement the programs in different locations where the highest rate of crime is occurring. 

#### Acknowledgements 
We want to thank every TA especially our TA Andrey and Professor Hendry for helping us. Supporting us when two of our members dropped the class.

#### References
[1] FiveThirtyEight. https://github.com/fivethirtyeight/data/tree/master/hate-crimes <br>
[2] Carmen Best. "Bias/Hate Crime Data" Seattle Police Department, 2018. http://www.seattle.gov/police/information-and-data/bias-crime-unit/bias-crime-dashboard

#### Appendix 1: Data Dictionary

| Variable name | Description | Data type | Measurement type |
| --- | --- | --- | --- |
| `state` | The names of the fifty states | Categorical | US |
| `average_hatecrimes_per_100K_fbi` | Average of hate crime from 2010 to 2015 | Continuous | Economics or Survey Research |
| `share_voters_voted_trump` | The percentage of voters voted for Trump in each state | Discrete | Economics |
| `median_household_income` | The median of average income in each state | Numeric | Economics or Survey Research |
|||||
#### Appendix 2: Reflections
`Nyamsuren Delger` - I personally found that finding the right datasets was challenging but the hardest part was to answer our questions based on the datasets we had found. Depending on the data we have, the questions changed in order to get more meaningful or interesting highlights. I had to change the data two times. Finally I managed to find the original data found by Suad. I did write the codes for scatterplots however there has been an error. I have it will up running before our final deliverable. Finally, we need to figure out whether to use terminal or github website in order to push our codes and datasets without any conflicts. R is very powerful program but it can be challenging. <br/>

`Hanzhang Hu` - I worked on the data set of hate crimes in Seattle. I'm satisfied that I made an interactive bar chart to show the types of hate crimes in each month of 2018, and I also made a text to state the whole number of incidents that happened in 2018 and each month. What frustrating me is that I could not use the ggplot() really well. I had problems with creating the bar chart, and I wish I could make the bar chart more detailed in the final project. I found that the hate crimes about the race had the highest frequency in the whole year and each month. In the future,  I'm going to work on the locations of each hate crime incident and find which location has the highest frequency for hate crimes. This project really let me think the R is related with real data set, and each data set has its won meaning. When I use R to process the data set, I really want to find out some results related to my questions, and I also think about how can I use the data sets to find useful results in reality. 

#### Appendix 3: Use of Envisioning Cards


