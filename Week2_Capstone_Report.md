# Comparison of two European Cities!!

## Introduction

### **Discussion of background:** 
Picking a city, when it comes to London and Paris is always a hard decision as both London and Paris are global cities found at the heart of two European countries. Both are Europe’s major diplomatic centres, along with being important centres for finance, commerce, sciences, fashion, arts, culture and gastronomy in their respective countries. Both London (capital of the United Kingdom) and Paris (capital of France) have a rich history and are two of the most visited and sought-after cities in Europe. London is the largest city within the UK and stands on River Thames in South East England. Paris, on the other hand, is located in the north-central part of the nation. Similar to London, the city also stands along a river, commonly known as the Seine River.

### **Business Problem:** 
The goal is to perform a comparison of the two cities (London and Paris) to see how similar or dissimilar they are. It involves doing a city-to-city comparison to find similar neighbourhoods between London and Paris based on a venue based comparison approach. Major Boroughs in London are compared with the corresponding administrative districts (arrondissements municipaux) in Paris. Such techniques allow users to identify similar neighbourhoods among cities based on amenities or services being offered locally, and thus can help in understanding the local area activities, what are the hubs of different activities, how citizens are experiencing the city, and how they are utilising its resources.

### **Target Audience:** 
There are many practical questions which can be answered using such a comparison. For instance, a job seeker with transferable skills may wish to search for jobs in selective cities/ a single city which provide the most suitable match for her qualifications and experience, in terms of salaries, social benefits, or even in terms of a culture fit for expats. Further, a person buying or renting a home in a new city may want to compare the neighbourhoods of the city to other cities known to her. Such a study would help in recommending locations in the new city. Similarly, a large corporation looking to expand its locations to other cities might benefit from such an analysis. Many within-city urban planning computations might also benefit from modelling a city’s relationship to other cities. Thus, the problem has numerous applications in analysis of cities and urban planning.

## Dataset

### Data Source
To solve the problem at hand, city data was extracted from the respective Wikipedia pages [1][2]. 

