# Comparison of two European Cities!!

## Introduction

### **Discussion of background:** 
Picking a city, when it comes to London and Paris is always a hard decision as both London and Paris are global cities found at the heart of two European countries. They are Europe’s important diplomatic centres along with being major centres for finance, commerce, sciences, fashion, arts, culture and gastronomy in their respective countries. Both London (capital of the United Kingdom) and Paris (capital of France) have a rich history and are two of the most visited and sought-after cities in Europe. London is the largest city within the UK and stands on River Thames in South East England. Paris, on the other hand, is located in the north-central part of the nation. Similar to London, the city also stands along a river, commonly known as the Seine River.

### **Business Problem:** 
Our goal is to achieve a comparison of two global cities in Europe (London and Paris) to see how similar or dissimilar they are. The objective of this study is to perform a city-to-city comparison and find similar neighbourhoods between London and Paris based on a venue based comparison approach. For the purpose of the study, I plan to compare the major Boroughs in London with the corresponding administrative districts (arrondissements municipaux) in Paris. 

### **Target Audience:** 
Such techniques allow us to identify similar neighbourhoods among cities based on amenities or services being offered locally, and thus can help in understanding the local area activities, what are the hubs of different activities, how citizens are experiencing the city, and how they are utilising its resources. There are many practical questions which can be answered using such a comparison. For instance, a job seeker with transferable skills may wish to search for jobs in selective cities/ a single city which provide the most suitable match for her qualifications and experience, in terms of salaries, social benefits, or even in terms of a culture fit for expats. Further, a person buying or renting a home in a new city may want to compare the neighbourhoods of the city to other cities known to her. Such a study would help in recommending locations in the new city. Similarly, a large corporation looking to expand its locations to other cities might benefit from such an analysis. Many within-city urban planning computations might also benefit from modelling a city’s relationship to other cities. Thus, the problem has numerous applications in analysis of cities and urban planning.

## Dataset:

(Data where you describe the data that will be used to solve the problem and the source of the data.)
To solve the problem at hand, we will first extract necessary information from data. Neighbourhood information and their corresponding coordinates for both the cities was extracted from their respective Wikipedia pages.

__[London Wikipedia](https://en.wikipedia.org/wiki/List_of_London_boroughs)__

__[Paris Wikipedia](https://en.wikipedia.org/wiki/Arrondissements_of_Paris)__

In addition, we will take advantage of Foursquare API location data to extract venue based information for each of the borough neighbourhoods. We will use this data to find the top and unique venues in each of the neighbourhoods. This information will be used to perform a city-to-city comparison of the main neighbourhoods to look for similarities or dissimilarities based on the venue data. I will query a fixed number of venues in each neighbourhood within a 500 m radius. This will give us an idea of type of venues of the respective neighbourhood.

## Methodology

(Methodology section which represents the main component of the report where you discuss and describe any exploratory data analys\
is that you did, any inferential statistical testing that you performed, if any, and what machine learnings were used and why.)
### Data Preparation - Web scraping using beautiful soup, python, requests; data cleaning,
### Visualization and exploratory data analysis - using folium maps - population density per borough - each city, foursquare data \
- getting top 100 nearby venues for each borough in limiting radius; frequency charts - plot top 10 venues for any borough; venue\
 category dataframe (one hot encoding)

### Inferential statistical testing - right now none
### Custering boroughs: Machine learning used & why - k-means clustering used to cluster boroughs into a cluster
k-means clustering analysis

## Results

(Results section where you discuss the results.)
the results from 3/5 clusters of London and Paris - what each cluster has in common, different etc.
can combine results and discussion.


## Discussion

(Discussion section where you discuss any observations you noted and any recommendations you can make based on the results.)
(can relate population density with top 10 venues of that borough - in discussion section, so that can tell what kind of borough \
it is)


## Conclusion (Conclusion section where you conclude the report.)