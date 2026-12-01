# Personal Video Game Playtime Analysis

## Introduction
For this personal dataset project I decided to gather the playtime on games I played after receiving my Nintendo Switch 2 on my birthday back in February. I sought to see what my highest game I played was so far this year. The initial data came from gathering my Play activity from the Nintendo Store app. The _Switch_2_Playtime.csv_ data was manually gathered by me as there wasn't any official way to export the data.

## Data Processing

Originally I wanted to extract past game playtime from Nintendo's "Yearly Reviews" which does preserve Playtime from past years, however the site is only up around January, So I had to manually gather the data myself From the Nintendo Store app (Even though there is already a Nintendo Switch app that connects to your account and displays your total hours rather than individual sessions, but I digress). Nintendo displays your playtime in increments of 15 minutes. Whenever your session doesn't reach 15 minutes it is labeled as "A few min." which could literally mean 0 < x < 15 So I decided not to Include those sessions. I also originally left cells as "null" whenever I didn't own the game at that point, but I later changed it to empty cells to not combine strings with doubles. While there are a few games that aren't original Switch 2 games, I still decided to include them as I played their updated Switch 2 versions.

## Exploratory Analysis

The main columns are for the individual month's data that I collected, but I eventually added a new row to collect the total amount of hours. This is it into a bar chart.

![Total playtime hours](https://github.com/RodrigoVS-Vassar/Personal-dataset-project/blob/main/Total%20Switch%202%20Playtime.png)

Here are the Games broken up into individual graphs in order from highest to least current playtime. The graphs start from when I had first received them.

![Fortnite](https://github.com/RodrigoVS-Vassar/Personal-dataset-project/blob/main/playtime_fortnite.png)
![Persona 3 Reload](https://github.com/RodrigoVS-Vassar/Personal-dataset-project/blob/main/playtime_persona_3_reload.png)
![Minecraft](https://github.com/RodrigoVS-Vassar/Personal-dataset-project/blob/main/playtime_minecraft.png)
![Deltarune](https://github.com/RodrigoVS-Vassar/Personal-dataset-project/blob/main/playtime_deltarune.png)
![Mario Kart World](https://github.com/RodrigoVS-Vassar/Personal-dataset-project/blob/main/playtime_mario_kart_world.png)
![Animal Crossing](https://github.com/RodrigoVS-Vassar/Personal-dataset-project/blob/main/playtime_animal_crossing.png)
![Zelda BOTW](https://github.com/RodrigoVS-Vassar/Personal-dataset-project/blob/main/playtime_zelda_botw.png)
![Splatoon Raiders](https://github.com/RodrigoVS-Vassar/Personal-dataset-project/blob/main/playtime_splatoon_raiders.png)
![Overwatch](https://github.com/RodrigoVS-Vassar/Personal-dataset-project/blob/main/playtime_overwatch.png)
![Meccha Chameleon](https://github.com/RodrigoVS-Vassar/Personal-dataset-project/blob/main/playtime_meccha_chameleon.png)

With this we can see rise and falls be revealed. The total playtime also doesn't fully explain consistency. Both Mario Kart World and Animal Crossing sit above Zelda and Splatoon, however as shown both Mario Kart and Animal crossing fell as Zelda and Splatoon have begun to rise as they were recently acquired pieces. This proves further as Zelda BOTW has jumped from 15.5 hours to 33 hours since this November that recently passed that was not included in this data.

![Zelda Updated](https://github.com/RodrigoVS-Vassar/Personal-dataset-project/blob/main/Zelda%20update.jpeg)
