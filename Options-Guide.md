
***

****Make sure that the league for which you are trying to change settings for is selected in the league picker in the upper right hand corner of the options form.****

***

## Manager Options

* Ability to change the display name for the managers in the league. This will not change the entries in the database, but instead just maps those to a display string that will show up in the extension popup and generated content

![Manager Options](https://i.imgur.com/u47UAUU.png)

## Leader Board Options

* Track Losers' Bracket Games
  * Normally the database upload only tracks regular season games and playoff games where the team is still in contention for a championship. This option will record all games that are not considered a BYE.
* Track 3rd Place Game
  * This option will have the database upload track the 3rd place game in the playoffs even though neither team can win a championship.
  * This option will have no affect if the Track Losers' Bracket option is selected, as the 3rd place game is already covered by it
* Hide Average Line
  * This will hide the red line in the leader board image that represents a 50% win record
* Average Line Title
  * This will rename the title text of the red line in the leader board.
  * This option will have no affect if the Hide Average Line option is enabled.
* Last Place Column Header
  * Not all leagues call their loser the Sacko, this gives the opportunity to change that title to something else.
* Manually Override Last Place
  * By default the last place title is given to the regular season's lowest record (with points scored as a tiebreaker), this allows you to choose any manager to be last place for any particular year giving leagues the freedom to choose last place with however they actually decide it.

![Leader Board Options](https://i.imgur.com/i6nY9KS.png)

## Record Book Options

* Unfortunately the record book is driven by an API that ESPN apparently only supports for the current and previous seasons. So any older years in your league wont be represented in the record book by default. This form gives the opportunity to record any records that happened in previous seasons so they still are counted in calculating records.

![Record Book Options](https://i.imgur.com/n3GoZOK.png)

## Power Ranking Options

* Hide Team Names
  * If you do not want the team names to be displayed in the power ranking (and instead of manager names be the row identifier) you can hide them with this options.
* Show Team Pictures
  * If you want team pictures to be displayed in the power ranking, enable this option.
  * ****Enabling this option will cause the image generation for the power ranking to not work, you will instead have to manually screencap / screenshot the generated power ranking****
* Manually Override Pictures
  * If you want to show images that arent the ESPN team logos, you can insert your own image urls here to display

![Power Ranking Options](https://i.imgur.com/YkGhZ7H.png)

## Advanced Options

* [Database manipulation for advanced users only.](Database%20Guide)

![Advance Options](https://i.imgur.com/s1Ke3D9.png)