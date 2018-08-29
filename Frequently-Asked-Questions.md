## Question and Answers

* ****Do I need to be a commissioner (league manager) to use the extension?****

  * No. Anyone can use the extension to generate content for the league. You do not even have to be a member of the league. The only requirement is that the league is set to public. Only a league manager / commissioner will be able to set the league note however. You can still send the generated pictures through email / group chat / facebook/ etc.

* ****Will this work on a private league?****

  * Don't think so, the ESPN APIs that this extension relies on I believe will fail. 

* ****How come my generated power rankings don't have team pictures showing?****

  * Because the setting to show them is not currently selected from the options page for your league. This is turned off by default because the snapshot functionality does not work with images hosted on separate URLs (in technical terms this is a CORs issue). In order to show the team pictures, the automatic image generation will have to be turned off and you will have to manually screenshot/screencap the power ranking once it is generated. To change this option, open the extension options, make sure your league is selected in the top right hand dropdown, go to Power Ranking Options and choose to 'Show Team Pictures' - The next time you generate your rankings, you will have the team pictures show up. 

* ****The extension icon is not lighting up in the browser toolbar, how can i launch the application?****

  * You have to be on the League Home page for the extension to work.
  * The url should being with: http://games.espn.com/ffl/leagueoffice

* ****The options told me to go update my league database, but after running it the message isn't going away?****
  * First, check that the last updated value in the extension popup is not never, if it is that means the database update did not work, try running it again.
  * If thats not the issue, then its likely that you haven't closed and reopened the options tab since uploading the database. The leagues are queried for when the page loads. Try closing and reopening the extension options page. If this still fails, close the page. Open the extension, delete the database and try uploading again.

* ****How come some teams have more games played then others in the All Time Leader board?****

  * This is because of the playoffs. Even if you count all the loser bracket games, the playoffs will most likely have BYEs in it. A BYE is not counted since it is not a win, loss or draw. If you do not count loser bracket games, then teams the consistently make the playoffs will tend to pull away from the pack in total games played.

* ****I forgot to do a power ranking last week, but still want trending data for every week, how can I go back and save a ranking for last week (or before)?****

  * This kind of situation is why the Advanced Option database scripting is available. Carefully construct INSERT statements for every manager for that week and run the script in the extension options page.

* ****We had a manager change halfway through the season and now the leader board is attributing all the games from the season to the new owner, how do we get the old owner back in the records?****

  * This kind of situation is why the Advanced Option database scripting is available. Carefully construct UPDATE statements that REPLACE the old manager name with the new one (make sure to go off of what their ESPN account says as that is what is saved in the database) for the timeframe that is wrong