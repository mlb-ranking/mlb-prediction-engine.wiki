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
- [ ] Download snapshot lists
- [ ] Download moving lists 
- [ ] Analyze scouting ranks 

### API
- [ ] [Create API](https://github.com/JoshuaRogan/mlb-ranking/wiki/Data-APIs)

## Players Model
### Stats
General idea is to stick with runs/wins as the primary unit of measurement. All stats shouldn't be counters, they should be **averaged** and **weighted**. Counters should only be used to permit the stats as statistically relevant. Common stats such as batting average, era, and more traditional stats should all be weighted in the current season. However, stats that don't have as much as a history might not be possible to be accurately weighted per season. 

The simulator will allow the user to weight other stats differently but the goal will be to have defaults with the best accuracy. 

#### My Focus 
These are the stats my initial thoughts are to focus on and weigh the most heavily. 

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

* Maintain players changes in each list on moving lists (like mlb.com's lists) 

#### Prospect Sources 

#### Information Based
| Name       | URL        | Notes      | Use Case   | Use Grade  |
| ---------- | ---------- | ---------- | ---------- | ---------- |
| MLB Prospect Pipeline | [mlb.com](http://mlb.mlb.com/mlb/news/prospects/index.jsp) | Tons of information about prospects. | Informative | 9/10

#### Prospect Lists 
| Name       | Years      | URL         | Notes      | Use Case   | Use Grade  | 
| ---------- | ---------- | ----------  | ---------- | ---------- | ---------- | 
| MLB Top 100 | 2011-2015 | [mlb.com](http://m.mlb.com/prospects/2016?list=prospects) | Moving list of top 100 prospects.  | Ranking Lists, Scouting Grades | 7/10
| MLB Top 30 by Team | 2011-2015 | [mlb.com](http://m.mlb.com/prospects/2015/?list=atl) | Moving list of teams top 30 prospects. | Ranking Lists, Scouting Grades | 5/10
| MLB Draft Lists | 2011 - 2015 | [mlb.com](http://m.mlb.com/prospects/2016/?list=draft) | Ordered list of the draft. | Ranking Lists, Draft position to future outcome | 8/10 
| MLB Top International | 2011 - 2015 | [mlb.com]() | Moving list of top 30 international prospects.  | Ranking Lists, Scouting Grades, International players rating to future outcome | TBD
| Prospectus Top 101 | 2007 - 2016 | [prospectus.com](http://www.baseballprospectus.com/article.php?articleid=28319) | Snapshot List of top 101 prospects. | Ranking Lists | 8/10
| ESPN Prospect Lists | TBD - 2015 | [espn.com](http://espn.go.com/blog/keith-law/insider/post?id=4096) | ESPN doesn't have a centralized system for ranking. Will be more difficult to analyze | Ranking Lists | 5/10

---
WPS = Weighted per season