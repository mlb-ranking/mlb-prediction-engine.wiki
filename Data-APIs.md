# Data APIs
Simple API to interface with the data stored. Will be used for the simulators and predictions generator. 

## Stats API
Access numerical stats for players.  

* Determine a way to access biographical data

_EXAMPLE EARY DRAFT_

| Method     | Description | Returns | Notes      | 
| ---------- | ----------- | ---------------- | ---------- | 
| getStat(player,stat, year) | Get the stats for a player for a given year. | Stat Object |TBD|
| getBio(player) | Get biographical data (age, height, weight, position(s), etc) | Bio Object| TBD

## Prospects API
Create an interface to deal with the more abstract prospects data. 

* Determine a way to describe how players moved on their lists 
* Determine accuracy of each lists  
* Determine a way to incorporate biographical information

_EXAMPLE EARY DRAFT_

| Method     | Description | Returns | Notes      | 
| ---------- | ----------- | ------- | ---------- | 
| getTop(n, year, source)  | Get the top lists of players for a given source and source accuracy. | Array Player Objects | TBD 
| getAvgTop(n, year)  | Get the average player rankings combining sources. | Array Player Objects
getScoutRankings(player) | TBD | Player Object  | Names vary from site to site. 


## Staff API
Reflect a way to access staff information to help predict the influence a staff has upon their team. 


 