# Database Creation 

## TODO 

### Phase 1: Current 40 Man Rosters 
- [X] Download appropriate pages for currently players
- [ ] Move downloads to AWS
- [ ] Parse downloads to create JSON files
- [ ] Implement MongoDB or other DBMS to optimize performance
- [ ] Create weights for stats of each year to allow comparisons across years. (Simple idea - store season averages for each stat) 
 
### Phase 2: Retired Players History 
- [ ] Download pages for past players to AWS
- [ ] Convert to JSON
- [ ] Find ways to group players based on rule changes and other weighting mechanisms

### Phase 3: Prospects
- [ ]  

## Players Model
### Stats
General idea is to stick with runs/wins as the primary unit of measurement. All stats shouldn't be counters, they should be **averaged** and **weighted**. Counters should only be used to permit the stats as statistically relevant. Common stats such as batting average, era, and more traditional stats should all be weighted in the current season. However, stats that don't have as much as a history might not be possible to be accurately weighted per season. 

The simulator will allow the user to weight other stats differently but the goal will be to have defaults with the best accuracy. 

#### My Focus 
[test](url)
##### Offensive 
Qualifiers: Plate Appearances
* Runs Created / 27
* Batting Average (WPS)
* On base percentage (WPS) 

##### Pitching 
Qualifiers: Innings Pitched (Differentiate starters and relievers)
* ERA (WPS)
* Defensive Independent ERA 
* Batting on Balls in play 

##### Defensive
Qualifiers: Innings
* dWAR

### Non Statistical Based Measurements 

#### Prospects 
Analyzing prospects will be one of the most difficult parts to build on the database. It will based on a lot of different baseball analysts top prospect lists. 

#### Prospect Sources 

| Name       | URL        | Notes      |Use Case   |
| ---------- | ---------- | ---------- | ---------- |
| MLB Prospect Pipeline | [mlb.com](http://mlb.mlb.com/mlb/news/prospects/index.jsp) | Tons of information about prospects. | Informative


---
WPS = Weighted per season