****WARNING: Manually changing the database can corrupt the data if you are not updating it properly. Please make sure you know what you are doing and double check any syntax before submitting a script.

## Database Schemas
First lets look at the schemas of the 3 Databases

### matchups
(manager TEXT, week INTEGER, year INTEGER, vs TEXT, isHomeGame BOOLEAN, winLoss INTEGER, score FLOAT, matchupTotal Float, pointDiff FLOAT, isThirdPlaceGame BOOLEAN, isChampionship BOOLEAN, isLosersBacketGame BOOLEAN)

### history
(manager TEXT, week INTEGER, year INTEGER, player TEXT, playerPosition TEXT, score FLOAT)

### rankings
(manager TEXT, week INTEGER, year INTEGER, ranking INTEGER, description TEXT, title TEXT)

## Column Key Meanings
The schemas above list out the columns, but its possible the keys are not intuitive, use this guide to determine what the key corresponds to

| Column Key | Value Description |
| ---------- | ----------------- |
| manager | The name of the manager (first name and last) as defined by their ESPN account |
| vs | The name of the manager (first name and last) that the matchup was against |
| week | The matchup period id as defined by ESPN, 1 being the first week of the year |
| year | The year the matchup or ranking took place in a 4 digit format (ex. 2018) |
| isHomeGame | A boolean (true or false) describing whether the matchup was in fact a home game |
| winLoss | A number representing whether the matchup was a win(1), loss(2) or tie(3) |
| score (in matchups table) | A float (decimal number) representing the total points scored by the team during the matchup - includes homefield advantage if that league setting is checked |
| matchupTotal | A float representing the total points scored by both the home and away teams in the weekly matchup |
| pointDiff | A float representing the difference in points between teams in the matchup, negative in a loss, positive in a win |
| isThirdPlaceGame | A boolean representing whether the game is the 3rd place matchup in the playoffs |
| isChampionship | A boolean representing whether the game is the championship matchup in the playoffs |
| isLosersBacketGame | A boolean representing whether the game is being played by teams in the playoffs that have been knocked out of championship contention |
| player | The NFL player's name |
| playerPosition | The NFL player's position as a number (QB: 0, RB: 2, WR: 4, TE: 6, D/ST: 16, K: 17) |
| score (in history table) | The NFL player's score for the week |
| ranking | The manager's power ranking place for the week |
| description | The manager's power ranking description/comments for the week |
| title | The title of the power ranking for the week |


## Editing Entries in the Database