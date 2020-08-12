# Comparison of two European Cities!!

## Introduction

### **Discussion of background:** 
Picking a city, when it comes to London and Paris is always a hard decision as both London and Paris are global cities found at the heart of two European countries. They are Europe’s important diplomatic centres along with being major centres for finance, commerce, sciences, fashion, arts, culture and gastronomy in their respective countries. Both London (capital of the United Kingdom) and Paris (capital of France) have a rich history and are two of the most visited and sought-after cities in Europe. London is the largest city within the UK and stands on River Thames in South East England. Paris, on the other hand, is located in the north-central part of the nation. Similar to London, the city also stands along a river, commonly known as the Seine River.

### **Business Problem:** 
The goal is to achieve a comparison of two global cities in Europe (London and Paris) to see how similar or dissimilar they are. It involves performing a city-to-city comparison to find similar neighbourhoods between London and Paris based on a venue based comparison approach. Major Boroughs in London will be with the corresponding administrative districts (arrondissements municipaux) in Paris. Such techniques allow to identify similar neighbourhoods among cities based on amenities or services being offered locally, and thus can help in understanding the local area activities, what are the hubs of different activities, how citizens are experiencing the city, and how they are utilising its resources.

### **Target Audience:** 
There are many practical questions which can be answered using such a comparison. For instance, a job seeker with transferable skills may wish to search for jobs in selective cities/ a single city which provide the most suitable match for her qualifications and experience, in terms of salaries, social benefits, or even in terms of a culture fit for expats. Further, a person buying or renting a home in a new city may want to compare the neighbourhoods of the city to other cities known to her. Such a study would help in recommending locations in the new city. Similarly, a large corporation looking to expand its locations to other cities might benefit from such an analysis. Many within-city urban planning computations might also benefit from modelling a city’s relationship to other cities. Thus, the problem has numerous applications in analysis of cities and urban planning.

## Dataset

### Data Source
To solve the problem at hand, city data can be extracted from its respective Wikipedia pages [1][2]. 

__[London Wikipedia](https://en.wikipedia.org/wiki/List_of_London_boroughs)__ [1]

__[Paris Wikipedia](https://en.wikipedia.org/wiki/Arrondissements_of_Paris)__ [2]

Some of main features in the extracted data consists of neighbourhood (borough/district) information, their corresponding coordinates, area and population of the neighbourhood, and their corresponding borough/district number on the map. For the sake of simplicity, we will refer to the neighbourhoods as Boroughs from now on, for both London and Paris. Also one thing to note in data from Paris Wiki is that the four boroughs from central Paris (1-4) were combined as one in the table. 

In addition, we took advantage of Foursquare API location data to extract venue based information for each of the Boroughs. The location data can be used to find the top and unique venues in each of the neighbourhoods. Further, the information is used to perform a city-to-city comparison based on the main Boroughs to look for similarities or dissimilarities based on the venue data. We queried a fixed number of venues in each Borough within a 500 m radius. This gave us an idea of the type of venues in the respective neighbourhood. 

### Data Preparation

Relevant data was extracted from tables from the respective Wikipedia pages using BeautifulSoup and requests. After analysing the data provided by the Wiki tables, I decided to clean the tables before storing them in pandas dataframes. The London Wiki returned two table, with the second table adding information about the 'City of London' neighbourhood. I merged the two tables into one dataframe. For cleaning of data obtained from London Wiki, I separated the coordinates column into two separate columns for latitude and longitude, dropped the irrelevant columns from the table, and stored the population and area data in the proper format. The same cleaning was also performed for the Paris data. However, the information from the Paris Wiki did not have coordinate information in the tables, so I extracted this information from the respective Wiki's of each Borough and read it from a csv file into the Paris dataframe. This concluded the data cleaning and preparation.

## Exploratory data analysis 
### City data 

We have data about the coordinates, area, and population of each Borough in each of the cities. One can use this information to visualise a map of the city rating each Borough according to its population density, where the population density is calculated simply the population per unit area (in square kms). The 'geocoder' and the folium maps libraries were used to get the central coordinates for the cities and visualize them on a geographical map using an appropriate zoom. The respective boroughs for each city were then marked rated according to the population density of the borough. The higher the density, the bigger the radius of the marker. This is one way to compare the Boroughs based on their respective population densities.

### Venue data
Further, foursquare location data service was used to extract up to 100 venues for each Borough within a 500 kms radius. Looking at 100 venues would give a good estimate of what kind of neighbourhood it is. We used this information to look for most common venues in each Borough as a bar graph. There are around 224 unique venue categories in London and 179 in Paris. While the most common venues in central London Boroughs varied between cafes/coffee shops, pubs, juice bars or hotels, the most common venues in Boroughs among the central or major areas of Paris were mostly French and Italian restaurants and hotels.

In order to explore the venue data in a more detailed way and further use it for predictive modeling analysis, we proceed as follows:

-- Create a data-frame with pandas one hot encoding for the venue categories.
-- Obtain the mean each one-hot encoded venue category using pandas groupby on the Borough column.
Transpose the data-frame at step 2 and arrange in descending order.

Each of the venue category was then transformed into a pandas dataframe through one-hot encoding procedure.

### Inferential statistical testing -
right now none

## Predictive modeling / Clustering analysis
Clustering boroughs: 
Machine learning used & why - k-means clustering used to cluster boroughs into a cluster
k-means clustering analysis

## Results

(Results section where you discuss the results.)
the results from 3/5 clusters of London and Paris - what each cluster has in common, different etc.
can combine results and discussion.


## Discussion

(Discussion section where you discuss any observations you noted and any recommendations you can make based on the results.)
(can relate population density with top 10 venues of that borough - in discussion section, so that can tell what kind of borough \
it is)


## Conclusion 
(Conclusion section where you conclude the report.)