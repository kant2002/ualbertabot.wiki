# Testing setup

I create to separate versions of my bot from master, and switch using configuration what combat estimation method bot should use. Each variant play 5 games against opponent, which was not pre-trained on my bot. All games should be on the same map (Benzene). 

**WARNING**: I have too much serious mistakes to take this comparison seriously. I promise create new comparison will at least less errors, but it will take more time right now, since I have to play more games

Mistake in testing setup was to not control race of AKBot, play only 5 games, different count of frames for prediction 96 in FAP and 200 in Sparcraft. If I control race, then only uncontrolled variable was randomness of strategy selection for the bot, and starting location on the map.

## List of bots to test agains

| Bot |
| --- |
| PurpleWave |
| 100382319 |
| Hao Pan
| OpprimoBot
| Marine Hell
| Goliat
| Bjorn P Mattsson
| DaleeTYC
| Oleg Ostroumov
| UC3ManoloBot
| Roman Danielis
| Korean
| Bryan Weber
| HOLD Z
| Kruecke
| MadMixZ
| AyyyLmao
| Travis Shelton
| Lukas Moravec
| Jakub Trancik
| MadMixT
| UPStarCraftAI 2016 
| KaonBot
| Niels Justesen

# Data

| Opponent | Spracraft wins | FAP wins | Sparcraft Avg. Duration | FAP Avg. Duration |
| -------- | -------------- | -------- | ----------------------- | ----------------- |
| PurpleWave | 3 | 3 | 385.4 | 267.4
| 100382319 | 5 | 5 | 55 |55.2
| Hao Pan | 2 | 1 | 417.6 |170.8
| OpprimoBot | 3 | 4 | 621.6 |118
| Marine Hell | 2 | 1 | 347.6 | 247.2
| Goliat | 5 | 5 | 249.6 |224.8
| Bjorn P Mattsson |  5 | 5 | 54.94212668 | 51.97891466 
| DaleeTYC | 2 | 4 | 255.50285276 | 309.15322646
| Oleg Ostroumov | 5 | 5 | 52.9538895 | 52.939931
| UC3ManoloBot | 5 | 5 | 80.77359798 | 104.12103706
| Roman Danielis | 5 | 3 | 300.07176086 | 237.3017878
| Korean | 5 | 4 | 96.64403926 | 126.39444274 |
| Bryan Weber | 5 | 2 | 117.11782072 | 230.92147842
| HOLD Z | 2 | 2 | 70.3855968 | 73.40652976
| Kruecke | 4 | 3 | 564.9908484 | 362.88327866
| MadMixZ | 3 | 4 | 167.1250671 | 190.21572166
| AyyyLmao | 5 | 5 | 59.54460676 | 51.03880342
| Travis Shelton | 2 | 3 | 432.81292446 | 242.6451915
| Lukas Moravec | 1 | 3 | 317.4172353 | 135.09243654
| Jakub Trancik | 5 | 5 | 96.88855866 | 89.52073752
| MadMixT | 2 | 5 | 211.58164192 | 92.62122228
| UPStarCraftAI 2016 | 1 | 0 | 70.2113409 | 64.01243546
| KaonBot | 4 | 2 | 122.71454516 | 203.89961534
| Niels Justesen | 2 | 0 | 302.65167796 | 147.64803192

Data was collected from observations from here [#15](https://github.com/kant2002/ualbertabot/issues/15)

Game duration here is measured in seconds, and likely correlated with how much frames game takes. Even if FAP claimed to be faster, then that should not affect overall performance of bot in significant way. If that not true, let me know.

## Bots with no changes in win games


| Opponent | Spracraft wins | FAP wins | Sparcraft Avg. Duration | FAP Avg. Duration |
| -------- | -------------- | -------- | ----------------------- | ----------------- |
| PurpleWave | 3 | 3 | 385.4 | 267.4
| 100382319 | 5 | 5 | 55 |55.2
| Goliat | 5 | 5 | 249.6 |224.8
| Bjorn P Mattsson |  5 | 5 | 54.94212668 | 51.97891466 
| Oleg Ostroumov | 5 | 5 | 52.9538895 | 52.939931
| UC3ManoloBot | 5 | 5 | 80.77359798 | 104.12103706
| HOLD Z | 2 | 2 | 70.3855968 | 73.40652976
| AyyyLmao | 5 | 5 | 59.54460676 | 51.03880342
| Jakub Trancik | 5 | 5 | 96.88855866 | 89.52073752

Not much difference in term of performance. Time of play looks more or like the same, except PurpleWave, Goliat, UC3ManoloBot. Looks like more this is due to some bugs in other areas of bot, which lead to such difference.

## Bots which which lose more to FAP
| Opponent | Spracraft wins | FAP wins | Sparcraft Avg. Duration | FAP Avg. Duration |
| -------- | -------------- | -------- | ----------------------- | ----------------- |
| OpprimoBot | 3 | 4 | 621.6 |118
| DaleeTYC | 2 | 4 | 255.50285276 | 309.15322646
| MadMixZ | 3 | 4 | 167.1250671 | 190.21572166
| Travis Shelton | 2 | 3 | 432.81292446 | 242.6451915
| Lukas Moravec | 1 | 3 | 317.4172353 | 135.09243654
| MadMixT | 2 | 5 | 211.58164192 | 92.62122228

Not much interesting increase, I want more bots jump to 5 win games.

## Bots which lose more to SparCraft
| Opponent | Spracraft wins | FAP wins | Sparcraft Avg. Duration | FAP Avg. Duration |
| -------- | -------------- | -------- | ----------------------- | ----------------- |
| Hao Pan | 2 | 1 | 417.6 |170.8
| Marine Hell | 2 | 1 | 347.6 | 247.2
| Roman Danielis | 5 | 3 | 300.07176086 | 237.3017878
| Korean | 5 | 4 | 96.64403926 | 126.39444274 |
| Bryan Weber | 5 | 2 | 117.11782072 | 230.92147842
| Kruecke | 4 | 3 | 564.9908484 | 362.88327866
| UPStarCraftAI 2016 | 1 | 0 | 70.2113409 | 64.01243546
| KaonBot | 4 | 2 | 122.71454516 | 203.89961534
| Niels Justesen | 2 | 0 | 302.65167796 | 147.64803192

Looks like drop in performance here is worse then increase in other areas where FAP works better.