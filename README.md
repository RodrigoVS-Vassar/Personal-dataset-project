# Personal Video Game Playtime Analysis

## Introduction
For this personal dataset project I decided to gather the playtime on games I played after receiving my Nintendo Switch 2 on my birthday back in February. I sought to see what my highest game I played was so far this year. The initial data came from gathering my Play activity from the Nintendo Store app. The _Switch_2_Playtime.csv_ data was manually gathered by me as there wasn't any official way to export the data.

## Data Processing

Originally I wanted to extract past game playtime from Nintendo's "Yearly Reviews" which does preserve Playtime from past years, however the site is only up around January, So I had to manually gather the data myself From the Nintendo Store app (Even though there is already a Nintendo Switch app that connects to your account and displays your total hours rather than individual sessions, but I digress). Nintendo displays your playtime in increments of 15 minutes. Whenever your session doesn't reach 15 minutes it is labeled as "A few min." which could literally mean 0 < x < 15 So I decided not to Include those sessions. I also originally left cells as "null" whenever I didn't own the game at that point, but I later changed it to empty cells to not combine strings with doubles. While there are a few games that aren't original Switch 2 games, I still decided to include them as I played their updated Switch 2 versions.

## Exploratory Analysis

The main columns are for the individual month's data that I collected, but I eventually added a new row to collect the total amount of hours. This is it into a bar chart.

![Histogram of description lengths of books in my library]([https://github.com/drdeford/MATH144_PDP/blob/main/desc_length.png](https://github.com/RodrigoVS-Vassar/Personal-dataset-project/blob/main/Total%20Switch%202%20Playtime.png))
