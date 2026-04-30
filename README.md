# README
# Problem 1: Renewable Energy Dashboard - South America

## Overview
This project dashboard explores renewable electricity generation and energy
consumption across South American countries using the data from Our World in Data. 
The analysis I did includes spatial and comparative visualizations to understand
the patterns. 

## Data Sources
All data used in this project is from Our World in Data:
- Renewable electrcity generation per capita (kWh/person)
- Per capita primary energy use (kWh/person)
- Share of electricity from renewables (%)

## Visualizations

### 1. Renewable Electricity Map
This is a choropleth map showing renewable electricity generation per capita
across South America. A key insight was that Chile and Brazil have the highest
renewable generation. 

### 2. Energy Use Map
This is a choropleth map showing total energy use per capita. A key insight was that
Chile and Venezuela showed high consumption.

### 3: Time Series Plot
This shows changes in renewable electrcity generation over time. A key insight was 
that Venezuela peaks around 2008 but declines after that. 

### 4: Scatter Plot
This compares renewable electricity generation and total energy use. A key insight was
that Chile showed the most energy use and energy generation. This is an outlier 
compared to the rest.

## Key Findings:
- Renewable energy generation and energy usage varies across countries.
- Chile and Brazil are consistent leaders in renewable energy generation.
- Venezeula was making strides in their energy generation but it declined.
- There is a weak correlation between total energy use and renewable electricity.


## Repository Contains
- `renew_electricmap.png` — Renewable electricity per capita map  
- `energyuse_map.png` — Energy use per capita map  
- `timeseries.png` — Renewable electricity over time  
- `scatterplot.png` — Relationship between energy use and renewables  
- `dashboard.png` — Combined dashboard figure  
- `.R / .Rmd file` — Full analysis code  
- `README.md` — Project description

## Maps and Dashboard Preview

### Choropleth Maps
![Renewable Electricity Map](renew_electricmap.png)
![Energy Use Map](energyuse_map.png)

### Time Series Plot
![Time Series Plot](timeseries.png)

### Scatter Plot
![Scatter Plot](scatterplot.png)

### Full Dashboard
![Renewable Energy Dashboard](dashboardenergy.png)

# Problem 2: Taylor Swift Sentiment Analysis Dashboard

## Overview
This dashboard explores Taylor Swift's lyrics using sentiment analysis and examines
how this tone relates to album performance. This dashboard compares Speak Now
and Lover through word use, sentiment, and analyzes broader performance usings
sales and chart data. 

## Data Sources: 
All data used in this project comes from the TidyTuesday dataset
- taylor_swift_lyrics.csv — song lyrics with album and title information  
- sales.csv — album sales across countries/regions (including worldwide totals)  
- charts.csv — chart performance data across countries 

## Visualizations

### 1. Word Cloud: Speak Now
This shows the top 30 words on the Speak Now album.

### 2. Word Cloud : Lover
This shows the top 30 words on the Lover album. 

### 3. Sentiment Comparison
This shows the proportion of sentiments for each album. The distributions 
are about the same. 

### 4. Sentiment Distribution by song
This shows the sentiment distribution for each song seperated by album. The 
distributions were similar but Lover had higher sentiments for the top songs.

### 5. Album Sales Comparison
This shows the sales by album, colored by sentiment. Speak Now has higher
sales but Lover has a higher sentiment.

### 6. Average Chart Performance by Album
This shows the chart ranking by album, colored by sentiment. In this, Lover
has better rankings and a higher sentiment.


## Key Findings
- Speak Now and Lover have similar word patterns
- Overall sentiment is similar between both albums
- Lover shows higher sentiment in some of its most positive songs
- Speak Now has higher sales but lower sentiment
- Lover performs better in chart rankings

## Repository Contains 
- `speaknow_cloud.png` — Word cloud for Speak Now
- `lover_cloud.png` — Word cloud for Lover  
- `sentimentgraph.png` — Overall sentiment comparison between albums  
- `songgraph.png` — Sentiment distribution by song  
- `salesgraph.png` — Album sales comparison  
- `chartgraph.png` — Average chart performance by album  
- `dashboard.png` — Combined dashboard figure  
- `.R / .Rmd file` — Full analysis code  
- `README.md` — Project description  

## Graphs and Dashboard Preview

### Word Clouds

#### Speak Now Word Cloud
![Speak Now Word Cloud](speaknow_cloud.png)

#### Lover Word Cloud
![Lover Word Cloud](lover_cloud.png)

### Sentiment Analysis

#### Sentiment Comparison
![Sentiment Comparison](sentimentgraph.png)

#### Sentiment by Song
![Sentiment by Song](songgraph.png)

### Album Performance

#### Sales Comparison
![Sales Comparison](salesgraph.png)

#### Chart Performance
![Chart Performance](chartgraph.png)

### Full Dashboard

![Taylor Swift Sentiment Dashboard](dashboardsentiment.png)