__[London Wikipedia](https://en.wikipedia.org/wiki/List_of_London_boroughs)__ [1]

__[Paris Wikipedia](https://en.wikipedia.org/wiki/Arrondissements_of_Paris)__ [2]

Some of main features in the extracted data used in the study consists of neighbourhood (borough/district) information, their corresponding coordinates, area and population of the neighbourhood, and their corresponding borough/district number on the map. For the sake of simplicity, we will refer to the neighbourhoods as Boroughs in the corresponding data frames for both London and Paris. Also one thing to note in extracted data from Paris Wiki is that the four boroughs from central Paris (1-4) were combined as one in the table. 

In addition, we took advantage of Foursquare API location data to extract venue based information for each of the Boroughs. The location data can be used to find the top and unique venues in each of the Boroughs. This venue based information was then utilised to perform a city-to-city comparison based on some of the main Boroughs to look for similarities or dissimilarities. For the sake of being efficient, we only queried a fixed number of venues in each Borough within a 1000 m radius. This radius was sufficient to give us an idea of the type of venues in the respective neighbourhoods. 

### Data Preparation

Relevant data was extracted from tables from the respective Wikipedia pages using BeautifulSoup and requests packages. After analysing the data provided by the Wiki tables, I decided to clean the tables before storing them in pandas data frames. The London Wiki returned two tables, with the second table adding information about the 'City of London' neighbourhood. I merged the two tables into one pandas data frame. For cleaning of data obtained from London Wiki, I separated the coordinates column into two separate columns for latitude and longitude, dropped the redundant columns from the table, and stored the population and area data in the proper format. The same cleaning was also performed for the Paris data table. However, the information from the Paris Wiki did not provide coordinate information in the tables, so I extracted this information from the respective Wiki's of each Borough and read it from a csv file into the Paris data frame, which is provided along with the notebook. This concluded the data cleaning and preparation step.

## Exploratory Data Analysis 
### City data 

The extracted data provides us with information about the coordinates, area, and population of each Borough in the respective cities. One can use this information to visualise a map of the city rating each Borough according to its population density, where the population density is calculated simply as the population per unit area (in square kms). The 'geocoder' and the 'folium map' libraries were used to get the central coordinates for the cities and visualise them on a geographical map with an appropriate zoom. The respective boroughs for each city were then marked according to the population density of the borough. The higher the density, the bigger the radius of the marker. This is one way to visualise and compare the Boroughs based on their respective population densities.
 
### Venue data
Further, foursquare location data services were used to extract up to 100 venues for each Borough within a 500 m radius. Looking at 100 venues gave a good estimate of what kind of neighbourhood it is. We used this information to look for most common venues in some of the central London and central Paris boroughs as a bar graph. In total, there are around 224 unique venue categories in London and 179 in Paris. While the most common venues in central London varied between cafes/coffee shops, pubs, juice bars or hotels, the most common venues in Boroughs among the central or major areas of Paris were mostly French and Italian restaurants and hotels.

In order to explore the venue data in a more sophisticated way and further use it for predictive modelling analysis, we arranged the foursquare venue data into pandas data frame as follows:

-- First, create a data-frame with pandas one hot encoding for each of the venue categories.
-- Obtain the mean of each one-hot encoded venue category using pandas groupby on the Borough column.
-- Use the venue category mean to obtain a venue based data frame for each city giving the ten most common venues for each Borough

The information provided the most common venue data was then used to categorise the Boroughs into similar and separate categories (clusters).

## Machine Learning Analysis

Finally, I try to use the K-Means clustering algorithm to categorise the boroughs into similar clusters based on the similarities provided by the venue categories in each Borough. Upon some investigation into the number of clusters (K) to be used, I decided to categorise London into 6 set of Borough clusters and Paris into 2 set of clusters. I tried to determine an effective number of clusters using the elbow method for London boroughs and saw a small kink around K = 6. This calculates the within-Cluster-Sum of Squared Errors (WSS) for different values of k and one can choose the value of k for which WSS becomes first starts to diminish and can be seen as an elbow in the WSS-versus-k plot. Although the kink is not showing an elbow feature but I decided to proceed with this value for this analysis. However for the Paris data, no kink can be explicitly seen so I tried to look into the Silhouette score of the clustering for each value of K. The silhouette value measures how similar a point is to its own cluster (cohesion) compared to other clusters (separation). It would be useful to look into other ways to optimise k in the future for such studies.
 
## Discussion of Results/ Results and Discussion 

In order to solve the business problem at hand, I considered 33 boroughs in London and 16 in Paris. Although all of these boroughs is unique, some of them are more similar in terms of the kind of amenities they offer. I decided to do a clustering analysis to find those similar neighbourhoods. One thing to note is that the data extracted from the London Wiki also gives information about boroughs in inner and outer London and thus takes the suburb area into account. While the data provided by the Paris Wiki, only gives information about the districts inside inner Paris and not including any information about the large area of suburbs surrounding Paris where a decent fraction of the population is spread. Thus, the analysis performed here would need more information to compare the cities on an equal footing. 

One of the inferences we can draw from the explanatory analysis is that most of the areas in inner Paris are more densely populated than the ones in inner London. The boroughs of inner London are much bigger in area in comparison to the districts of inner Paris and Paris. So if we compare the highest population density neighbourhood in London, Islington (density per square kms = 14506), to the highest population density neighbourhood in Paris, Popincourt (density per square kms = 40226), we can see the huge difference in the densities. While there are 9 (out of 33) boroughs in London with a density greater than 10000, only 3 districts (out of 16) in Paris have a density of less than 10000 with 4 of those being above 30000. Also, the dense boroughs are more concentrated towards the inner regions of London in the map than the outer regions and for Paris the most dense boroughs lie towards north of Seine river.

Further, digging deeper inside those dense boroughs of London and Paris one can find further insights into their characteristics. Initial exploration of the venue data from Foursquare revealed that coffee shops, cafes, pubs and juice bars are the most common venues in five main boroughs in inner London. French restaurants, Italian restaurants, and hotels were the most common venues seen in five main boroughs of inner Paris.

Machine learning analysis of the venue based data revealed most of the boroughs of London can be grouped into one cluster as the most common venues in such boroughs were always coffee shops, cafes, pubs, hotels or restaurants followed by some kind of clothing, convenience stores or pharmacies. Another main cluster is seen with two boroughs grouped together as the most common venues among them is a light rail station and airport. Paris was categorised into two separate clusters where the first cluster saw higher number of Italian restaurants, hotels, and cafes. Variations of other cuisine restaurants, bars, bistros, clothing stores or supermarkets were seen categorising the second cluster in Paris. The observations for Paris mentioned here are keeping aside the fact that the most common venue in both the clusters was obviously a French restaurant. 

The most common type of venues in either of the cities are mostly restaurants, cafes, hotels, pubs/bars, clothing stores or parks. This in a way highlights that how similar both the cities are in terms of services being offered.  One can use the venue data to compare the cities is a more comprehensive way where one can also explore different levels of spatial aggregation, namely grids, neighbourhoods, and the city as a whole. Some of the questions one can further analyse could be a) which city has the highest number of each amenity (bars, restaurants, parks, universities, etc.), or b) how are the venue categories distributed inside a neighbourhood, i.e., is the neighbourhood more of residential or commercial one. The level of spatial aggregation can be an important factor when characterising a city in terms of its venues.

## Conclusion 

An analysis of the city data provided by Wikipedia and its corresponding neighbourhood venue data was performed. Explanatory and visualisation analysis was done on the initial data. Further clustering analysis was performed on the venue based data to categorise neighbourhoods into similar clusters using the k-means algorithm. The analysis revealed several similarities between London and Paris. 

To summarise, analysing venue based data from Foursquare lead to an overall understanding of the type of venues in each neighbourhood and presented some of the key features of the cities but the level of data is not adequate to provide a comprehensive analysis for a city-to-city comparison. For a potential interested person (job-seeker or person deciding to move to either of the cities) or a bigger clientele like a business corporation or city planners, one would need to do a more complete analysis adding features such as rents, salaries, population densities , transportation, cost of living, growth rate, economy, etc.
