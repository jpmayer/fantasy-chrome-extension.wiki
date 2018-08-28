
***

****WARNING: Manually changing the database can corrupt the data if you are not updating it properly. Please make sure you know what you are doing and double check any syntax before submitting a script.****


***


## Database Schemas
First lets look at the schemas of the 3 Databases

### matchups

| Column Key | Value Type | Value Description |
| ---------- | ---------- | ----------------- |
| manager | TEXT | The name of the manager (first name and last) as defined by their ESPN account |
| vs | TEXT | The name of the manager (first name and last) that the matchup was against |
| week | INTEGER | The matchup period id as defined by ESPN, 1 being the first week of the year |
| year | INTEGER | The year the matchup or ranking took place in a 4 digit format (ex. 2018) |
| isHomeGame | BOOLEAN | A boolean (true or false) describing whether the matchup was in fact a home game |
| winLoss | INTEGER | A number representing whether the matchup was a win(1), loss(2) or tie(3) |
| score | FLOAT | A float (decimal number) representing the total points scored by the team during the matchup - includes homefield advantage if that league setting is checked |
| matchupTotal | FLOAT | A float representing the total points scored by both the home and away teams in the weekly matchup |
| pointDiff | FLOAT | A float representing the difference in points between teams in the matchup, negative in a loss, positive in a win |
| isThirdPlaceGame | BOOLEAN | A boolean representing whether the game is the 3rd place matchup in the playoffs |
| isChampionship | BOOLEAN | A boolean representing whether the game is the championship matchup in the playoffs |
| isLosersBacketGame | BOOLEAN | A boolean representing whether the game is being played by teams in the playoffs that have been knocked out of championship contention |

### history

| Column Key | Value Type | Value Description |
| ---------- | ---------- | ----------------- |
| manager | TEXT | The name of the manager (first name and last) as defined by their ESPN account |
| week | INTEGER | The matchup period id as defined by ESPN, 1 being the first week of the year |
| year | INTEGER | The year the matchup that took place in a 4 digit format (ex. 2018) |
| player | TEXT | The NFL player's name |
| playerPosition | INTEGER | The NFL player's position as a number (QB: 0, RB: 2, WR: 4, TE: 6, D/ST: 16, K: 17) |
| score | FLOAT | The NFL player's score for the week |

### rankings

| Column Key | Value Type | Value Description |
| ---------- | ---------- | ----------------- |
| manager | TEXT | The name of the manager (first name and last) as defined by their ESPN account |
| week | INTEGER | The matchup period id as defined by ESPN, 1 being the first week of the year |
| year | INTEGER | The year the ranking was saved in a 4 digit format (ex. 2018) |
| ranking | INTEGER | The manager's power ranking place for the week |
| description | TEXT | The manager's power ranking description/comments for the week |
| title | TEXT | The title of the power ranking for the week |


## Editing Entries in the Database - Examples

### INSERT
`INSERT into matchups(manager, week, year, vs, isHomeGame, winLoss, score, matchupTotal, pointDiff, isThirdPlaceGame, isChampionship, isLosersBacketGame) VALUES ('Test Name',1,2018,'Name Against',true,1,90,175,5,false,false,false)`

### DELETE
`DELETE FROM matchups WHERE year = 2013`

### UPDATE
`UPDATE matchups
SET manager = REPLACE(manager,'Old Name','New Name')
WHERE year = 2013`
