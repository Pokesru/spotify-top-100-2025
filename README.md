# Spotify's top 100 songs from 2023 & 2024


## Description

Spotify released their top 100 songs for the years 2023 and 2024, my goal was to clean, analyze and create visualizations of the dataset.

For this project, I worked entirely in RStudio(v.2026.07.0) with packages: dplyr for data manipulation, ggplot2 for visualization, ggrepel addition to ggplot but for scatterplot purpose, and readxl for reading in excel file. I used the pacman package to load everything in.

### Data Collection & Cleaning

I collected the data from Kaggle and pulled in an excel file.

I started by looking at the data using functions like glimpse(), str() is.na(), range(), all(), and class(). These functions allowed me to view the data, datatypes, and structure to ensure accuracy and usability. When looking at the data, I found that Release_Date was created as POSIXct/POSIXt, R's data-time structure, and seeing that this column was only a date and did not include time, I decided to change the datatype to Date for future usability.

Also upon inspecting the data, I found that Explicit and Genre columns were datatype character, and since I wanted to enhance R-code interaction, I changed both to logical and factor respectively. Logical will allow me to query whether a song is explicit, True, or not, False; and factor would allow me to categorize the different genres when querying and creating visualization.

### Data Analysis & Visualizations, and Findings

Once I cleaned the data, I did a quick exploratory analysis to see if there were any correlations between the numerical datasets. At first, I thought there would be some correlation between Popularity_Score and Spotify_Streams_Millions because I would expect that a song with higher streams would have a higher popularity score, the cor() output for correlation was a 0.01, effectively rejecting the hypothesis based on this score. I created a scatterplot and drew a linear model line to visualize the correlations.

I then created an avg_artist dataframe which utilized the group_by() function to group by artist and summarize() to summarize for the mean of Spotify_Streams_Millions as well as total songs. This avg_artist dataframe allowed me to view how many songs artists had, what the average streams of all of these songs are, and would help me conclude whether more songs on the top 100 charts means higher average streams per artist. Once I created this dataframe, I created a scatterplot that would allow me to view whether there was a correlation between average streams and total songs per artist. I found that there was no correlation because Coldplay, an artist that had 2 songs averaged millions more than Doja Cat, an artist with 8 songs.

I also created two more groupings, one for Explicit and average streams, to see if non-explicit songs had more streams(I believed this to be true because the audience for these songs encompassed non-explicit and explicit listeners), I also added how many songs each had. And the other grouping I created was for Genre which included how many songs per, this allowed me to view which Genres had the most average streams. I then created bar charts for these two groupings and found that explicit and non-explicit songs had almost the same amount of average streams while explicit had 8 less songs. And for the Genre visualization, I found that R&B had the least amount of songs, yet averaged the most streams.

I then switched to looking at sums of streams, instead of averages and found that there is a perfect .95-1 correlation for each of the dataframes, basically saying that with more songs each artist, genre, or explicit/non-explicit has, the more streams they will have overall. This makes sense giving this is the top 100 songs so it is expected this was categorized based on their total streams. When looking at sums, you are likely to find that with more of something, the output you get for a sum will be more, but for an average, because you a couple more items within it, does not automatically mean you'll get a higher total.

### Data Interpretations & Conclusions

Although this was a simple dataset, I wanted to explore the different questions, graphs, analysis methods, and exhaust all of these options in R. I wanted to learn how to think like an analyst given the most simple dataset, ask the most questions out of a dataset and create conclusions based on the hypotheses you would expect to have, but not have the data to back up.

My conclusions may seem pretty simple surface-level, I wanted to have something that could back up my claim and these visualizations definitely do.