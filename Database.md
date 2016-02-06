# Database Creation 

## Todo
- [X] Download appropriate pages for currently players
- [ ] Move downloads to AWS
- [ ] Parse downloads to create JSON files
- [ ] (Optional) Implement MongoDB or other DBMS to optimize performance
- [ ] Add Backlog of current players 
- [ ] Create weights for stats of each year to allow comparisons across years. (Simple idea - store season averages for each stat) 

## Players Model
### Stats
General idea is to stick with runs/wins as the primary unit of measurement. All stats shouldn't be counters, they should be **averaged** and **weighted**. Counters should only be used to permit the stats as statisitcally relevant. Common stats such as batting average, era, and more traditional stats should all be weighted in the current season. However, stats that don't have as much as a history might not be possible to be accurately weighted per season. 

The simulator will allow the user to focus 

#### Offensive 
Qualifiers: Plate Appearances
* Runs Created / 27
* Batting Average (WPS)
* On base percentage (WPS) 

#### Pitching 
Qualifiers: Innings Pitched (Differentiate starters and relievers)
* ERA (WPS)
* Defensive Independent ERA 
* Batting on Balls in play 

#### Defensive
Qualifiers: Innings
* dWAR




---
WPS = Weighted per season