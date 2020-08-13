# Comparison of two European Cities!!

## Introduction

### **Discussion of background:** 
Picking a city, when it comes to London and Paris is always a hard decision as both London and Paris are global cities found at the heart of two European countries. Both are Europe’s major diplomatic centres, along with being important centres for finance, commerce, sciences, fashion, arts, culture and gastronomy in their respective countries. Both London (capital of the United Kingdom) and Paris (capital of France) have a rich history and are two of the most visited and sought-after cities in Europe. London is the largest city within the UK and stands on River Thames in South East England. Paris, on the other hand, is located in the north-central part of the nation. Similar to London, the city also stands along a river, commonly known as the Seine River.

### **Business Problem:** 
The goal is to find a way to perform a comparison of the two cities (London and Paris) to see how similar or dissimilar they are. It involves doing a city-to-city comparison to find similar neighbourhoods between London and Paris based on a venue based comparison approach. Major Boroughs in London are compared with the corresponding administrative districts (arrondissements municipaux) in Paris. Such techniques can allow us to identify similar neighbourhoods among cities based on amenities or services being offered locally, and thus can help in understanding the local area activities, what are the hubs of different activities, how citizens are experiencing the city, and how they are utilising its resources.

### **Target Audience:** 
There are many practical questions which can be answered using such a comparison. For instance, a job seeker with transferable skills may wish to search for jobs in selective cities/ a single city which provide the most suitable match for her qualifications and experience, in terms of salaries, social benefits, or even in terms of a culture fit for expats. Further, a person buying or renting a home in a new city may want to compare the neighbourhoods of the city to other cities known to her. Such a study would help in recommending locations in the new city. Similarly, a large corporation looking to expand its locations to other cities might benefit from such an analysis. Many within-city urban planning computations might also benefit from modelling a city’s relationship to other cities. Thus, the problem has numerous applications in analysis of cities and urban planning.

## Dataset

### Data Source
To solve the problem at hand, city data was extracted from the respective Wikipedia pages [1][2]. 

__[London Wikipedia](https://en.wikipedia.org/wiki/List_of_London_boroughs)__ [1]

__[Paris Wikipedia](https://en.wikipedia.org/wiki/Arrondissements_of_Paris)__ [2]

Some of main features in the extracted data used in the study consists of neighbourhood (borough/district) information, their corresponding coordinates, area and population of the neighbourhood, and their corresponding borough/district number on the map. For the sake of simplicity, we will refer to the neighbourhoods as Boroughs from now on, for both London and Paris. Also one thing to note in extracted data from Paris Wiki is that the four boroughs from central Paris (1-4) were combined as one in the table. 

In addition, we took advantage of Foursquare API location data to extract venue based information for each of the Boroughs. The location data can be used to find the top and unique venues in each of the Boroughs. This venue based information was then utilized to perform a city-to-city comparison based on some of the main Boroughs to look for similarities or dissimilarities. For the sake of being efficient, we only queried a fixed number of venues in each Borough within a 500 m radius. This information was sufficient to give us an idea of the type of venues in the respective neighbourhoods. 

### Data Preparation

Relevant data was extracted from tables from the respective Wikipedia pages using BeautifulSoup and requests packages. After analysing the data provided by the Wiki tables, I decided to clean the tables before storing them in pandas dataframes. The London Wiki returned two table, with the second table adding information about the 'City of London' neighbourhood. I merged the two tables into one dataframe. For cleaning of data obtained from London Wiki, I separated the coordinates column into two separate columns for latitude and longitude, dropped the irrelevant columns from the table, and stored the population and area data in the proper format. The same cleaning was also performed for the Paris data table. However, the information from the Paris Wiki did not provide coordinate information in the tables, so I extracted this information from the respective Wiki's of each Borough and read it from a csv file into the Paris dataframe. This concluded the data cleaning and preparation step.

## Exploratory data analysis 
### City data 

The extracted data provides us with information about the coordinates, area, and population of each Borough in the respective cities. One can use this information to visualise a map of the city rating each Borough according to its population density, where the population density is calculated simply as the population per unit area (in square kms). The 'geocoder' and the 'folium map' libraries were used to get the central coordinates for the cities and visualize them on a geographical map with an appropriate zoom. The respective boroughs for each city were then marked and rated according to the population density of the borough. The higher the density, the bigger the radius of the marker. This is one way to visualize and compare the Boroughs based on their respective population densities.

### Venue data
Further, foursquare location data services were used to extract up to 100 venues for each Borough within a 500 m radius. Looking at 100 venues gave a good estimate of what kind of neighbourhood it is. We used this information to look for most common venues in some of the central London and central Paris boroughs as a bar graph. In total, there are around 224 unique venue categories in London and 179 in Paris. While the most common venues in central London varied between cafes/coffee shops, pubs, juice bars or hotels, the most common venues in Boroughs among the central or major areas of Paris were mostly French and Italian restaurants and hotels.

In order to explore the venue data in a more sophisticated way and further use it for predictive modeling analysis, we arranged the foursquare venue data into pandas dataframe as follows:

-- First, create a data-frame with pandas one hot encoding for each of the venue categories.
-- Obtain the mean of each one-hot encoded venue category using pandas groupby on the Borough column.
-- Use the venue category mean to obtain a venue based dataframe for each city giving the ten most common venues for each Borough

The information provided the most common venue data was then used to categorize the Boroughs into similar and separate categories (clusters).

### Inferential statistical testing -
right now none

## Predictive modeling / Clustering analysis
Machine learning used & why - k-means clustering used to cluster boroughs into a cluster - Finally, I try to use the K-Means clustering algorithm to categorise the boroughs into similar clusters based on the similarities provided by the venue categories in each Borough. Upon, some investigation into the number of clusters (K) to be used, I decided to categorise London into 9 set of Borough clusters and Paris into 3 set of clusters. I tried to determine an effective number of clusters using the elbow method but the function was monotonically decreasing and did not yield a helpful result. I performed a hit-and-trail analysis on the number of clusters and choose a value for K which was giving meaningful categories. It would be useful to look into other ways to optimise K in the future for such studies.
 
## Discussion of Results/ Results and Discussion 

(Results section where you discuss the results.)
the results from 3/5 clusters of London and Paris - what each cluster has in common, different etc.
can combine results and discussion.
(Discussion section where you discuss any observations you noted and any recommendations you can make based on the results.)
(can relate population density with top 10 venues of that borough - in discussion section, so that can tell what kind of borough \
it is)

## Conclusion 
(Conclusion section where you conclude the report.)