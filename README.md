# sportst

**A full-screen terminal scoreboard for the NFL, college football, the NBA, the WNBA, men's and women's college basketball, the NHL, the AHL, men's college hockey, MLB, Minor League Baseball, NCAA Division I college baseball and softball, Major League Soccer, the NWSL, the Premier League, F1, NASCAR, PGA Tour golf, ATP and WTA tennis, WWE and AEW, and the Winter and Summer Olympics.** It runs on Linux, macOS and Windows, where a ready-made folder also opens it in a window of its own, pictures and all.

Scores, scouting reports, box scores, game stats, plays with clips of the scoring plays, standings, every team's season stats, team pages, playoff brackets with championship odds, betting lines with sportst's own value picks, and favorites; for F1, NASCAR, golf and tennis, the race weekend session by session, leaderboards and scorecards, draws, calendars, the championships and the rankings; for WWE and AEW, every show's card and how it ended, the champions, the rankings and every wrestler. It all comes from free, public sources: ESPN's public APIs, the NHL's and MLB's own APIs, the AHL's HockeyTech feed, MLS's, the NWSL's and the Premier League's own sites, NCAA.com, College Hockey News, the Jolpica F1 database, OpenF1, formula1.com, NASCAR's own feeds, Action Network (with the Kalshi and Polymarket exchanges' prices), Kalshi, Bart Torvik, MoneyPuck, American Soccer Analysis, nflverse, WWE.com, AEW's site, the Pro Wrestling Wiki, TVmaze and Wikipedia. No account, no sign-up, no API key.

It opens on The Main Event: out of every sport and league the game, race or match that matters most right now, on a poster that fills the window, with your teams and the next best things on under it. The Scoreboard has every game of the day, or the week, on a card, a board or a line of its own in both teams' colours. A slim rail down the left holds the screens, the leagues in season and the day's scores, a key opens it out to twice the width, and while the league on screen has a game on the live wire runs along the foot as a marquee; the older boxed layout is a setting away. Z puts any game in the Game Center, full screen and live: its own field, court, ice or diamond under the lights, with every play drawn where it happened. Around the Leagues (the BottomLine ticker in the boxed layout) and a live wire carry the day's scores and news, your teams' scores flash on the bottom line, and the mouse works throughout. In Kitty, Ghostty or WezTerm the wordmark, logos, players' photos, courts, rinks and charts are real pictures; everywhere else they are drawn in text. CRT mode turns it into an old phosphor screen.

One Python file with no dependencies: the standard library only. Free and open source under the MIT License. sportst is an independent hobby project, not affiliated with or endorsed by ESPN, any league, team or network, or any of its data sources; their names and logos belong to their owners, and section 23 credits each of them.

## Quick start

You need Linux, macOS or Windows 10 or 11, Python 3.9 or newer, and a terminal with UTF-8 and 256 colours. (On Windows, the ready-made sportst-windows zip on this repository's Releases page needs nothing installed: section 2, "On Windows".)

```bash
# get it: clone this repository, or download just the sportst file from it
git clone <this repository's URL>      # the green "Code" button on GitHub copies it
cd sportst

# install it for your user
mkdir -p ~/.local/bin
cp sportst ~/.local/bin/sportst
chmod +x ~/.local/bin/sportst

# run it
sportst --version
sportst
```

If your shell says `command not found`, `~/.local/bin` is not on your `PATH` yet (section 2, step 4). To hear clips of scoring plays in the terminal, also install a media player such as mpv (`sudo apt install mpv` on Debian, Ubuntu or Mint); without one, clips open in your browser.

### Your own settings

The repository ships with no one's settings and no favorite teams. Yours go in `~/.config/sportst/config.json` (or `$XDG_CONFIG_HOME/sportst/`), created the first time you change something:

- **In the app.** `0` opens the Favorites tab: star your teams (`L` switches league). `O` opens Settings: every option on one screen, with what it does and, in a terminal that shows pictures, how it looks before you change it, saved the moment you do.
- **From a template.** `sportst --write-config` writes a config file with every setting at its default, ready to edit.
- **For one run.** `sportst -L nhl` opens a league; `sportst --config path/to/other.json` uses another config file.

A config file only needs the keys you change (section 17). Cached logos, pages and saved betting lines go in `~/.cache/sportst/`; nothing else is written anywhere.

| Overview | Scoreboard: Square Off | Game Center (Z): basketball |
| --- | --- | --- |
| ![The Overview, The Main Event: a bowl at halftime on a poster across the window, Marshall against Central Michigan, both teams' colours behind their logos and best players, the score and the clock between them under a gold ribbon with the reason, the chance to win and the last plays below, then a tile for each favorite team and the next best games of every league, most of them live](screenshots/01-overview.png) | ![The Scoreboard in the Square Off style, a week of the NFL: a square card for each game, half in each team's colour with its logo and score, a red strip with the clock under the one being played, the kick-off time on the ones to come, and the picked game as a poster beside them: the score, by quarter, the chance to win, the down, the line and the game's best players with their photos](screenshots/02-scoreboard.png) | ![The Game Center in the Under the Lights style, a live NBA game: both teams' panels with their logos, records and scores round the clock in light bulbs, the arena's stands, the teams' numbers on the ribbon board, every shot where it was taken on the court with the last scorers' photos, each side's best players along the foot and the last play in big letters](screenshots/03-game-center-basketball.png) |

| Scoreboard: The Jumbotron | Scoreboard: Home and Away | Scoreboard: the list (PgDn twice) |
| --- | --- | --- |
| ![The Scoreboard in The Jumbotron style, an NBA night: a dark arena with the picked game on the big board over the court, the score in light bulbs, the chance to win, the points by quarter and the last play, its four best players on the floor, and every other game on small boards down both sides](screenshots/scoreboard-jumbotron.png) | ![The Scoreboard in the Home and Away style, a Saturday of men's college basketball: a line for each game, the visitors in their colours from the left and the home team from the right, the scores meeting in the middle, each side's best player with a photo at the ends, and the picked game opened into a banner](screenshots/scoreboard-home-and-away.png) | ![The Scoreboard's list, a week of the NFL: every game with its line, the day's TV schedule under them, and beside them the picked game's betting line, how it moved since it opened, and both teams' leaders](screenshots/scoreboard-list.png) |

| Game Center (Z): football | Game Center (Z): baseball | Game Center (Z): before a game |
| --- | --- | --- |
| ![The Game Center in the Under the Lights style, an NFL game: the field at night with the drive on it, each throw an arc and each run a line with its yards, the last play in gold under the photo of who made it, the ball's line in blue and the down painted on the grass, under both teams' scores and the clock in light bulbs](screenshots/game-center-football.png) | ![The Game Center in the Under the Lights style, the last game of a World Series: the diamond from the stands with every hit in the air to where it came down, in the teams' colours, the final score, the runs by inning, the hit that decided it in words and each side's best at the plate](screenshots/game-center-baseball.png) | ![The Game Center in the Under the Lights style before a game: each side's best players, large, on its own half of the ground, the start in light bulbs, the chance to win, the betting line and each player's season](screenshots/game-center-before.png) |

| The rail compact | The rail expanded (`\`) | The rail without pictures |
| --- | --- | --- |
| ![The rail compact beside the NHL's Cut Line: the screens with their keys in thin capitals, a light at the edge beside the one on show, the leagues in season by their logos in one colour with a red dot on those with games on, and under them the games on now and the next ones by the teams' letters, with the score or the time](screenshots/rail-compact.png) | ![The same screen with the rail expanded: the logo large, the leagues with their names, their logos in their own colours, muted, and how many games they have on; the teams by name, each with a thin strip and a faint light of its own colour, fainter before the game, a college's rank, and how many games a league has to come and over; every row where it was](screenshots/rail-expanded.png) | ![The rail in a terminal that shows no pictures: the same rows in the terminal's own letters, beside the NHL's standings as a table](screenshots/rail-letters.png) |

| Game Center (Z): hockey | A team's page: Full House | Standings: The Cut Line |
| --- | --- | --- |
| ![The Game Center in the Under the Lights style, a finished NHL game: the rink from the stands with every shot on goal on the ice and each goal glowing red under its scorer's photo, the winner's score in gold, the score by period and the best players of both sides](screenshots/04-game-center-hockey.png) | ![A team's page in the Full House style: the team's own stadium across the whole window with its name in tall letters and its record over it, the next game with its day, time and network, the division, four of its players with their photos and best numbers, its place in the league in four more, and along the foot a tile for every game of the season, the results in green and red](screenshots/05-team-page.png) | ![The Standings tab, the NFL's Cut Line: each conference in playoff order on its teams' colours, a line of light under the seventh, how many games each team is clear of it or short of it, and the wild card round it makes between the two](screenshots/06-standings.png) |

| Standings: a division (Home Field) | Standings: a college conference | Standings: a hockey division |
| --- | --- | --- |
| ![The Standings of one NFL division, Home Field: at the left the picked team in its own stadium with its logo and its quarterback, its name in tall letters, its place, its record and how far ahead it is, the next game, the last six and how it did against the others; at the right a tall band for each of the four teams in its own colours, with its record, how far back it is, its records in the division, at home and on the road, its streak and its next game](screenshots/standings-division.png) | ![The Standings of one college football conference: the leader in its stadium beside the whole table, a band a team in its colours with its record in the conference, its whole record, the games behind, the streak and the next game](screenshots/standings-conference.png) | ![The Standings of one NHL division: the picked team in its arena beside the eight teams' bands, which go by points](screenshots/standings-hockey-division.png) |

| Rankings: college football | Rankings: women's basketball | Rankings: men's college hockey |
| --- | --- | --- |
| ![The Rankings tab in college football, Five by Five: the AP Top 25 as square cards in the teams' colours, five to a row, each with its logo, its place, its record and how far it moved, beside a poster of No. 1: its place in every ranking and in every week's poll, its last game and its bowl, and its two best players](screenshots/rankings-college-football.png) | ![The Rankings tab in women's college basketball: the Top 25 as cards beside the picked team's poster, with the NCAA's and ESPN's computer rankings, its climb week by week, its last game and the next one, and its two best players](screenshots/rankings-womens-basketball.png) | ![The Rankings tab in men's college hockey: the Top 20 and the five next in line, beside the poster of a team that climbed from outside the ranking](screenshots/rankings-college-hockey.png) |

| Game Stats: football | Game Stats: basketball | Game Stats: hockey |
| --- | --- | --- |
| ![The Tale of the Tape for an NFL game: the score in light bulbs between the logos, a lamp for each number a team won, every number down the middle with a bar on each side, each team's four best with their photos, and the win probability along the foot](screenshots/game-stats-football.png) | ![The Tale of the Tape for an NBA game: shooting, where the points came from, rebounds, passing, defense and who was in charge, between each team's four best](screenshots/game-stats-basketball.png) | ![The Tale of the Tape for an NHL game: shots, goaltending, special teams and the puck, each team's three best skaters and goalie, and who was in front goal by goal](screenshots/game-stats-hockey.png) |

| Boxscore: The Lineups, basketball | Boxscore: The Lineups, football | Boxscore: The Scorebook, hockey |
| --- | --- | --- |
| ![The Boxscore tab in The Lineups style, an NBA game: both starting fives at their places on the court with their photos, names and numbers, the benches beside them, and along the foot the game's best player in full: every number, when in the game each came, his season and his last ten games](screenshots/boxscore-lineups-basketball.png) | ![The Lineups for an NFL game: each offence against the other team's defence on a field of its own, the players with the best games at their places, and the game's best player in full between the lists of everybody else](screenshots/boxscore-lineups-football.png) | ![The Boxscore tab in The Scorebook style, an NHL game: a page for each team, its lines and pairs with every shift, goal, assist, shot and penalty of each player on a strip of the game beside his numbers, and the goalie's saves under them](screenshots/boxscore-scorebook-hockey.png) |

| Scouting: The Chalkboard | Scouting: The Pregame Show | Scouting: The Scout's Report |
| --- | --- | --- |
| ![The Scouting tab in The Chalkboard style, an NFL game: the field in chalk with a plate for each matchup where it is played, in the colour of the team with the edge, over each team's key players, who is out and sportst's call](screenshots/07-scouting-report.png) | ![The Scouting tab in The Pregame Show style, an NBA game: the start in light bulbs, one bar for who is favoured, three keys a team, star against star, each team's last five games and who is out](screenshots/scouting-pregame-show.png) | ![The Scouting tab in The Scout's Report style, an NHL game: a page a team with its letter grades, its numbers on sliders, what it does well, where to hurt it and its season as bars, and the verdict between them](screenshots/scouting-scouts-report.png) |

| Plays: The Film Room, football | Plays: The Timeline, basketball | Plays: The Notebook, baseball |
| --- | --- | --- |
| ![The Plays tab in The Film Room style, an NFL game: every play of the game in a list by drive, the picked touchdown pass named in large letters and drawn on the field with the drive so far, the photos of the players in it, the chance to win before and after it, and the whole game as a strip of film along the foot](screenshots/plays-film-room-football.png) | ![The Plays tab in The Timeline style, an NBA game: a wall of lights for the chance to win from left to right, the plays that moved it most as cards with the players' photos hung on strings to their moments, and every minute's points along the foot](screenshots/plays-timeline-basketball.png) | ![The Plays tab in The Notebook style, an MLB game: a spiral notebook with a page for each team, a true scorecard in pencil with every time at bat, the pitchers beside it and the picked play marked in yellow and told on a card at the foot](screenshots/plays-notebook-baseball.png) |

| Scouting: every number (PgDn) | Plays: shot chart (PgDn twice) | Plays: pitch by pitch (PgDn twice) |
| --- | --- | --- |
| ![The second page of the Scouting styles, a college basketball game: each attack against the defence it meets, every number side by side with its rank, the headlines, how the teams come in and their last games](screenshots/scouting-every-number.png) | ![The Plays tab: scoring plays with clips beside the basketball shot chart](screenshots/08-plays-shot-chart.png) | ![The Plays tab: an MLB at-bat pitch by pitch with the strike zone](screenshots/09-plays-pitch-by-pitch.png) |

| Stats: The Stat Board | Stats: The Card Set | Stats: Team Select |
| --- | --- | --- |
| ![The Stats tab in The Stat Board style, the NFL: a column a team under its logo, the best in the picked stat first, and a row a stat down the whole screen, offense to defense, each team's number on a square from gold and green to red](screenshots/10-team-stats.png) | ![The Stats tab in The Card Set style, the NBA: ten trading cards, each the league's leader in one number with his photo, how far ahead he is and the four behind him](screenshots/stats-card-set.png) | ![The Stats tab in Team Select style, the NHL: the logos in a grid by division, the picked team's rating out of 99 in light bulbs, a power meter for each part of its game and its four best players with their photos](screenshots/stats-team-select.png) |

| Stats: every number (PgDn) | Playoffs: Center Stage | Betting: the Ledger (PgDn) |
| --- | --- | --- |
| ![The second page of the Stats styles, men's college basketball: every number of the Top 25's teams, a column a team, and what the picked team is among the first and last five in](screenshots/stats-every-number.png) | ![The Playoffs tab as Center Stage, the NFL in December: the bracket the season would make today, closing in from both sides on the league's trophy, a plate a team with its seed, its logo and its chance to go through, under the trophy who is likeliest to win it beside the betting market's chance, and the picked game along the foot](screenshots/11-playoffs-bracket-and-odds.png) | ![The Betting tab in the Ledger style: seven games on the slate, then every sportsbook and the Kalshi and Polymarket exchanges, sportst's bets at a real book's price, its read (each source's margin and weight, and the line it expects at the close) and the match-up with the margin odds as bars](screenshots/12-betting.png) |

| Playoffs: a bracket being played | Playoffs: the champion | Playoffs: March |
| --- | --- | --- |
| ![College football's Playoffs tab as Center Stage: the first round's scores by quarter, the quarterfinals under their bowls' logos with each team's odds, who could be in the semifinals and the final, and the next games](screenshots/playoffs-college-football.png) | ![Baseball's postseason on Center Stage: the Brewers' name in lights under the trophy over a gold ribbon, with everyone they beat, every series with a light a game, and the World Series' five games with their pitchers along the foot](screenshots/playoffs-champion.png) | ![Men's college basketball on Center Stage in December: the whole field of 64 if Selection Sunday were today, six rounds from both sides, each school's chance to go through and the first four out](screenshots/playoffs-march.png) |

| Ask Kim ($) | Olympics: the podium (Z) | Calendar (C) |
| --- | --- | --- |
| ![Ask Kim: the week's three best bets in a speech bubble, the Betting tab grey behind it](screenshots/13-ask-kim.png) | ![Medal Night's podium: the men's downhill at Milano Cortina 2026 by itself, the three medalists' photos over gold, silver and bronze steps with their times, the winning time in light bulbs and the next six along the foot](screenshots/14-olympics-event-center.png) | ![The calendar as a window over the Scoreboard, which is grey while it is open: December 2026 in the NBA, the Celtics' games on their days with the opponent's logo and the score, the other days with how many games they have, and the picked day's games as cards along the foot](screenshots/15-calendar.png) |

| Hockey's rink and game flow | Baseball's diamond and strike zone | Basketball's court |
| --- | --- | --- |
| ![The NHL's Plays tab: every shot on the rink, the game flow as a line chart](screenshots/plays-hockey-rink.png) | ![MLB's Plays tab: the diamond, the count and the strike zone](screenshots/plays-baseball-diamond.png) | ![The NBA's Plays tab: every shot on the court](screenshots/plays-basketball-court.png) |

| The Game Center's Broadcast style (WNBA) | The College World Series | Minor League Baseball |
| --- | --- | --- |
| ![A WNBA game in the Game Center's Broadcast style: a strip across the top in the teams' colours with their logos and the score in light bulbs, the last play under it, both shot charts beside the score by quarter and the game's numbers, and along the foot the top performers, the team stats, the win probability and the last plays](screenshots/game-center-wnba.png) | ![The Men's College World Series on Center Stage: its two double-elimination brackets from both sides, the losers' games under the winners', and Oklahoma the champion](screenshots/playoffs-college-world-series.png) | ![A Triple-A game's Plays tab](screenshots/plays-minor-league.png) |

| Favorites: The Rafters | Favorites: a driver picked | Favorites: teams to add (PgDn) |
| --- | --- | --- |
| ![The Favorites tab as an arena: a banner for each team, driver and nation in its own colours, with its logo or photo, its record, its place and its last ten games as lamps, the champions' in white and gold, round a scoreboard with the picked team's season, over a board of everybody's next games](screenshots/favorites-rafters.png) | ![The same wall with F1's champion picked: his photo on the scoreboard, his points, where each race ended, his wins, podiums and average finish, and the next races](screenshots/favorites-driver.png) | ![The page to add teams from: a small banner for every NBA team by division, the starred ones lit, the picked one's season on the scoreboard between them, and a ribbon with every league along the foot](screenshots/favorites-add-teams.png) |

| Race: Victory Lane | Race: Trackside | Race: The Lap Chart |
| --- | --- | --- |
| ![F1's Race tab in the Victory Lane style, the Abu Dhabi Grand Prix: the winner's photo and name in large letters, the winning margin in light bulbs, second and third on their steps, and under them how the race was won, the championship, who won and lost places, the winners here and the whole order](screenshots/race-victory-lane.png) | ![NASCAR's Race tab in the Trackside style, the Cup finale at Homestead: the track with every car on it by its number, the lap in light bulbs, the running order beside it and the race lap by lap along the foot, to play back](screenshots/race-trackside.png) | ![F1's Race tab in The Lap Chart style: a line a car from its place on the grid to its place at the flag, with who led and every stop, the gaps to the leader, the championship and the picked driver's race](screenshots/race-lap-chart.png) |

| Racing Schedule: The Neon Wall | Racing Schedule: The World Tour | Racing Schedule: The Race Program |
| --- | --- | --- |
| ![F1's Schedule tab in The Neon Wall style: a season at once, a neon sign for every Grand Prix in its circuit's shape, lit in the winning team's colour with who won, every winner's wins in bulbs over the wall, and the picked race along the foot with its first three and its numbers](screenshots/f1-schedule-neon-wall.png) | ![NASCAR's Schedule tab in The World Tour style: a Cup season on a map of the United States in lamps, the Southeast closer beside it, every stop in the winning make's colour, the way between them drawn, and a pass for the picked race with the race's logo](screenshots/nascar-schedule.png) | ![F1's Schedule tab in The Race Program style: a poster of the picked race's circuit in its true shape under the sky at the start, beside the time left in light bulbs, the weekend's times, the circuit in numbers, the last race there and who wins there](screenshots/f1-schedule-race-program.png) |

| Racing Results: Photo Finish | Racing Results: The Big Board | Racing Results: The Pylon |
| --- | --- | --- |
| ![F1's Results tab in the Photo Finish style, the Abu Dhabi Grand Prix: the winner in large letters and the margin in light bulbs, the last straight with each car its gap behind the line, how the race was won with a lamp a lap for who led, the whole order and six cards for who stood out](screenshots/racing-results-photo-finish.png) | ![NASCAR's Results tab in The Big Board style, the Truck Series' last race: a split-flap board with a row a driver and a flap a race, coloured by where each finished, over the winner, the moments that decided the race and the championship after it](screenshots/racing-results-big-board.png) | ![F1's Results tab in The Pylon style: the finishing order on a tall LED pylon beside the picked driver's place on every lap, pace lap by lap, stops, ranks in the field and season](screenshots/racing-results-pylon.png) |

| F1: the weekend's tables (PgDn twice) | NASCAR: a race's results | The Premier League's title race |
| --- | --- | --- |
| ![The tables under the Race styles, F1's: the Abu Dhabi weekend, the title settled, and the Grand Prix under it (Yas Marina's map, the race and the circuit in a table, who has won there) beside the second practice's order](screenshots/f1-race-weekend.png) | ![NASCAR's Results tab in the Photo Finish style, the Cup finale: the winning margin in light bulbs, the field on the last straight, how the race was won with its cautions, the whole order by car number and six cards for who stood out](screenshots/nascar-results.png) | ![The Premier League's Title Race tab as Center Stage: the leader and the trophy in the middle, every other club as many rings away as it is wins behind, with a tail from where it stood five matches ago, and the picked club's last six matches, its next three and its chance of the title along the foot](screenshots/premier-league-title-race.png) |

| Golf: The Contenders | Golf: The Old Club | Golf: The Grounds |
| --- | --- | --- |
| ![Golf's Leaderboard tab in The Contenders style, the Masters: the best placed as lines through the last round, hole by hole, each golfer's face at the end of the line, and how it was won along the foot](screenshots/golf-leaderboard.png) | ![Golf's Scorecard tab in The Old Club style: the winner's four rounds penciled in on the club's own card, a red ring round each birdie, a blue square round each bogey, with the field's average under every hole](screenshots/golf-scorecard.png) | ![Golf's Schedule tab in The Grounds style: every course of the season drawn from above from its map, with who won there last](screenshots/golf-courses.png) |

| Tennis: The Contenders | Tennis: The Old Club | Tennis: The Grounds |
| --- | --- | --- |
| ![Tennis's Matches tab in The Contenders style, the US Open: a match in full with both players large, the sets between them, their seasons and whom each beat on the way, over the rest of the day's matches](screenshots/tennis-match.png) | ![Tennis's Draw tab in The Old Club style: Wimbledon's whole draw on the sheet on the clubhouse wall, everybody's way through it in pencil](screenshots/tennis-draw.png) | ![Tennis's Draw tab in The Grounds style: Wimbledon's last 32 at the two ends of a grass court, every winner a step nearer the net, and the final across it](screenshots/tennis-court.png) |

| NFL: Game Week (Overview) | College football: Under Center (Game Center) | NFL: Play Call (Plays) |
| --- | --- | --- |
| ![The NFL's Overview as Game Week: both quarterbacks of the game of the week large before their teams' logos, their ratings out of 99, when it is, where and on what channel, the line and the total between them, the playoff picture, the league's leaders and the top story beside them, the next games as tiles below](screenshots/football-game-week.png) | ![College football's Game Center as Under Center: a live playoff game from behind the offense, both line-ups on the field with photos and ratings, the blue line at the ball and the yellow one at the line to gain, the passer and the best defender at the sides over the last play and the drive, and the score along the foot](screenshots/football-under-center.png) | ![The NFL's Plays tab as Play Call: an overtime touchdown pass drawn up on the field, the catch and the run into the end zone, the receiver large beside it, the chance to win before and after, every drive of the game along the top and the drive's plays as cards below](screenshots/football-play-call.png) |

| College football: Kickoff (Scoreboard) | NFL: Game Ball (Boxscore) | NFL: First String (Roster) |
| --- | --- | --- |
| ![College football's Scoreboard as Kickoff: a live playoff game under the lights with both teams' logos and ratings, the score, the clock, the down and the last play, the line, the total and the chance to win, and the other bowls as tiles in the teams' colours below](screenshots/football-kickoff.png) | ![The NFL's Boxscore as Game Ball: the best receiver of the game large with the night's numbers and a rating for that one game, both teams' passers, runners, receivers and defenders in tables beside him, each with photo and rating](screenshots/football-game-ball.png) | ![An NFL team's Roster as First String: the eleven of the defense in their places on the field with photos and ratings, the bench below them, and the picked one large with the season in numbers and six ratings](screenshots/football-first-string.png) |

| NHL: Home Ice (Overview) | NHL: Morning Skate (Scouting) | NHL: Three Stars (Boxscore) |
| --- | --- | --- |
| ![The NHL's Overview as Home Ice: the day's best game large, each team's top scorer cut out on the ice with the live score between them, the other games as plates in both teams' colours, and the league's leaders with their ratings along the foot](screenshots/hockey-home-ice.png) | ![The NHL's Scouting tab as Morning Skate: each team's attack against the goalie and the defense it will face, with the places in the league as bars between them, the last five games, who is out, and sportst's call in the middle](screenshots/hockey-morning-skate.png) | ![The NHL's Boxscore as Three Stars: the three best of the game in the spotlights, the first one in front, over both teams' lines with what each player did and a rating of that one game](screenshots/hockey-three-stars.png) |

| NHL: Light the Lamp (Plays) | AHL: Intermission (Game Stats) | NHL: Rinkside (Game Center) |
| --- | --- | --- |
| ![The NHL's Plays tab as Light the Lamp: an overtime winner under the red lamp, where the shot came from, who set it up, and every goal of the game as a card along the foot](screenshots/hockey-light-the-lamp.png) | ![The AHL's Game Stats tab as Intermission: every shot of the game where it was taken, on a rink seen from the seats, the goals lit with their scorers' numbers, the score by periods on the board over the ice and eight comparisons below it](screenshots/hockey-intermission.png) | ![The NHL's Game Center as Rinkside: a live game's shots and last three plays on the ice, the last goal as the headline with its scorer in front, who is pressing minute by minute, and both teams' best](screenshots/hockey-rinkside.png) |

| NHL: The Blue Line (Standings) | NHL: The Puck Line (Betting) | NHL: Line Change (Roster) |
| --- | --- | --- |
| ![The NHL's Standings as The Blue Line: who would be in the playoffs today in the teams' colours above each conference's blue line, everybody else dimmed below it, and the red line between the conferences](screenshots/hockey-blue-line.png) | ![The NHL's Betting tab as The Puck Line: the day's card, both goalies on either side of sportst's chance, the moneyline, the puck line and the total in large numbers, the verdict, and which signals agree](screenshots/hockey-puck-line.png) | ![An NHL team's Roster as Line Change: the four lines and the defense pairs with everybody's rating out of 99, the goalies, and the picked player large with six ratings and the season in numbers](screenshots/hockey-line-change.png) |

| NBA: Hardwood (Overview) | NBA: Hardwood (Scoreboard) | NBA: Hardwood (Scouting) |
| --- | --- | --- |
| ![The NBA's Overview as Hardwood: a live game as a poster in a dark arena, a star of each team cut out under the lights with a rating, the score in large letters across them, the night's other games and last night's results down the side, and five tiles along the foot: last night's best game, the scoring leaders, the standings, the streaks and the latest news](screenshots/basketball-home.png) | ![The NBA's Scoreboard as Hardwood: nine finals as cards in both teams' colours with the score large and the best scorer under it, and the picked game down the side with its quarters, how the line and the total came out, the story and the players of the game with their grades](screenshots/basketball-scoreboard.png) | ![The NBA's Scouting tab as Hardwood: a star of each team at either side, the two starting fives between them, player against player with everybody's rating, and along the foot six comparisons out of 99, sportst's call and who is out](screenshots/basketball-scouting.png) |

| NBA: Hardwood (Boxscore) | NBA: Hardwood (Game Stats) | NBA: Hardwood (Plays) |
| --- | --- | --- |
| ![The NBA's Boxscore as Hardwood: both teams' lines side by side with a grade for everybody's game, and the picked player's triple-double along the foot with the photo, the shots on the floor, where they went in from and the points by quarter](screenshots/basketball-boxscore.png) | ![The NBA's Game Stats as Hardwood: the shooting as rings, each team's hot zones on the floor from red to blue, twelve numbers as bars between them under the teams' grades, and who led by how much through the game along the foot](screenshots/basketball-game-stats.png) | ![The NBA's Plays tab as Hardwood: a late three drawn from the floor into the basket with the shooter's photo on its arc, every shot the player took in that game on the same floor, the play-by-play down the side with everybody's photo, and the chance to win along the foot](screenshots/basketball-plays.png) |

| NBA: Hardwood (Game Center) | NBA: Hardwood (Standings) | NBA: Hardwood (Roster) |
| --- | --- | --- |
| ![The NBA's Game Center as Hardwood: a live game's shots on the whole floor with the last three baskets and who made them, the ten players on it with their points, fouls and grades, the last plays, the chance to win and both teams' numbers](screenshots/basketball-game-center.png) | ![The NBA's Standings as Hardwood: both conferences in the teams' colours with a rating for every team and a line where the playoffs and the play-in end, the picked team with its best scorer and three ratings, and the first round as it would be today](screenshots/basketball-standings.png) | ![An NBA team's Roster as Hardwood: the starting five as cards in frames of the metal their ratings are worth, the bench below them, and the picked player large with six attributes, what the player is best and weakest at, and the badges](screenshots/basketball-roster.png) |

| NBA: Hardwood (Stats) | NBA: Hardwood (Playoffs) |
| --- | --- |
| ![The NBA's Stats tab as Hardwood: a column a team under its logo and a row a number, every square from red to green by its place in the league, and along the foot the picked number's five best teams and who leads the picked team in it](screenshots/basketball-stats.png) | ![The NBA's Playoffs tab as Hardwood: the bracket if the season ended today with each team's chance in every series, a star of each of the two finalists beside the trophy, who wins it all, the picked series and the play-in along the foot](screenshots/basketball-playoffs.png) |

| NBA: Hardwood (Betting) | CBB: Hardwood (Rankings) |
| --- | --- |
| ![The NBA's Betting tab as Hardwood: the night's games with both teams' ratings, the score sportst expects, the chance to win, the line, the total and the best bet, and the picked game down the side with every bet's chance and value and what the call goes by](screenshots/basketball-betting.png) | ![Men's college basketball's Rankings as Hardwood: the AP Top 25 as tiles in the schools' colours with their old marks and their ratings, and No. 1 large down the side with its best player, its place in every ranking, its weeks so far, and its last five games and the next](screenshots/basketball-rankings.png) |

| MLB: Tonight (Overview) | MLB: Out-of-Town Board (Scoreboard) | MLB: Behind the Plate (Game Center) |
| --- | --- | --- |
| ![MLB's Overview as Tonight: the game of the night large over its own ballpark at dusk, both clubs' logos, the score and the inning, who is up next and who pitches with their ratings out of 99, and beside it the star of the night, the longest home run and a race that is all even, over every other game as a plate in both clubs' colours](screenshots/baseball-tonight.png) | ![MLB's Scoreboard as Out-of-Town Board: fifteen games as plates in both clubs' colours with the score, the inning, the runners, the count and the outs, and the picked game beside them: who pitches, who is due up, the line score and the biggest hit so far](screenshots/baseball-out-of-town-board.png) | ![MLB's Game Center as Behind the Plate: a live at-bat from behind the catcher, each pitch where it crossed the strike zone with its speed and kind, the hitter's hot and cold parts of the zone, the pitcher's pitches and the hitter's ratings on cards in the corners, and along the foot what is at stake and the chance to win](screenshots/baseball-behind-the-plate.png) |

| MLB: The Pitching Duel (Scouting) | MLB: The Lineup Card (Boxscore) | MLB: The Five Tools (Game Stats) |
| --- | --- | --- |
| ![MLB's Scouting tab as The Pitching Duel: the two starters of a playoff game large in their clubs' colours with their ratings, their seasons number against number, the speed of every pitch they throw, the chance to win, both batting orders with everybody's rating and the two clubs side by side](screenshots/baseball-pitching-duel.png) | ![MLB's Boxscore as The Lineup Card: the innings on the ballpark's green board, both clubs' hitters and pitchers with their ratings and their night, the player of the game on a card in the middle, how the seventh inning won it, and who got the win, the loss and the save](screenshots/baseball-lineup-card.png) | ![MLB's Game Stats tab as The Five Tools: both clubs' hit, power, run, arm and field drawn on a home plate, eleven numbers side by side with the better one in gold, the hardest hit balls of the night, and the chance to win from the first at-bat to the last with pictures of what changed it](screenshots/baseball-five-tools.png) |

| MLB: Pitch by Pitch (Plays) | MLB: The Pennant Race (Standings) | MLB: The Window (Betting) |
| --- | --- | --- |
| ![MLB's Plays tab as Pitch by Pitch: a grand slam under its hitter's photo with how hard, how high and how far, the at-bat's pitches in the strike zone, where the ball went, what it did to the chance to win and who scored, beside the list of every at-bat](screenshots/baseball-pitch-by-pitch.png) | ![MLB's Standings as The Pennant Race: each division's leader on a plate in the club's colours with its magic number on home plate, the others with how far behind they are, and both wild card races with the line under those who get in](screenshots/baseball-pennant-race.png) | ![MLB's Betting tab as The Window: the day's best three on metal cards, every game's prices under them, and beside them one game in full: what sportst, the season's numbers and the books say, both starters with their ratings, and what tips it](screenshots/baseball-window.png) |

| MLB: The Dugout (team page) | MLB: The Starting Nine (Roster) | MLB: October (Playoffs) |
| --- | --- | --- |
| ![An MLB club's page as The Dugout: the logo, the record and the club's rating over its own ballpark, its best three players large with theirs, the club's six ratings with their places in the league, its division, its last games and the next one](screenshots/baseball-dugout.png) | ![An MLB club's Roster as The Starting Nine: a card for everybody at their place on the field with photo and rating, the rotation, the bullpen and the bench beside them, and the picked player large with six ratings and the season in numbers](screenshots/baseball-starting-nine.png) | ![MLB's Playoffs tab as October: the World Series champions celebrating in the middle of the whole bracket, the most valuable player and the score of every game of the final along the foot](screenshots/baseball-october.png) |

| Minor League Baseball: September (Playoffs) | College baseball: Omaha (Playoffs) | College softball: The Top 25 (Rankings) |
| --- | --- | --- |
| ![Minor League Baseball's Playoffs tab as September: the Triple-A champions in the middle, the two pennant series game by game at the sides, and the champions of the nine other leagues as cards along the foot](screenshots/minors-september.png) | ![College baseball's Playoffs tab as Omaha: the national champions in the middle, both halves of the College World Series with who was one loss from going home, and the three games of the final with the best player of each](screenshots/college-baseball-omaha.png) | ![College softball's Rankings as The Top 25: the national champions on a poster as No. 1, the other twenty-four as cards in gold, silver and bronze rims with logo, record and how far each moved](screenshots/softball-top-25.png) |

| College softball: Out-of-Town Board (Scoreboard) | College softball: Behind the Plate (Game Center) | College softball: The Lineup Card (Boxscore) |
| --- | --- | --- |
| ![College softball's Scoreboard as Out-of-Town Board: a Saturday of the regionals with eighteen of its forty-eight games in the schools' colours, live ones first, and the picked one beside them with who pitches, who is up next, how the runs came in and the line score](screenshots/softball-out-of-town-board.png) | ![College softball's Game Center as Behind the Plate: a World Series game that is all even from behind the catcher, the pitcher in the circle, the hitter in the box, and both their nights on cards in the corners](screenshots/softball-behind-the-plate.png) | ![College softball's Boxscore as The Lineup Card: the game that won the national championship, its seven innings on the green board, both line-ups, the player of the game and the champions' plate](screenshots/softball-lineup-card.png) |

| WWE: the Match Card | AEW: Face to Face | WWE: a Match Report |
| --- | --- | --- |
| ![WWE's Match Card: the shows of the last weeks and the next down the side, Friday's SmackDown picked, its main event large with both wrestlers, the belt between them and sportst's call, and the rest of the card in tiles](screenshots/wwe-match-card.png) | ![AEW's Face to Face, its World Title match: the champion and the challenger at either side, the belt over the tale of the tape between them, four bars out of 99 and sportst's call along the foot](screenshots/aew-face-to-face.png) | ![WWE's Match Report: the tag team that kept its title under falling confetti, how it ended and what sportst had said, how long each team before them held the belts, and the rest of the night](screenshots/wwe-match-report.png) |

| AEW: Champions | WWE: The Road | AEW: a wrestler's Spotlight (enter) |
| --- | --- | --- |
| ![AEW's Champions: ten belts on their wall with who holds each and for how many days, and the world champion large beside them with the reign in numbers and the next challenger](screenshots/aew-champions.png) | ![WWE's The Road: a road at night with a board for every SmackDown and Raw along it, 37 days to go, and the lit arena of the Royal Rumble at its end](screenshots/wwe-the-road.png) | ![A wrestler's Spotlight in AEW: the portrait at full height, the year's record, seven attributes out of 99, the finishers, whom she met most and the last matches one by one](screenshots/aew-spotlight.png) |

| WWE: Ringside (Z) | WWE: Pick Your Corner (M) | AEW: Showtime, the Overview (T) |
| --- | --- | --- |
| ![WWE's Ringside: the ring from the stands with the title match's two teams on the screens over it, the winner and the time along the foot, and the whole card at the side](screenshots/wwe-ringside.png) | ![WWE's Pick Your Corner: the roster's portraits in rows with their ratings, two wrestlers in the corners with their bars, and sportst's call if they met](screenshots/wwe-pick-your-corner.png) | ![AEW alone on the Overview, Showtime: the next show's main event with the champion and the challenger, when it starts, the rest of the card, every champion with the days they have held the title, and the next big night](screenshots/aew-showtime.png) |

| F1: a driver's page | NASCAR: a driver's page | Golf: a player's season (PgDn twice) |
| --- | --- | --- |
| ![F1's Standings: the champion in full beside the drivers and the constructors in order, on one screen: his photo and who he is with his team's car in the top right corner, the season's numbers, every finish as a column beside his points against the runner-up's, against his teammate in rows of lamps, his career, and every round's grid, finish and points](screenshots/f1-driver-profile.png) | ![NASCAR's Standings: the Cup champion in full beside the Chase's sixteen and who missed it, on one screen: his photo and who he is, the car's photo small in the top right corner, the season's numbers, every finish as a column beside his driver rating race by race, his career, and every race's start, finish, laps led and rating](screenshots/nascar-driver-profile.png) | ![Golf's Standings: the FedExCup with its lines at the top 30, 50, 70 and 100, beside its leader under Season: his photo, the season in tiles, his rank on tour in each part of his game, his last events and his career](screenshots/golf-player-profile.png) |

| Tennis: a player's page (PgDn twice) | The Premier League's table (PgDn twice) | The NWSL's playoffs |
| --- | --- | --- |
| ![Tennis's Rankings: the ranking with its lines beside the world No. 1 in full: the photo, the ranking around them, the career, the Grand Slams, doubles and the team cups](screenshots/tennis-player-profile.png) | ![The Premier League's Standings, the tables behind the Cut Line and The Whole League: the table, the Golden Boot and attack against defence, drawn, beside the leader's overview and the season so far in columns](screenshots/premier-league-standings.png) | ![The NWSL's playoffs on Center Stage: three rounds from both sides, the trophy, Kansas City the champion with everyone it beat, and the final's goals along the foot](screenshots/nwsl-playoffs.png) |

| Racing Results: every number (PgDn) | Golf: a tournament (PgDn twice) | Tennis: a tournament (PgDn twice) |
| --- | --- | --- |
| ![The second page of the racing Results styles, the Abu Dhabi Grand Prix: every driver's laps, best lap, qualifying and stops, everybody's place lap by lap, who led how many laps and the season's races](screenshots/f1-results.png) | ![Golf's Schedule tab: the season beside this week's tournament: its story, the course's facts (m draws its map, large), the scorecard, the leaderboard and its champions](screenshots/golf-tournament.png) | ![Tennis's Schedule tab: the year beside a tournament in full: its venue's photo beside its facts, the final and the semifinals, how the seeds did, its past champions and who has won it most](screenshots/tennis-tournament.png) |

| NASCAR: a track's map (m) | F1: a circuit's map (m) | Golf: a course's map (m) |
| --- | --- | --- |
| ![NASCAR's track pop-up, the Schedule tab grey behind it: the picked race's track from above as large as the screen allows, its turns numbered, its start line and the way they go, and the lap, the race, its stages, the banking, the surface and the year it opened under it](screenshots/nascar-track-map.png) | ![F1's circuit pop-up: the picked round's circuit, Yas Marina, its map from Wikipedia as large as the screen allows on a light plate, the lap, the race, the lap record and when it opened under it, and the map's file on Wikimedia Commons](screenshots/f1-circuit-map.png) | ![Golf's course pop-up: a tournament's course drawn from OpenStreetMap as large as the screen allows, every hole numbered in a badge ringed in its par's colour, greens flagged, bunkers, water, trees and cart paths, a compass and a scale](screenshots/golf-course-map.png) |

| College hockey: the shot map | College hockey: every table (PgDn) | College hockey: the playoffs |
| --- | --- | --- |
| ![College hockey's Plays tab: the scoring summary over the shot map in a box of its own as wide as the left pane, beside the shots by period and the penalties](screenshots/college-hockey-plays.png) | ![College hockey's Standings, the plain tables behind the styles: every conference on one screen, two to a row](screenshots/college-hockey-standings.png) | ![College hockey's Playoffs tab as Center Stage in December: the sixteen the NPI would pick, in four regionals, each team's chance, who is likeliest to win it and the first ones out](screenshots/college-hockey-playoffs.png) |

| Roster (M): The Locker Room, football | Roster: The Depth Chart, basketball | Roster: The Depth Chart, hockey |
| --- | --- | --- |
| ![An NFL team's Roster in The Locker Room style: everybody's jersey hanging in a stall along two walls by position, the starters' stalls lit, tags for who is hurt or on the practice squad, and between the walls the picked quarterback's stall open, with a large photo, the season's numbers and their place in the league, the last games, the seasons and the awards](screenshots/roster-locker-room.png) | ![An NBA team's Roster in The Depth Chart style: the five starters in their photos at their places on the team's court, who comes next under each, and at the right the picked player's card with everybody at that place in order](screenshots/roster-depth-chart-basketball.png) | ![An NHL team's Roster in The Depth Chart style: the first line, the first pair and the goalie at their places on the ice, the other lines and pairs under each, tabs for the power play and the penalty kill, and the picked player's card at the right](screenshots/roster-depth-chart-hockey.png) |

| Roster: the player card (enter), the NBA | The player card, men's college basketball | The player card, women's college basketball |
| --- | --- | --- |
| ![An NBA player's card on the Roster: the photo in a frame of the metal the season is worth, with the overall rating, the kind of player and the season's numbers under it, twenty-one attributes in six groups, six badges, the hot zones of the last ten games on the court, the last games, the seasons and the awards, the points game by game, and at the left the team with everybody's rating](screenshots/roster-player-card.png) | ![The same card for a player of the men's college team at the top of the Cut Line, in the school's colour with its retro logo, set beside the country's regulars](screenshots/roster-player-card-cbb.png) | ![The same card in women's college basketball, for the player with the team's highest rating](screenshots/roster-player-card-wcbb.png) |

| The player card, football | The player card, hockey | The player card, baseball |
| --- | --- | --- |
| ![An NFL running back's card on the Roster: his photo at night on the team's field with his name in slanted letters, the overall rating on a crest, five abilities on hexagons, the ratings in rows by group, the season's numbers, a map of where his runs and the throws to him went in the last ten games, the last games, the seasons and the awards, and along the foot the team position by position with everybody's rating](screenshots/roster-player-card-football.png) | ![An NHL defenseman's card: the bench down the left with everybody's rating on a puck, the player on the ice with his rating in a ring, his badges as pucks, the shape of his game as a web, the rink with his season's shots by part of the ice and the ratings in columns](screenshots/roster-player-card-hockey.png) | ![An MLB hitter's card: the photo in his ballpark in a metal frame with the rating on home plate, the season on a green scoreboard, the attributes as bars from blue to red, the strike zone with his average in each part of it, where his hits go, and at the right the team by lineup, bench, rotation and bullpen](screenshots/roster-player-card-baseball.png) |

| The Premier League: a match's plays | NASCAR: a car's photo (m) | A team's page: On Deck (Y) |
| --- | --- | --- |
| ![The Premier League's Plays tab: a match's last events over its momentum minute by minute, the xG race shot by shot and each starter's average position on the ball, the teams' shapes on the pitch](screenshots/premier-league-plays.png) | ![NASCAR's car pop-up: the picked driver's car, the champion's No. 5 Chevrolet, in the photo from his Wikipedia article as large as the screen allows, who he is over it, his season under it, and the photo's file on Wikimedia Commons](screenshots/nascar-car.png) | ![A team's page in the On Deck style: five decks of cards on a stage in the team's colour, here its stars: the picked player on top in the light with his photo, his points a game and four more numbers, the next cards waiting on both sides and the whole deck in a row along the foot](screenshots/team-page-on-deck.png) |

| Settings: the Control Room | The Control Room: a colour scheme | The Control Room: the CRT's phosphor |
| --- | --- | --- |
| ![The Settings tab as a control room, the NFL: two monitors with the Scouting tab as it is and as the next press makes it, a prompter that says what the setting does, a lamp for each source, and under them the desk with every setting as a lit button, switch, knob or fader](screenshots/settings-control-room.png) | ![The Control Room in the NHL with the colour scheme picked: the rail and a game on the monitors in the scheme that is on and in the next one](screenshots/settings-colour-scheme.png) | ![The Control Room in F1 with the CRT's phosphor picked: the Race tab on the monitors in its own colours as it is and in green as the next press makes it, and what does nothing in racing gone dark on the desk](screenshots/settings-crt-phosphor.png) |

| Boxscore before a game: Starting Lineups | Game Stats before a game: The Weigh-In | A day without games: Next Up |
| --- | --- | --- |
| ![The Boxscore before a game, Starting Lineups: the Pistons at the Bulls half an hour before the tip, both fives at their places on the Bulls' floor with their photos, numbers and averages, the start counting down in light bulbs, the benches and who is out at the sides, and between them the picked player's season with his last five games](screenshots/boxscore-starting-lineups.png) | ![Game Stats before a game, The Weigh-In: each side's best player on its colour, twelve numbers of both teams down the middle with their places in the league, the better one lit in its team's colour, a row of lamps that counts who leads, and under them who carries each side and its last ten games](screenshots/game-stats-weigh-in.png) | ![The Scoreboard of a day without games, Next Up: the NFL's next game as a poster, the Ravens at the Bengals on New Year's Eve, both sides' best players and logos, the start, the channel and the stadium, the days left in lamps, the line, the total and both chances](screenshots/scoreboard-next-up.png) |

| Overview: The Full Slate (PgDn) | Boxscore: Player Poster (PgDn) | Plays: The Drive Chart (PgDn) |
| --- | --- | --- |
| ![The Overview's second page, The Full Slate: every game of the day, a band a league and a card a game in both teams' colours with its start, channel and line, seven days along the top with how many games each has, and the picked game as a poster at the right with the line, the chance and its leaders](screenshots/overview-full-slate.png) | ![The Boxscore's second page, Player Poster: the best player of an NBA game as large as the page, his 27 points in gold beside his rebounds, assists and shooting, the season's averages with their places in the league, and a bar for each of his last twelve games over the opponents' logos](screenshots/boxscore-player-poster.png) | ![The Plays tab's second page, The Drive Chart: every drive of the Bills at the Broncos as an arrow on the field from where it began to where it ended, with its plays, its yards, how it ended and the score after it, the drive that won it at the right with its plays and its receiver's photo, the plays that swung the game most, and the chance to win along the foot](screenshots/plays-drive-chart.png) |

| Betting: The Card | Betting: Three for Three (V) | Scoreboard: Top Billing (PgDn) |
| --- | --- | --- |
| ![The Betting tab as The Card: college football's bowls, a ticket a game in its two teams' colours with the start, the channel, both logos, the spread under each side and the total between them, along each foot the team sportst expects to win with its chance and, in gold, the one bet it likes](screenshots/betting-the-card.png) | ![The Betting tab's results as Three for Three: an NBA night without a bet, so each card is a read of sportst's, asked whether it called the winner, was nearer than the books and led most of the way, in a gold frame for all three and a silver one for two, the game minute by minute as bars, and the books' own day beside them](screenshots/betting-three-for-three.png) | ![The Scoreboard's second page, Top Billing: a week of the NFL, the best game on now as the poster with its score and clock, the next three games as plates, the rest as numbered tiles and the four finals along the foot](screenshots/scoreboard-top-billing.png) |

| Playoffs: The Gauntlet (PgDn) | Game Stats: Out of 99, football (PgDn) | Game Stats: Out of 99, basketball (PgDn) |
| --- | --- | --- |
| ![The Playoffs tab's second page, The Gauntlet: the Chiefs' road to the title, their chance to win it all in gold, a column a round with the chance to come through it, the likeliest opponent and the chance to beat them, the next two it could be, and the whole field along the foot](screenshots/playoffs-the-gauntlet.png) | ![Game Stats' second page, Out of 99: an NFL game with both teams rated overall, on offense and on defense for that game, five players a side with their photos, their lines and a rating each, and 23 numbers a team with the season's average and the rating beside each](screenshots/game-stats-out-of-99.png) | ![Out of 99 for an NBA game: the five best of each side by game score, and shooting, threes, points in the paint, rebounds, steals and blocks, each against an average game this season](screenshots/game-stats-out-of-99-basketball.png) |

| Standings: The Whole League (PgDn) | Rankings: Every Ballot (PgDn) | Stats: The Player Board (enter) |
| --- | --- | --- |
| ![The Standings' second page, The Whole League: the NBA's six divisions at once, each leader a poster with its best player, its streak and its lead, the other teams plates in their colours with their record, margin and streak and what they are in line for](screenshots/standings-whole-league.png) | ![The Rankings' second page, Every Ballot: college football's AP Top 25, Coaches Poll and Playoff committee ranking side by side, each school on its colours with a line from its place in one to its place in the next, and the picked school as a poster with its place in each and its next game](screenshots/rankings-every-ballot.png) | ![The Stats tab with a team opened, The Player Board: the Celtics, a column a player under his photo and a row a number, every number on a square coloured by how it stands in the league, gold for the top ten, then green, dark and red, and the picked number in words along the foot](screenshots/stats-player-board.png) |

| Race: The Finishing Order (PgDn) | Racing Standings: The Paddock (g) | Betting: Title Shot (o) |
| --- | --- | --- |
| ![F1's Race tab one page further, The Finishing Order: the Abu Dhabi Grand Prix, a line a car in its team's colours with its gap to the winner as a bar, where it started, the places it gained and its points, beside the circuit in neon, the winner's car and who has won there most](screenshots/race-finishing-order.png) | ![F1's Standings on g, The Paddock: the constructors strung out by their points, each team's car as far along its lane as its points take it, its two drivers with theirs, and the leader as a poster with its car, its drivers and how far clear it is](screenshots/standings-paddock.png) | ![Title Shot, the title odds on o, as a window over the Betting tab: college football's last eight, each team's best player as large as its chance to win the championship, the chance and the price on a plate in its colours, and along the foot the picked team's next game with each side's chance](screenshots/betting-title-shot.png) |

| Golf: Hole by Hole (PgDn) | Tennis: Every Court (PgDn) | Olympics: Medal Night |
| --- | --- | --- |
| ![Golf's Leaderboard one page further, Hole by Hole: The Open's last round, a row a golfer and a square a hole, green for a birdie, gold for an eagle and red for a bogey, how the whole field played each hole along the foot, and the winner at the right with his four rounds, all 72 holes and his week in numbers](screenshots/golf-hole-by-hole.png) | ![Tennis's Matches one page further, Every Court: Wimbledon from the last sixteen to the semifinals, every match a court with a half in each player's country's colours and the sets between them, the final as a poster at the right and the first eight seeds' weeks along the foot](screenshots/tennis-every-court.png) | ![The Olympics as Medal Night, the Results tab: the men's downhill at Milano Cortina 2026, the three medalists on the podium with their photos and times, the winning time in light bulbs, beside it the race as if all had started together, each skier as far back as his time, and the sport's other events along the foot](screenshots/olympics-medal-night.png) |

| The Tunnel: the league picker (P) | The League Wall: conferences (c) | Olympics: the medals |
| --- | --- | --- |
| ![The league picker, The Tunnel, as a window over the Scoreboard, which is grey while it is open: the NFL picked, its stadium at night dressed for its next game, both teams' logos and the league's over it, the two teams with their records and when they play under them, and every league along the foot, the ones between two seasons in a strip of their own with the day they are back](screenshots/league-tunnel.png) | ![The conference picker on The League Wall, a window over the Standings: college football's conferences as tiles in their colours, each with its logo and how many teams it has, the whole league and the Top 25 first, and along the foot the picked one's teams with their records](screenshots/conference-wall.png) | ![Medal Night's Medals tab: the table of Milano Cortina 2026 as a wall of flags, the first three teams as posters with their gold, silver and bronze medals, every other team a tile with its place, its medals and its total](screenshots/olympics-medals.png) |

| Help: The Keyboard (?) | Info: The Tags (i) | Settings: The Credits |
| --- | --- | --- |
| ![Help as The Keyboard, a window over the Scoreboard, which is grey while it is open: its keys lit and named on a keyboard, coloured by what kind of key each is, and under them what the pressed key, Y, does in the words of the list of keys, with what the mouse does on that screen](screenshots/help-keyboard.png) | ![Info as The Tags over The Whole League: a gold box for each part of the page, with a line to it and a frame round it; what the boxes point at is in its colours, all the rest in greys](screenshots/info-tags.png) | ![Settings' credits as The Credits, a window over the tab: a plate for every source sportst asks, with a lamp on those asked in this run, for what comes inside sportst and for the software it works with, and beside them the picked source with what sportst shows of it, its terms and how it answered in this run](screenshots/settings-credits.png) |

## Contents

1. [What it does](#1-what-it-does)
2. [Install](#2-install)
3. [The leagues](#3-the-leagues)
4. [The league picker](#4-the-league-picker)
5. [The Olympics](#5-the-olympics)
6. [The screens](#6-the-screens)
7. [Scouting reports](#7-scouting-reports)
8. [The Stats tab, Top 25 and conference filters](#8-the-stats-tab-top-25-and-conference-filters)
9. [The Betting tab and value picks](#9-the-betting-tab-and-value-picks)
10. [Baseball: the Plays screen](#10-baseball-the-plays-screen)
11. [Basketball: the shot chart](#11-basketball-the-shot-chart)
12. [Playoffs](#12-playoffs)
13. [Betting lines and upset watch](#13-betting-lines-and-upset-watch)
14. [Colours and logos](#14-colours-and-logos)
15. [Favorites](#15-favorites)
16. [Keys](#16-keys)
17. [Config](#17-config)
18. [Command line](#18-command-line)
19. [Troubleshooting](#19-troubleshooting)
20. [Where the data comes from](#20-where-the-data-comes-from)
21. [Privacy and API keys](#21-privacy-and-api-keys)
22. [Notes if you want to extend it](#22-notes-if-you-want-to-extend-it)
23. [License, credits and disclaimers](#23-license-credits-and-disclaimers)

## 1. What it does

- **Twenty-four leagues and sports:** NFL, college football, NBA, WNBA, men's and women's college basketball, NHL, AHL, men's college hockey, MLB, Minor League Baseball (Triple-A to Single-A), college baseball, college softball, Major League Soccer, the NWSL, the Premier League, F1, NASCAR (the Cup, O'Reilly Auto Parts and Truck Series), PGA Tour golf, ATP and WTA tennis, WWE and AEW, and the Winter and Summer Olympics (section 3).
- **What to watch.** The Overview opens on The Main Event: the one game, race, tournament or match of every sport that matters most right now, on a poster with both sides' best players and the reason on a gold ribbon. Under it a tile for each of your teams, drivers and players, with the game they are in, or how the last one went and when the next one is, and tiles for the next best things on; pick one and the poster is its own. One key gives a league the page to itself.
- **Your teams first.** They count for more everywhere, and lists behind The Main Event have a card for each, with its latest result and next game, over every league's games today. The Favorites tab hangs a banner for each of them, drivers, players and nations too, round a scoreboard with the picked one's season.
- **Every game.** A Scoreboard in three styles to pick from (Y) for every sport and league: Square Off, a card a game in both teams' colours; The Jumbotron, the picked game on an arena's big board and the others down its sides; and Home and Away, a line a game with the scores meeting in the middle. Live scores and clocks, line scores, box scores with a card for any player, a Tale of the Tape (every number side by side, a lamp for whoever won it, each side's four best with their photos and how the game swung), and every play of the game, drawn on its own field, set out from left to right or kept by hand in a notebook, with the drives, every shot on the rink, the pitches in the strike zone and a to-scale shot chart behind them. Pick a scoring play to hear its clip with the broadcast call; the whole game's highlights play in a card on the screen.
- **One page further.** Behind most styles is a second page drawn as large, one PgDn away, and the plain lists and tables come after it: The Full Slate (a week of every league's games), Top Billing (the week's games by how good the two teams are), a Player Poster, Out of 99 (both teams rated for the one game), The Drive Chart, The Whole League, Every Ballot, The Gauntlet (one team's road to the title, round by round), The Finishing Order, golf's Hole by Hole and tennis's Every Court. Before a game starts the Boxscore has the Starting Lineups and Game Stats The Weigh-In, and on a day without games Next Up puts the league's next one on a poster with a countdown.
- **The Game Center (Z).** Any game full screen and live, in three styles to pick from (Y) for every sport and league. Under the Lights puts you in the stands at night: the field, court, ice, pitch or diamond as wide as the screen, with every drive, shot, goal and hit drawn where it happened and the players' photos on it, under both teams' scores and the clock in light bulbs. Broadcast and Square cards set the same game out in parts: the drive chart, the shot charts, the timeline, the win probability, the numbers. A scoring team's logo glows, a player's new numbers light up, new shots blink, and the mark of the team with the ball pulses. On an Olympic event, the podium.
- **Before every game,** a scouting report: the line, ESPN's predictor, the weather, form, leaders, injuries, news you can read in full, and every season stat side by side with the matchup edges called out.
- **Every league:** a Stats tab in three styles (every stat of every team on one big board, each sport with a set of its own; the leaders on trading cards; one team in power meters), each team's players, standings that open on who would get in if the season ended today, with every conference and division on a page of its own, the picked team in its stadium beside the table in the teams' colours, the playoffs on one stage, the bracket closing in on the league's own trophy with every team's chance (or the odds, or the score) on it, with the championship odds behind it, and filters by conference, division and the Top 25.
- **Every team:** a team page in two styles to pick from (Y): Full House, its own stadium or arena (in a photo of your own, if you keep one) with the next game, the table, its best players and every game of the season in front of it, and On Deck, five decks of cards to flip through (games, months, rivals, stars, numbers); and its Roster (M) in two more: The Locker Room, everybody's jersey in a stall with the picked player's open in the middle, or The Depth Chart, the starters at their places on their own field, court, ice, pitch or diamond with who is next under each; behind both every player's season as ratings to 99, on a card in the manner of the sport's video games.
- **Basketball** in the manner of a basketball video game: the NBA, the WNBA and both college leagues open in Hardwood, thirteen pages in a dark arena with the players cut out in their teams' lights, a rating for every team and every player, a grade for every game anybody plays, and the floor itself under the shots (section 11). One key has the styles of the other sports instead.
- **College rankings:** every ranked team of a college sport as a card, five to a row, beside a poster of the picked one: its place in every poll and computer ranking and in each week's poll, its last game and the next, and its best players.
- **Betting:** every sportsbook's line (averaged, the best price, or one book) and the Kalshi and Polymarket exchanges' prices, the public's bets and money, line moves, Kalshi's price, sportst's own projection (a fair line from the books and the exchanges, moved by ESPN's predicted margin and adjusted ratings only as far as each has earned on past games, and by what still moves a line before the close: rest, back-to-backs, the wind at the start and the news) with value picks rated out of five stars at one of three levels of aggressiveness (Baseline, More aggressive, Most aggressive), an edge too big to trust checked against the news and no bet against a line on the move, the day's finals graded on sportst's own pre-game picks, which it reads for every game while it runs or from cron (had you bet them, won or lost, by how much and how each settled), each pick measured against the closing line with sportst's track record kept, and Ask Kim ($) for the week's three best bets; every game a ticket in its teams' colours with sportst's own word along its foot (The Card), every bet a card once it is over, asked whether it won, beat the close and was in front (Three for Three); and behind them five styles to pick from (Y) for every sport and league: the Ledger, the Face-off, the Bet slips, the Stadium board and the Report.
- **Game day:** every league's scores a page at a time (Around the Leagues on the rail, the BottomLine ticker in the Classic layout), a live wire of goals, runs, touchdowns and upsets as they happen, score alerts and a flashing banner when your teams score, a calendar of the month with every day's games, and the mouse.
- **Racing, golf and tennis:** F1's and NASCAR's race weekends session by session (NASCAR's own live timing while a session runs) in three styles to pick from (Y: Victory Lane, Trackside with every car on the track and the race to play back, or The Lap Chart), the season's calendar in three (Y: The Neon Wall, The World Tour or The Race Program), every race's results in three (Y: Photo Finish, The Big Board or The Pylon), both championships with the points still to race for, the circuit or track of the weekend and who has won there (a circuit's or track's map large in a pop-up of its own), each race lap by lap (who led, the safety cars and cautions) and F1's tyre strategies, and every driver in full: photo, car (large in a pop-up of its own), season charts and career; golf's leaderboard with the cut line, every player's scorecard hole by hole, the schedule with each tournament in full (its course drawn from the map, its card, its champions), the FedExCup and the season's numbers, with each golfer's photo, season and rank in every part of his game; tennis's matches, each tournament's draw as a bracket, the year's calendar with each tournament in full (its venue's photo, the final, how the seeds did, its champions), and the rankings with each player's photo and career. Golf and tennis come in three styles to pick from (Y): The Contenders, The Old Club and The Grounds. Kalshi's markets on each, and your drivers and players starred everywhere (section 6).
- **Pro wrestling:** WWE and AEW in the manner of a wrestling video game: fifteen screens with the wrestlers' own portraits and the real belts, from a show's card to the ring it is fought in, the champions and every reign of a title, the rankings, sportst's call for every match, the road to the next big night and a page for everybody on the roster. No result shows before its show has been on (section 6).
- **Football like a football video game:** the NFL and college football have ten screens of their own, with slanted panels in the teams' colours, the stadium at night and a rating out of 99 for every team and player: the game of the week, the week's kickoffs, each unit against the one that has to stop it, the game ball, every play drawn up as it was run, who leads each division, the Top 25, and both line-ups on the field with their photos. The styles of every other sport are one key away, Y (section 6).
- **Hockey like a hockey video game:** the NHL, the AHL and men's college hockey have nine screens of their own, with the players cut out of their photos on the ice, plates in the teams' colours and ratings out of 99: the game of the day, each attack against the goalie it will face, the three stars, every shot on the rink, the goals one by one, who would be in the playoffs, the betting line, the live game and the four lines. The styles of every other sport are one key away, Y (section 6).
- **Baseball like a baseball video game:** MLB, the Minors, college baseball and college softball have screens of their own, a ballpark at night in the clubs' colours with ratings out of 99: the game from behind the plate with every pitch where it crossed it, the two starters face to face, both line-ups with every at-bat, where each ball went, the races for first place, October's bracket, the best bets and the nine at their places on the field. The styles of every other sport are one key away, Y (section 10).
- **The Olympics:** the team tournaments look like the pro leagues; every other sport is Medal Night, from Wikipedia: a tile for every medal event with its three medalists, the podium over the final as it was run, jumped or scored, the medalists' faces, and the medal table in flags.
- **The look:** the Clubhouse layout, a rail of screens, leagues and scores down the left, compact or expanded, each panel under a label instead of in a box, cream and mint on near-black with hairline meters; or the Classic layout's boxes. Every team in its colours, team badges like a 1980s TV score bug, the Clubhouse's own colours, four retro broadcast colour schemes or twenty-nine team themes in a team's own colours (the Phoenix Suns' with a sunset gradient), meters like an old stereo's LED level meter if you like, and CRT mode. In Kitty, Ghostty or WezTerm, real logos, photos and pictures of the courts, rinks and charts (section 14).
- **Settings** in one place: the Control Room, a desk with every option on it, changed while the app runs, under two monitors that show what you have and what the next press gives you, and a lamp for how every data source is doing. Every screen also prints as plain text for scripts (section 18), the keys for the screen in front of you are always on the bottom line, and ? draws them on a keyboard that says what each one does.

## 2. Install

About five minutes. Every command is typed into a terminal window; lines starting with # are comments.

### What you need

**Linux, macOS, or Windows 10 or 11.** The same file runs on all three: where Python's curses is missing (Windows) or too old (macOS), sportst draws the screen itself with escape codes. See "On macOS" and "On Windows" below.

**Python 3.9 or newer.** Check with `python3 --version`. If it is missing:

```
sudo apt install python3        # Debian, Ubuntu, Linux Mint
sudo dnf install python3        # Fedora
sudo pacman -S python           # Arch
brew install python             # macOS with Homebrew
```

**A terminal with UTF-8 and at least 256 colours:** any modern Linux terminal (GNOME Terminal, Konsole, Tilix, Kitty, Alacritty, WezTerm, xterm), macOS's Terminal or iTerm2, or Windows Terminal. The minimum size is 50 columns by 10 rows; 110 columns gives the side-by-side panes and about 190 fits everything at once. Kitty, Ghostty and WezTerm (with its Kitty graphics on) also show pictures (section 14).

**An internet connection.** Nothing is downloaded at install time; the scores are fetched while it runs.

**Optional, for clips:** a media player that can play a web address: mpv (recommended), ffplay (part of ffmpeg) or VLC. Without one, clips open in your browser.

```
sudo apt install mpv            # Debian, Ubuntu, Linux Mint
sudo dnf install mpv            # Fedora
sudo pacman -S mpv              # Arch
brew install mpv                # macOS with Homebrew
winget install mpv-player.mpv   # Windows
```

**Everything at once (Linux Mint, Ubuntu, Debian):** Python, curl, the three players (mpv, ffmpeg, VLC), xdg-utils (which opens stories and clips in your browser) and Kitty, for the pictures. Ghostty shows the pictures too; it is not in Mint's own software sources, so install it from [ghostty.org](https://ghostty.org/download) if you want it.

```
sudo apt update && sudo apt install -y python3 curl mpv ffmpeg vlc xdg-utils kitty
```

### Step 1 - Get the file

Save the file called sportst, the whole program, somewhere such as your Downloads folder. Go there and check that it is the right file (the first line names Python) and intact (the second command prints nothing if it is):

```
cd ~/Downloads
head -1 sportst                 # #!/usr/bin/env python3
python3 -m py_compile sportst
```

### Step 2 - Try it without installing (optional)

```
python3 sportst --scores        # prints today's NFL slate and exits
python3 sportst                 # the full-screen app; Q quits
```

### Step 3 - Install it for your user

This puts it in ~/.local/bin, the usual place for your own programs. No sudo needed:

```
mkdir -p ~/.local/bin
cp sportst ~/.local/bin/sportst
chmod +x ~/.local/bin/sportst
```

### Step 4 - Make sure your shell can find it

```
echo "$PATH" | tr ':' '\n' | grep -x "$HOME/.local/bin"
```

If that prints the folder, skip to step 5. If it prints nothing, add it with the lines for your shell (`echo $SHELL` tells you which), then reopen any other terminal windows:

```
# bash - the default on most Linux systems
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

```
# zsh - the default on macOS
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

```
# fish
fish_add_path ~/.local/bin
```

### Step 5 - Check it and run it

```
sportst --version               # sportst 8.75.3
sportst --scores -L nba         # plain text: a quick network check
sportst                         # the app
```

Inside the app, ? lists the keys, P picks a league and Q quits.

### Step 6 - Check your font (optional, one minute)

Badges, Kim's portrait, the meters, the shot chart and logos drawn in blocks use block and braille characters, which almost every Linux and macOS terminal draws. To be sure, run `sportst --logo-test`: it prints a team's badge, every meter look and a logo in five styles. If the badge, the meters and the first logo ("sextants") look clean, you are done. If a logo shows empty boxes, put the sharpest style that does draw in the config file (step 7); the meters follow it too:

    "logo_art": "quadrants"

If the basketball shot chart shows boxes where the court lines should be, add:

    "court_lines": "dots"

### Step 7 - Settings (optional)

sportst runs with sensible defaults and no config file. `sportst --write-config` creates `~/.config/sportst/config.json` with every setting at its default, to edit with any editor (`nano ~/.config/sportst/config.json`); section 17 explains every setting. Favorites are picked in the app and saved to the same file.

### Installing for every user instead

```
sudo install -m 755 sportst /usr/local/bin/sportst
```

Each user still gets their own settings and favorites.

### On macOS

Everything above works as written in Terminal, iTerm2, Kitty or Ghostty; zsh is the default shell, so step 4 is the zsh lines. Python 3 comes with Apple's command line tools (`xcode-select --install`), from Homebrew (`brew install python`) or from python.org. For the pictures and the CRT glass use Kitty (`brew install --cask kitty`) or Ghostty (`brew install --cask ghostty`), where sportst looks exactly as it does on Linux. Apple's Python and Homebrew's bring a curses too old to tell the mouse wheel's two directions apart, so with them sportst uses its own screen code (Settings → About sportst → System says "sportst's own curses"); python.org's has a newer one, which it uses. Terminal and iTerm2 show the text version. Settings → Display → Terminal font finds the installed fonts through fontconfig's fc-list, which macOS does not have (`brew install fontconfig` adds it); without it the row says so, and the terminal's own settings change the font. Clips and highlights: `brew install mpv ffmpeg`; VLC's app is found too.

### On Windows

Either sportst's own window, ready to run, or the sportst file in Windows Terminal.

**sportst's own window** is a folder that needs nothing installed. Its sportst.exe opens sportst in a window of its own that looks as it does in Kitty on Linux, pictures, rounded chips and CRT glass included: inside, it is WezTerm (a terminal) set up for sportst, with its own copy of Python. It needs 64-bit Windows 10 (version 1809 or newer) or Windows 11, and draws with whatever graphics the PC has.

1. On this repository's GitHub page, click Releases, and under the newest release's Assets download the zip whose name begins with sportst-windows (about 60 MB).
2. Right-click the zip, Extract All..., Extract.
3. Open the sportst-windows folder and double-click sportst.exe. The first time, Windows may say it protected your PC, because the program is new and not signed: click More info, then Run anyway. The first start takes a few seconds longer than the ones after it.

Q quits and closes the window. Ctrl+= and Ctrl+- make the text bigger and smaller (Ctrl+0 resets it), Alt+Enter or F11 is full screen, Ctrl+Shift+C and Ctrl+Shift+V copy and paste, and every other key goes to sportst. To open on a league, make a shortcut to sportst.exe and add, say, `-L nhl` after its Target. Settings and favorites live in your user folder (as below), so to upgrade, delete the sportst-windows folder and unzip the new one in its place. README.txt in the folder lists what else is in it, and `licenses` holds the licences of WezTerm, Python and the rest.

**The sportst file in Windows Terminal.** Python on Windows has no curses module, so sportst brings its own, using only what comes with Python.

1. Install Python 3.9 or newer from python.org (tick "Add python.exe to PATH"), from the Microsoft Store, or with `winget install Python.Python.3.12`.
2. Use Windows Terminal (built into Windows 11; from the Microsoft Store on Windows 10). The old console window works too, with fewer colours.
3. Save sportst in a folder of your own, such as `C:\Users\YOU\sportst`, and run it there:

```
cd $HOME\sportst
py sportst --version            # sportst 8.75.3
py sportst --scores -L nba      # plain text: a quick network check
py sportst                      # the app; Q quits
```

4. To type just `sportst` from anywhere, put a one-line launcher, sportst.cmd, beside it and add the folder to your PATH (Settings, System, About, Advanced system settings, Environment Variables):

```
@py "%~dp0sportst" %*
```

Settings and favorites go in `C:\Users\YOU\.config\sportst`, the cache in `C:\Users\YOU\.cache\sportst`. Clips and highlights play through mpv (`winget install mpv-player.mpv`), ffplay (`winget install ffmpeg`) or VLC (`winget install VideoLAN.VLC`), or open in your browser. Windows Terminal does not show Kitty-protocol pictures, so the logos, rink, court, diamond and strike zone are drawn in text, and CRT mode has its colours, trails, burn-in and sweep but not the glass; sportst's own window shows all of it. If a logo or a meter shows empty boxes, the font lacks the sextant characters: set `"logo_art": "quadrants"` (step 6) or use Cascadia Code 2404 or newer.

Another way to the full picture is the Linux version in WSL 2 with Kitty: in PowerShell as administrator run `wsl --install` (then restart); in the Ubuntu window run `sudo apt install kitty python3`, start `kitty` (Windows 11 shows Linux windows on its own desktop) and follow the Linux steps inside it. To copy the file in from Windows: `cp /mnt/c/Users/YOUR-WINDOWS-NAME/Downloads/sportst ~/`

### Upgrading from an earlier version (for example 8.75.2 to 8.75.3)

An upgrade only swaps the program file; your settings and favorites in ~/.config/sportst are not touched.

1. Quit sportst (Q) in every terminal window.
2. Find the old copy, note its version and remove it, then make the shell forget its location:

```
command -v sportst              # usually /home/YOU/.local/bin/sportst,
                                # or /usr/local/bin/sportst for a system-wide install
sportst --version               # e.g. sportst 5.5.0
rm ~/.local/bin/sportst         # system-wide instead: sudo rm /usr/local/bin/sportst
hash -r                         # bash and zsh; fish needs nothing
```

3. Install the new file from the folder you saved it in, and check it (the first line adds any of the optional apps you are missing, and changes nothing if you have them all):

```
sudo apt update && sudo apt install -y python3 curl mpv ffmpeg vlc xdg-utils kitty
cd ~/Downloads
python3 -m py_compile sportst   # prints nothing if the file is intact
cp sportst ~/.local/bin/sportst
chmod +x ~/.local/bin/sportst
# system-wide instead: sudo install -m 755 sportst /usr/local/bin/sportst
sportst --version               # sportst 8.75.3
```

4. Optional: clear the cache. Nothing in 8.75.3 needs it, but it is safe: logos, photos and Olympic pages are simply fetched again. (8.58.0 keeps the team stats of MLS, the NWSL and the Premier League under a new name; the three `*-team-stats.json` files older versions left are not read any more, and clearing the cache removes them.) (8.57.0 reads the Olympic pages once more and keeps more of each under a new name; the copies older versions left in `~/.cache/sportst/wiki/` are not read any more, and clearing the cache removes them.) (Since 8.8.0 sportst deletes by itself the cut-out cars 8.7.0 kept for NASCAR, `nascar-car-*.json`.) `rm -rf ~/.cache/sportst`, or Settings → Actions → "Clear logo & page cache", which keeps your line history.

Settings from older versions carry over, and an old config's CRT levels are read onto today's scale, so the screen looks as it did. 6.15.0 changed the look a new install starts with (the Retro NBC Sports scheme on ink, logos in blocks, CRT mode on in colour): a config.json that sportst wrote keeps every setting it had, and one written by hand gets the new defaults only for what it leaves out. 8.0.0 changed it again: the Clubhouse layout, the Clubhouse colour scheme on its own ink (#0B0D11) and hairline meters. A config.json from 7.x that still has the old default look (Retro NBC Sports on its ink, LED meters) moves to the new one the first time 8.0.0 reads it; a scheme, background or meters you picked yourself stay as they are. Settings → Display → Layout → Classic brings back the tab bar and the boxes, with Colour scheme and Meters beside it. 8.52.0 opens the Game Center on its new style, Under the Lights, once: a config.json that sportst wrote moves to it whichever style it had (Y in the Game Center puts yours back, for good), and one written by hand keeps the style it names. 8.53.1 has three Game Center styles: one that names Standard or Focus, which are gone, opens it on Under the Lights. 8.54.0 draws a team's page in two new styles: one that had Focus on opens it as On Deck, every other as Full House. To go back, install the old file the same way; older versions ignore the settings they do not understand.

### Uninstalling

```
rm ~/.local/bin/sportst          # the program
rm -rf ~/.config/sportst         # settings and favorites
rm -rf ~/.cache/sportst          # cached logos, pages, lines
```

### Files it creates

| Path | Holds |
| --- | --- |
| `~/.config/sportst/config.json` | settings and favorite teams |
| `~/.cache/sportst/lines.json` | betting-line history |
| `~/.cache/sportst/places.json` | where each football venue's town is, from Open-Meteo's geocoder, for the weather at a game's start; looked up once each |
| `~/.cache/sportst/logos/` | team logos, fetched once each and kept ready to be shown (and a bigger copy for a terminal that shows pictures), players' photos (photo-*.png; the players of hockey's own look, golfers' and tennis players', with their flags, and the wrestlers' portraits and belts in players/, as are the photos of the teams' grounds, about 2 MB each, and the copies it keeps of your own), and the pictures in a college game's corner on the Scoreboard: conference and bowl logos, and trophies cut from your own photos (corner-*.png) |
| `~/.cache/sportst/wiki/` | Olympic results pages |
| `~/.cache/sportst/logos/story-*.png` | the photos of the news stories read as The Headline: the newest 24 MB of them, none older than three days |
| `~/.cache/sportst/ncaa-baseball-stats.json` and `ncaa-softball-stats.json` | college baseball's and softball's team stats from NCAA.com, kept for 12 hours |
| `~/.cache/sportst/ncaa-icehockey-men-stats.json`, `mls-team-stats.v2.json`, `nwsl-team-stats.v2.json` and `epl-team-stats.v2.json` | college hockey's, MLS's, the NWSL's and the Premier League's team stats, kept for 6 hours |
| `~/.cache/sportst/board-*.json` | The Stat Board's further stats, a file a league and source, kept between six hours and a day (an Olympic tournament's, once it is over, a month) |
| `~/.cache/sportst/tennis-atp-YEAR-calendar.json` and `tennis-wta-YEAR-calendar.json` | each tennis tour's year, kept for 6 hours (ESPN's own list runs to megabytes) |
| `~/.cache/sportst/golf-results-YEAR.v1.json`, `tennis-results-atp-YEAR.v1.json` and `tennis-results-wta-YEAR.v1.json` | how each tournament of the season ended, for golf's and tennis's styles; each asked for once |
| `~/.cache/sportst/rankings-cfb.json` (`-cbb`, `-wcbb`, `-chky`, `-cbase`, `-csoft`), `rankings-cbase-late.json` and `rankings-csoft-late.json` | every week of the season's polls, for Rankings, each asked for once; baseball's and softball's NCAA tournament after the regionals |
| `~/.cache/sportst/golf-course-*.json`, `golf-draw-*.png` and `golf-courses-YEAR.v1.json` | each golf course's map from OpenStreetMap where sportst does not carry it (kept a month), its drawing for the course's pop-up, and which of the season's courses are drawn |
| `~/.cache/sportst/wrestling.v1.json` | WWE's and AEW's shows, results, titles and rosters of the last fourteen months, so that only what is new is asked for |

sportst also reads `~/.local/share/sportst/trophies/`, where you can keep your own photos of the rivalry trophies, of the College Football Playoff's and of men's college basketball's championship trophy, and `~/.local/share/sportst/grounds/`, where you can keep your own of the teams' stadiums and arenas (both in section 14), and never writes there. If you set XDG_CONFIG_HOME, XDG_CACHE_HOME or XDG_DATA_HOME, those folders are used instead. Nothing else is written, except briefly in the temporary folder: while the game's highlights play in their card, their frames pass through it on the way to the terminal (which deletes each as it reads it) and mpv keeps a control socket there, both gone with the card; and sportst's own window on Windows keeps a one-line file there with the size of a character cell (sportst-cell-NUMBER.txt), deleted at the next start after that window has closed.

### If something goes wrong

- **"sportst: command not found"**: ~/.local/bin is not on your PATH yet. Do step 4, then open a new terminal.
- **"Permission denied"**: the file is not executable: `chmod +x ~/.local/bin/sportst`
- **"/usr/bin/env: 'python3': No such file or directory"**: Python is not installed (see "What you need").
- **"ModuleNotFoundError: No module named '_curses'"**: a version before 7.0.0 on Windows' own Python; 7.0.0 and later bring their own curses there.
- **"sportst: not a terminal"**: the full-screen app needs a real terminal window. In a pipe or a script use the plain-text modes such as `--scores` (section 18).
- **"Terminal too small"**: make the window at least 50 columns wide and 10 rows tall.
- **The system's list shows sportst several times** (Linux): the others are the ones that paint its pages (section 6). They have most of their memory in common with it, come and go by themselves, and end when sportst does.
- **The colours look wrong or washed out**: try `TERM=xterm-256color sportst`, or add `--no-true-color` (section 14).
- **"Could not reach ESPN" or a DNS error at the bottom of the screen**: the network is down or blocked (a firewall, VPN or proxy). sportst retries on its own; R retries straight away.
- **Clips open in the browser instead of playing**: no media player was found. Install mpv and press enter again; Settings shows which player sportst found. If Settings → Clips is set to the browser, set it back to auto.
- **A clip plays but there is no sound**: check the player on its own, `mpv --no-video` followed by any video's web address. If that is silent too, it is the system's sound settings, not sportst.
- **On Windows: boxes where the logos or meters should be**: the font lacks the sextant characters. Set `"logo_art": "quadrants"` or install Cascadia Code 2404 or newer, and use Windows Terminal rather than the old console window.
- **On Windows: sportst.exe says a file is missing**: it needs the rest of its folder, so unzip the whole zip (Extract All) and open sportst.exe from the folder that makes, not from inside the zip.
- **On Windows: sportst.exe says its window did not open**: it gives the reason, which is nearly always the graphics card's driver. Look for a newer one in Settings → Windows Update → Advanced options → Optional updates, or on the card maker's site. Until then answer Yes: sportst opens in a plain console window, with letters and colours in place of the pictures.
- **On Windows: sportst's window closes at once**: open its folder in File Explorer, type `cmd` in the address bar and press enter, and run sportst's own check, which prints what went wrong: `python\python.exe app\start.py --scores -L nba`
- **On Windows: sportst's window is slow**: where Windows finds no graphics card to draw with (a virtual machine, some remote desktops) the processor draws everything. sportst.exe notices, draws the window less often and has the CRT glass stand still; turn the CRT effect off (Settings → Display) or make the window smaller if that is not enough.
- **On Windows: "certificate verify failed"**: sportst has Windows fetch the certificates that a new PC does not have yet, so look at the PC's date and time first, since a wrong date fails them all. Some companies' PCs may not fetch any; whoever looks after the PC can allow it.

Section 19 covers the rest.

## 3. The leagues

Press L to cycle through them, P to pick one from a menu (section 4), or start in one with `-L`:

| `-L` | League | |
| --- | --- | --- |
| `nfl` | NFL | week based |
| `cfb` | college football | week based, FBS by default |
| `nba` | NBA | day by day |
| `wnba` | WNBA | day by day |
| `cbb` | men's college basketball | day by day, every Division I game |
| `wcbb` | women's college basketball | day by day, every Division I game |
| `nhl` | NHL | day by day |
| `ahl` | AHL | day by day |
| `chky` | men's college hockey | day by day, every Division I game |
| `mlb` | MLB | day by day |
| `milb` | Minor League Baseball | day by day, all four levels |
| `cbase` | college baseball | day by day, NCAA Division I |
| `csoft` | college softball | day by day, NCAA Division I |
| `mls` | Major League Soccer | day by day |
| `nwsl` | the NWSL | day by day |
| `epl` | the Premier League | day by day |
| `f1` | Formula 1 | race weekends |
| `nascar` | NASCAR | race weekends: the Cup, O'Reilly Auto Parts and Truck Series |
| `pga` | PGA Tour golf | week by week |
| `tennis` | ATP and WTA tennis | week by week |
| `wwe` | WWE | show by show: Raw, SmackDown, NXT and the big nights |
| `aew` | AEW | show by show: Dynamite, Collision and the big nights |
| `owg` | Winter Olympics | a whole Games at once; E picks the sport |
| `osg` | Summer Olympics | a whole Games at once; E picks the sport |

Football opens in week mode (W puts it into day mode for a single day's slate); the others open on today's date. Four leagues work screen for screen like the league they are modelled on:

- **WNBA** as the NBA, with its own four quarters and timeouts, Hot and cold and Win pace over 44 games, and a top-eight playoff bracket with no play-in.
- **Women's college basketball** as men's: every Division I game, the AP Top 25 and the coaches' poll, conferences, four quarters (the bonus at a quarter's fifth foul), and the NCAA tournament.
- **Minor League Baseball** as MLB, from MLB's own Stats API: every game at Triple-A, Double-A, High-A and Single-A, pitch by pitch with each pitch's speed, kind and spot (and, where a park tracks them, its spin and the ball off the bat), box scores, standings by league and division, every team's season numbers (the scouting report ranks a team within its own league), rosters, schedules, players' numbers and each level's playoffs. Seven-inning doubleheader games are drawn as seven. Favorites are picked by league (International, Pacific Coast, Eastern, Southern, Texas ...), then team.
- **College softball** as college baseball: every Division I game ESPN lists with its rankings, conferences, team stats from NCAA.com, seven innings, schedules, rosters and the Women's College World Series. ESPN keeps a box score only for the games it covers, so many softball games have a score and no box (sportst says so).

Two more have screens of their own:

- **Men's college hockey** draws on three sources. ESPN has the games, scores, TV and the USCHO Top 20; NCAA.com the box scores (skaters and goalies), the scoring with its assists, every penalty, shots by period and every team's season numbers, laid out as the NHL's are; and College Hockey News, once a game is over, its shot chart (every attempt's spot on the ice), each team's expected goals and each skater's time on ice, the players' cards and photos (from the teams' rosters and the players' career pages), and each conference's table as the conference keeps it: conference games, points (3 for a win in regulation, 2 in overtime or a shootout, 1 for a loss after regulation), point %, regulation and overtime wins and losses, then the overall record and goals. A record is wins-losses-ties (a game level after overtime is a tie, whatever a shootout said). Until the NCAA tournament starts in March, the Playoffs tab has the poll and the 16-team field if the season ended today, from the NPI (the ranking the committee uses), each conference's leader in with its automatic bid. No sportsbook in sportst's sources posts college hockey lines, so its Betting tab has sportst's projection with Kalshi's price where Kalshi lists the game, and no picks. ESPN keeps no win probability for college hockey, so sportst draws its own (the Game Center below), and picks the three stars by game score.
- **MLS**, sportst's soccer: results as FT, FT-Pens and so on, records as wins-draws-losses, each team's starters and substitutes, possession, shots, corners, cards and the rest, the match events minute by minute (90'+5' in stoppage time) with ESPN's highlights, the table by conference in MLS's order, team numbers a game, and the MLS Cup Playoffs bracket (Round One's best of three on one line, a shootout's score beside the game). ESPN's play by play adds every shot's spot and expected goals (the shot map), each player's minutes, chances made, tackles and saves; from them sportst ranks the top performers by fantasy points and, from the betting line, draws its own win probability. The players' photos are MLS's own. A soccer game has three results, so its lines come in three: a price on each team and on the draw, from ESPN's sportsbook line and Kalshi, and sportst reads a game as two goal counts set by the market.
- **The NWSL and the Premier League** work as MLS does, from the same sources: every match's events, starters and substitutes, shot map, top performers, win probability and three-way lines, and the players' photos from ESPN where it has them. The NWSL's table is one table and its playoffs the top eight; the Premier League's table runs to the drop, and since it has no playoffs its tab 8 is the title race (section 12).

Four sports of drivers and players have tabs of their own (section 6): **F1**, from ESPN, the Jolpica F1 database and OpenF1; **NASCAR**, from NASCAR's own feeds, its three national series each with its own schedule, results and points; **PGA Tour golf** and **ATP and WTA tennis**, from ESPN.
**WWE and AEW** have tabs of their own as well, the same in both (section 6). What they show comes from WWE.com, AEW's site, the Pro Wrestling Wiki and TVmaze; the ratings, the stars and the chances are sportst's own.

The Olympics open on the Games under way or starting within six weeks, or else the most recent one: Milano Cortina 2026 for the winter, Paris 2024 for the summer until LA 2028. h and l step to the previous or next Games; T comes back.

## 4. The league picker

P opens a menu over whatever you are looking at: `1` NFL, `2` CFB (FBS), `3` NBA, `4` WNBA, `5` CBB (men's, Division I), `6` WCBB (women's, Division I), `7` NHL, `8` AHL, `i` CHKY (men's, Division I), `9` MLB, `0` MiLB, `a` CBASE (Division I), `d` CSOFT (Division I), `m` MLS, `w` NWSL, `l` EPL (the Premier League), `r` F1, `n` NASCAR, `o` PGA (the PGA Tour), `t` Tennis (ATP and WTA), `e` WWE, `v` AEW, `f` Winter Olympics (Milano Cortina 2026), `h` Summer Olympics (Paris 2024).

The key beside a league jumps straight to it; j and k (or the arrows) move and enter picks; / filters the list and esc closes it. L cycles through the same twenty-four in order. The picker lists every league all year, in season or not; the rail (section 6) shows only the leagues in season. You stay on the same tab where the new league has one: from the NHL standings, picking the AHL opens the AHL standings. In the Clubhouse layout the wordmark at the top of the rail turns into the league's name for three seconds as you pick it (section 6).

**The Tunnel.** In Kitty, Ghostty and WezTerm the picker is a window over the page, which stays in sight behind it: the ground of the picked league at night, as the players see it when they come out of the tunnel. It is dressed for that league's game, the one that is on or its next (one of your teams' first): both teams' logos and the league's stand large over it, and the stands are in the teams' colours with their letters in the seats. Under them are the two teams with their records and when they play; once the game is on, the score of each and the clock between them. A race, a golf tournament or a tennis tournament has its first two, the Olympics the first two nations; a wrestling show has the ring in the middle of the arena and the two of its main event. Along the foot is every league: those in season with when they play next, and on a thinner strip those between two seasons in grey with their first day back; with one of these picked the lights are down.

The arrows go from league to league and so does the wheel, enter opens the one you see (a click on its ground does too), and a league's key or a click on its tile goes straight there. / leaves only the leagues whose names have what you type. The first time a league comes up it takes a moment to paint; after that it is kept on disk (`~/.cache/sportst/tunnel`, at most 24 MB).

**The League Wall.** The conference and division list (c, section 8), the Olympic sport picker (E, section 5) and the calendar (C, section 6) are walls of tiles in such a window. A conference's tile has its own logo and how many teams it has, and along the foot are the picked one's teams with their records, the best first. A sport's has a drawing of it, and along the foot is who won it, or the nations with the most of its medals.

**The windows.** The pickers, the calendar, help (section 6), a news story (section 7), the title odds (section 12) and the credits (on the Settings tab) all lie over the page like this. As one opens, everything behind it fades from its colours to greys in a little over half a second, and grows darker, so that the window alone is in colour; behind it the page goes on as it was, and as the window closes the colours come back the same way. The bottom line has the window's own keys, and esc or a click beside the window closes it. The windows need a terminal of about 123x34 (126x36 with CRT mode on); in a smaller one, and without pictures, they are menus and cards of text.

**The greys.** The app goes grey behind those menus and cards too, and behind the others that stand over a page: a circuit's, a course's and a car's, Ask Kim, the lists of stats and books, and the highlights, whose video starts once the app is grey. It does so for info as well (I, section 6), but for the things info points at. Behind a list that tries its pick on the page while you look (the styles, the colour schemes), behind CRT mode's card and a card of settings it keeps its colours. It needs a terminal that lets sportst set the colours it draws with, as Kitty, Ghostty and most others do; in WezTerm, which has the pictures over the text, and with `--no-true-color` the page stays in its colours.

## 5. The Olympics

**Picking a sport.** Press E in either Olympics. The menu lists that Games' team tournaments first (hockey, basketball, football and baseball, men's and women's separately), then every other sport, then the other Games on file; / filters it (skat finds figure skating and speed skating). Each Olympics reopens on the sport you picked last.

The Olympics add a Medals tab, have a Medal Round tab in place of Playoffs, and have no Betting tab (no sportsbook feed covers them).

**Team tournaments** are covered game by game by ESPN, so they look like the pro leagues:

| Tab | Shows |
| --- | --- |
| Scoreboard | every game of the tournament, dated, with the group or round and the winner's flag |
| Boxscore | skaters and goalies, the basketball box, or each footballer's goals, assists, shots, cards and saves |
| Team Stats | bars for shots, possession, rebounds, corners ... |
| Plays | hockey's goals, strength and penalties by period; basketball's scoring plays with the running score; football's goals, cards and substitutions by minute; baseball's pitch by pitch |
| Standings | who got out of the groups and the way to the medals; PgDn: the group tables |
| Medal Round | the knockout games closing in on the medal, and the podium; PgDn: the bracket as a list, the bronze medal game beside it |
| Medals, Favorites | the Games' medal table; nations |

**Every other sport** is read from Wikipedia, which keeps a results page for every Olympic event, updated within minutes during a Games:

| Tab | Shows |
| --- | --- |
| Events | every medal event with the nations that took gold, silver and bronze; beside it the venue, dates and field, the medallists, the top of the final standings and how it went |
| Results | every table on the event's page: heats to the final, both runs of a giant slalom, the short program, free skate and overall, round robin and draws |
| Medalists | the sport's medal summary and its schedule |
| Medals, Favorites | the Games' medal table; nations |

**Medal Night.** In Kitty, Ghostty and WezTerm those tabs are drawn, under an arena's lights:

| Tab | Medal Night shows |
| --- | --- |
| Events | a tile for every medal event with its three medalists, their flags and what they won it with (four where two shared a bronze); a sport with few events has them larger |
| Results | the picked event: the podium with the three flags and results, beside the final as it was run, jumped or scored (a pool's or a track's lanes with everybody where they were at the line, the board of a jump or a throw, the bracket of a match), with the winning mark in light bulbs; under them every event of the sport, to pick another |
| Medalists | a wall of everybody who won a medal in the sport, the most decorated first, each with a flag, a photo where Wikipedia's article has one and a medal for each won; the picked one large, with every medal and the result |
| Medals | the Games' table in flags: the first three large, the others a tile each with their golds, silvers and bronzes; `g` has the picked sport's medals alone |

Enter on an event opens its result, and enter again every round of it, as the list has them. Games still to come show their days. One PgDn has the lists of the table above. Medal Night needs a window of about 155x38 (158x40 with CRT mode on); anywhere else the tabs are the lists.

Nations show as their IOC code in their own colour (USA, CAN, NOR); medal places are gold, silver and bronze; a favorite nation's rows are starred and bold everywhere. Z on an event opens its Event Center (section 6).

**On file:** Milano Cortina 2026 and French Alps 2030 (winter); Paris 2024 and LA 2028 (summer, LA with its new sports: baseball and softball, cricket, flag football, lacrosse and squash). Games yet to come show their sports with empty schedules until ESPN and Wikipedia fill them in.

## 6. The screens

The tabs are H Overview, 1 Scoreboard, 2 Scouting, 3 Boxscore, 4 Game Stats, 5 Plays, 6 Standings, 7 Stats, 8 Playoffs, 9 Betting, 0 Favorites and O Settings; the college sports add # Rankings after Betting, the Premier League has its Title Race where the others have Playoffs, and F1, NASCAR, golf, tennis, WWE and AEW have tabs of their own (below). Section 16 has every key, and I on any screen explains it.

**Ready before you get there.** On Linux, in a terminal that shows pictures, sportst paints its pages beside the app, on as many of the computer's cores as it can have (up to four), and while you look at one screen it gets those beside it ready ahead of their keys: the other tabs, the games above and below the picked one, what enter opens on it and its Game Center. It asks for what they need after everything that your own screen asks for, a key stops it at once, and what paints goes away when there has been nothing to paint for a while. With Auto-refresh off (A, or Settings) nothing is got ready.

### The Clubhouse layout

sportst opens in the Clubhouse layout. Down the left, 120 columns and wider, runs **the rail**: the sportst wordmark (a picture where the terminal shows them; below), the screens with their keys and a light at the edge beside the one you are on, the leagues in season by their logos, and under them **Around the Leagues**, the day's scores whichever league is picked: under each league's name its games on now, your teams' first with a ★, or else its next one, as many as fit and a new page every few seconds. Beside its own Scoreboard, which has all of them, a league is left out. A click on any of it opens that screen, league or game.

The rail is **compact or expanded**. Compact, as it comes, takes 14 columns and leaves the rest to the screen beside it: a red dot marks a league with a game on, any game of it, a college one of two unranked teams too, and the teams go by their letters. Expanded takes 28 and has the leagues' and the teams' names, the ranks, the next game's channel, and how many games each league has on, to come and over; the header's "live" is all of them on now added up, those that go on past midnight too. It is dimly lit as well: the leagues' logos in their own colours, muted, and beside each team a thin strip of its colour, a little of its light under the name, faint before the game and brightest for the side ahead in it. As the rail opens the colours come up out of the grey, and as it closes they fade back into it. Every row stays where it was; only the edge moves. `\` turns it on any screen, and so do a click at the rail's foot, where an arrow points the way the edge will go, and Settings → Display → Rail. sportst opens with the rail as you left it. In a terminal without pictures it is the same rail in letters. (The window sizes that the sections below give for the styles go with the expanded rail; with the compact one a window may be 14 columns narrower.)

A league is in season from its preseason to a few days after its final (the NFL from August to the Super Bowl, the Premier League from August to May, F1 from winter testing to Abu Dhabi, WWE and AEW all year); a league with a game today and the one on screen are listed too. The picker (P) and L still reach every league, and Settings → Display → Rail leagues → every league lists all of them all year. **League name turns:** pick another league (the picker, L, the rail, or a game in another league) and the wordmark turns into the league's name, NFL. in the wordmark's own letters over the same green and white stripes, for three seconds, then turns back. Each time it is one of five turns picked at random, never the same twice running: a **flip board** (each letter flaps over like a departure board's), a **stripe sweep** (the three stripes run back over the name as tall bands and leave the new one behind), a **reel roll** (each letter rolls up out of sight like a scoreboard's reel and the new ones roll in), a **channel change** (the picture shrinks to a bright line like an old set's between channels, a burst of snow, and the new name opens out of the line) and a **speed streak** (the wordmark speeds off to the right and the new name races in from the left, brakes past its mark and settles). Where the terminal shows no pictures the same five play in text; Settings → Display → League name turns → off keeps the wordmark still. Across the top, **the header** names the screen, the league and its week or day, with the games live now and the time. Each panel's title is a label in capitals above it instead of a box round it, and a hairline runs between a list and the game, team or player picked in it; the scrollbar is the heavier stretch of that hairline. Pop-ups keep a thin frame. Along the foot, under the rail too, **the live wire** runs as a marquee while the league on screen has a game on (below).

Narrower than 120 columns, or shorter than 24 rows, the rail folds into **a strip** of keys along the top, and the BottomLine and the wire go back along the foot. Settings → Display → Layout → Classic gives the boxed layout of 7.x instead: the tab bar in a box across the top, every panel outlined, the BottomLine and the wire along the foot. It changes at once, and I on any screen explains the layout in front of you.

### A sport's own look

Where a sport has a look of its own, its tabs open in it, in that sport's leagues alone. Y on a tab goes on to the styles that every sport has (a click on a name over the tab too), and what you pick there is kept for that sport; the other sports keep theirs. PgDn goes on to the plain page, PgUp comes back. Settings → Game day → The sports' own looks puts a whole sport on its look, or on the other sports' styles, at once. Without pictures, or in a window too small for it, the plain page is there.

### Overview (H - where sportst opens)

**The Main Event** answers one question: what should I watch? Out of every league it picks the game, race, tournament or match that matters most right now and puts it on a poster across the tab, the visitors on the left and the home team on the right in their colours. On it are each side's best player with the photo and the numbers so far, the logos, the records and ranks, the score in big figures with the clock, or the day and hour it starts, the channel, and along its foot the chance to win. The gold ribbon says why it is up there: ONE SCORE IN THE 4TH, OVERTIME, a bowl's name, YOUR TEAM IS ON, 3 LAPS TO GO, FIFTH-SET TIEBREAK. Under the poster are the last plays, or before a game each side's last five, who is out and the line.

A race shows the two drivers in front with their cars or numbers and the running order under them, golf the two leaders and the leaderboard, tennis both players and the sets, a wrestling show its main event and the belt it is for, the Olympics the medal table. All of it is live: scores, laps and holes change where they stand.

How much a thing matters goes by the league, what it is played for (a title, the postseason, a bowl, a major), how close and how late it is, the teams' ranks, how soon it starts, and whether it is one of yours. College sports bring the games of ranked teams, bowls, NCAA tournament games, conference finals and your teams, and on a quiet day whatever is being played. The numbers at the top right (live, to come, final) count every game of the day, those without a tile too.

Under the poster are two rows of tiles:

- **YOUR TEAMS**: the game each of your favorites is in today, or how its last one went and when the next one is, where that is within three weeks; the others are named in the row's heading. Your drivers, golfers and players are there with their places, and a wrestler with the next match: ON NOW while the show it is on runs, RESULTS SOON until they are in. When more of them have something near than fit across, the row turns to the next ones every 8 seconds (Settings → Game day → Cycle your teams), but not while you pick.
- **NEXT BEST**: what matters most after the main event. On a day with little left on, the best of the days to come stand here too.

The arrow keys, j / k, the wheel or a click pick a tile: the gold frame moves to it, and the poster shows it. Enter, or a click on the picked tile or the poster, opens it: a live game in the Game Center, one to come in Scouting, a final in Game Stats, a race or a tournament on its own tab. Z opens any game's Game Center, B the last result of the picked team of yours. Esc goes back to the main event.

**T** gives the league on the rail the page to itself: its main event, everything else it has on today and its next days. The main event there is the league's best-ranked game that is not over, from the morning on: two ranked teams go before one, then the higher ranks, and a game of one of your teams before all. Where nobody is ranked it is the game with the two best records, and another one while it is close late. Between two seasons that is its last champion, the ones before, and how many days it is until it is back. WWE and AEW have Showtime there, the NHL, the AHL and college hockey Home Ice, the NFL and college football Game Week (all below), the baseball leagues Tonight (section 10).

The page is drawn with pictures: it needs Kitty, Ghostty or WezTerm and a window of about 149x33 (153x35 with CRT mode on). Anywhere else the tab is its lists, which are also the last page behind this one (PgDn twice; PgUp from their top, or esc, comes back).

**The Full Slate** is one PgDn behind The Main Event: every game of every league, a week at a glance. Seven days stand along the top, today first, each with how many games it has. Under them is a band for every league that plays on the picked day, with a card for each of its games: both teams with their logos and records, the score and the clock or the start, and the line. `f` gathers your teams' games in a band of their own at the top. Beside the bands the picked game is a poster: the score, the channel and where it is played, the points by period, each side's chance to win, its best players so far and the last play. h, j, k and l go from game to game, [ and ] from day to day; enter opens the game, Z its Game Center and 9 its Betting. It needs the same window as The Main Event.

**The lists.** A card for each favorite team, side by side, as many as fit: the league and the team with its logo (or its badge), then the game it is playing now (● LIVE and the score) or its next one (NEXT at LAR, when, the TV), then its latest result (LAST W 27-20 and the date). Only teams with a game within three weeks either side of today get a card (the Favorites tab has them all), and Olympic nations stay on the Olympic tabs. When more of them have a game near than fit across, the cards take turns, the next page every 8 seconds and the first ones again to fill the last page; dots under them show which page is up, and a click on one brings it. Moving among the cards holds the page for 30 seconds. Settings → Game day → Cycle your teams sets how often (5 to 30 seconds), or off.

j / k pick a team and h / l its result or its next game. Enter opens a result's Game Stats, or a next game's Scouting report (Game Stats once it is live), switching to that league and day; B opens the latest result's Game Stats from either side, and Z the Game Center.

Under the cards, **Today across every sport** lists every league's games today (not the Olympics) under LIVE NOW, COMING UP and FINAL, your teams first, a line a game: the league, the time or clock, the teams with their rankings, the score and the network, with the picked game beside the list on square cards, as many as fit and never a scroll (in the Classic layout, as the Scoreboard shows it). A game on now or over gets its score card (each team's name on its colours, its logo, the score in bulbs and the clock), the score by period beside the win probability (or the game at a glance), both teams' numbers beside the last plays (a final's recap) and each side's leaders. A game to come gets its start card (the countdown in bulbs, when and where), the line beside sportst's read (the winner it picks and how likely, its projected score and the bet it rates highest), each side's last five games, the goalies or probable pitchers, the season numbers side by side, the leaders, injuries, the season series and the preview. Two cards go to a row where the pane is wide enough; where they don't all fit, the least needed shrink, then go. College shows the ranked teams' games and yours. Enter opens a live game in the Game Center, a game to come in Scouting and a final in Game Stats. Faint **league bands** behind the games tell the leagues apart at a glance: the colour scheme's two colours (in Clubhouse, mint and gold), each barely off the background, take turns, changing wherever the list moves on to another league, and each section starts on the first; the picked game keeps its bar. In Kitty, Ghostty and WezTerm the bands are a picture laid under the text, elsewhere colours of their own (256 colours or more). Settings → Display → League bands on Today → off removes them.

In the Classic layout the Overview is 7.x's: under a retro SPORTS TERMINAL title, a row per favorite team, grouped by league, its latest result on the left and its next game on the right (the opponent with its college ranking, the day and start time in your time zone, the TV network; TBA when the time is not announced), or LIVE with the score and clock while it plays; Today across every sport under it in three columns when the screen is wide, h / l jumping a column.

### Scoreboard (1)

The day's games, or the week's, in one of three styles. Y lists them and shows each as you come to it, as a click on the style's name in the head does, and the one you keep is used for every sport and league (Settings → Game day → Scoreboard style too).

- **Square Off**, the one it starts with: a square card for every game, half in each team's colour, with both logos and the score in big figures. Under a game that is on runs a red strip: the clock, and the down, the outs or the channel. One to come has its start on it, with the channel and the line under it, and in a final the loser's half has gone dark. The fewer the games the bigger the cards; there are never more than 25 to a page. Beside them the picked game is a poster: the score and the clock, where it is and who shows it, the points by period, the chance to win, the line, the best players so far with their photos, and the last plays or how it went.
- **The Jumbotron**: an arena with its lights down, or a ballpark, a stadium or a rink. The picked game is on the big board: both logos on its screens, the score and the clock in light bulbs, the chance to win, the line and the total, what counts in that sport (whose ball it is and where, the bases and the count, the shots, the biggest lead), the points by period and the last play. Its best players stand under it on the lit court, field or ice. Every other game has a small board at the sides, up to 20 to a page.
- **Home and Away**: a line for every game. The visitors come from the left and the home team from the right, each in its colours, and the scores meet in the middle round the clock; before a game that is its start, the channel and each side's chance to win. At the ends are each team's record and its best player, with the photo. The picked game opens where it stands into a banner with the points by period and the line. A page has 17 games; two, three or four games all stand open, and a game alone has the whole page: more of its players, and how it went.

In all three the games being played come first, then those to come, then the finals, your teams (★) first in each; in college football's Bowl Season the results run from the newest back to the oldest. An orange UPSET marks a real favourite that is losing or has lost, CLOSE one barely ahead late (section 13). A bowl's logo and a rivalry's trophy stand with their game (section 14). The chance to win is ESPN's where it has one, and elsewhere sportst's own, from the line, the lead and the time left. Before a game the players are each team's best of the season.

The styles are drawn with pictures: they need Kitty, Ghostty or WezTerm and a window of about 169x43 (172x45 with CRT mode on). Anywhere else the tab is its list, which is also the last page behind every style (PgDn twice).

**Top Billing** is one PgDn behind the styles: the week's games in the order of their billing, which is the two teams' records. The best one still to play is a poster, with its day, its time and its channel in the largest letters; a game that is on goes first, with the score and the clock. The next three are plates with both teams' records, the rest are numbered tiles that say when each starts and where to watch it, and the games already played are a strip of finals along the foot. In the college sports a ranked team, a rivalry's trophy and a title at stake move a game up the bill, and a Saturday with more games than fit turns pages (J / K). Football bills its week; the leagues that play every day bill one day at a time. `T` changes between today's games and the week's, [ and ] go to the week or the day before and after, and enter opens the picked game. It needs the same window as the styles.

**The list.** The day's games on the left (● marks one being played) and the picked game's detail on the right: the line score, the last play, the line and, once it has started, the recap's headline and each team's leaders; in baseball the count, outs and runners while live and the probable pitchers before. A final shows the winner's logo. In college football the detail's top right corner shows what the game is played for, before, during and after it: a rivalry's trophy with its name (drawn, or your own photo of it: section 14), a conference title game's logo over CHAMPIONSHIP lettered in the conference's colours, or the bowl's logo: every bowl's, fetched from Wikipedia as sportst runs, with the College Football Playoff's own mark on a first-round game and its title game's logo on the National Championship, and a logo lettered in black with its black made white so it shows on the dark screen, as the playoff bracket shows the Playoff's marks. A College Football Playoff game, from the first round to the National Championship, shows the Playoff's trophy as well once you keep a photo of it (section 14), beside the game's logo, at the same size in every Playoff game: the corner keeps eleven rows, and the lines beside it wrap or move down to leave the room. Men's and women's college basketball, college hockey and college baseball show their rivalries' trophies there the same way (Braggin' Rights, the Beanpot, the Governor's Cup ...; I lists the league's). Without pictures it is a drawn trophy, the conference's badge, or the bowl's name; Team logos off hides it. o shows only the games being played (a click on the ● LIVE ONLY chip too) and stays on as you change league or day; c filters to a conference or division (section 8); enter opens Scouting before a game and the Boxscore after. Hockey and basketball list the night's top scorers under the games.

`T` turns the page, or the list, into the whole week's games and back to today's. In football the week is ESPN's (Week 16, the bowls); every other league's is the calendar week, Sunday to Saturday as the calendar (`C`) draws it: seven days' games in one list, in order of their starts, your teams' first, each with its day in front of its time or result (Sun 12:00 PM, Sat Final), under a caption such as Week of Dec 20–26, 2026. `h` / `l` then step a week (past a football season's last week, the bowls or the Super Bowl, and before its first there is none to go to: the board and the picked game stay, and the bottom line says so), `W` goes back to the day (or from a day to its week), and `T` again shows today's games. From another day `T` comes back to today, and from another week to this week, as before. Scouting, the Boxscore, Game Stats and Plays follow the picked game through the week; Betting reads one day at a time, so it keeps to the day. The Television Schedule shows the picked game's day.

Under them, the **Television Schedule** lays the evening out like a cable box's guide: a row a game, half hours across the top, each game a cell over its slot with LIVE and the score or FINAL, and under it where to watch: the national broadcasts, each team's local channel, then Canada's (from the NHL's own listing); the AHL streams on FloHockey. The picked game is gold, the ones on now amber and the finals grey; a click on a row picks its game.

**A day without games** is not an empty page. **Next Up** puts the league's next game on a poster: both teams in their colours with their logos, their records and how they come in, each side's best player, a countdown to the start in light bulbs, where it is played and who shows it, the line and each side's chance to win. Under it are that day's other games as cards; j / k pick another, enter opens it, and h / l go to the day before or after. Scouting, the Boxscore, Game Stats, Plays and Betting show the same game until there is one today, so no tab says "Pick a game on the Scoreboard tab first" on an off day. Next Up stands for today and the days to come (a day gone by without games says so, as before); it needs Kitty, Ghostty or WezTerm and a window of about 149x36 (152x38 with CRT mode on).

### Scouting (2)

The scouting report for the picked game (section 7), in one of three styles: The Chalkboard, The Pregame Show or The Scout's Report (Y picks). n / N pick a team news headline and enter opens the whole story.

### Boxscore (3)

Every player of the game, in one of two styles. Y turns one into the other, as a click on a style's name in the head does, and the one you leave it in is used for every sport and league (Settings → Game day → Boxscore style too).

- **The Lineups**, the one it starts with: who played, where, and what each of them did. Both teams stand at their places, each player with his photo, his name on a plate in his team's colour and his main numbers, gold where one is the game's best. Basketball has the two starting fives on the court, with the benches and who did not play beside it; hockey the first line, the first pair and the goalie of each team on the rink, with everybody else beside it (in the NHL the real lines and pairs, worked out from the league's shift chart, with their time on the ice together); soccer each eleven in its formation, with who came on, when and for whom; football each offence against the other team's defence, the best game at each place, with everybody else, the kicks and the returns under them; baseball the two starting nines on their diamonds, with the bench and the bullpen. Along the foot is one player in full, the game's best until you pick another: every number of his game, when in it each came, his season and his last ten games.
- **The Scorebook**: every number of every player, on a page for each team with its columns in plain words, the game's best in gold and the team's best in white. A strip beside each name is the game from left to right: when he was on, and a mark for each basket, goal, assist, shot, penalty or gain. In baseball each time at bat stands under its inning instead, a hit on the team's colour and a home run on white, with the pitchers beside the batters; football has both defences, the kicks and the returns under the players with the ball. The game's best three stand along the foot where there is room, and a player you pick takes the score's place.

A game being played is drawn as it stands and follows the play. Picking the player already shown in full (a second click, or enter) opens his card in the tables, which are the last page of both styles (PgDn twice). College baseball and softball, Minor League Baseball and the Olympics have both styles too, though no cards; Minor League players have their photos, numbers, seasons and last games; a player MLB's site has no photo of has his number in its place.

The styles are drawn with pictures: they need Kitty, Ghostty or WezTerm and a window of about 155x40. Anywhere else the tab is its tables alone.

**Player Poster** is one PgDn behind both styles: one player's night. The photo and the name in large letters, the game's line with the number that says most about it in gold, the season's numbers with their places in the league, and along the foot the picked number game by game through the season, each with the opponent and how the game ended. h / l go to the next player, tab to the other team's best, j / k to another number; enter has every game of the season as a list, and W opens the player's page. PgDn again has the tables.

**Before a game starts** the tab is the **Starting Lineups**: both teams at their places on the court, the ice, the pitch, the field or the diamond, each player with the photo, the number, the place and what the season says (points, rebounds and assists a game, goals and assists, the average, the yards), with the benches and who is out beside them. They are the game's own line-ups once the teams have named them; until then the depth charts', or whoever started the last game, and the page says which. Over them are both records, how the teams come in, the line and a countdown to the start. h, j, k and l pick a player, enter opens the season of the one picked, and in football `g` turns the field round to the other team's offence. It needs a window of about 149x36 (152x38 with CRT mode on); smaller, or without pictures, the tab waits for the game as before.

**The tables.** The home team on the left and the away team on the right, scrolling together: batting and pitching, skaters and goalies, or passing, rushing, receiving and defence. Tables too wide for half the screen drop their least useful columns.

**A player's card** (NHL, AHL, men's college hockey, NBA, WNBA, men's and women's college basketball, NFL, college football, MLB, MLS, the NWSL and the Premier League). j / k pick a player and his card opens along the bottom: his photo (a picture in Kitty, Ghostty or WezTerm, blocks with Team logos set to drawn, otherwise his number on a badge); who he is (number, position, height, weight, age, shoots or bats and throws, birthplace, draft, season); his line in this game; his season with his league rank where he is in the top 25; his last ten as bars (a soccer player's goals, a keeper's saves); and, with the room, his games this season. Basketball adds **his night** (points by period, every basket and assist) and, on the bigger card (enter), **his shots** on a half court. Football's card opens from any of his rows and lists his other tables in short (rush 9-25 is nine carries for 25 yards). W opens his page on ESPN, theahl.com or College Hockey News and esc lets go. Profiles come from ESPN's player pages (HockeyTech's for the AHL; for college hockey, the team's roster and the player's career page at College Hockey News) and are kept for six hours. An MLS player's photo is MLS's own (its site has one of nearly every player, ESPN of fewer than half), a college hockey player's the one on his team's roster at College Hockey News. An MLS box score adds each player's minutes (MIN) and expected goals (xG); a college hockey one each skater's time on ice (TOI), once College Hockey News has the final box.

With nobody picked, the room under the tables shows hockey's **three stars** or the **top performers**, each in his photo. A hockey game has its top performers while it is on, its top three so far by game score (below), and its three stars once it is over: the NHL and the AHL name their own; no free source names college hockey's, so sportst picks them, the game's top three by game score. Basketball ranks its top performers by John Hollinger's **game score**: points + 0.4 × field goals made − 0.7 × field goals tried − 0.4 × free throws missed + 0.7 × offensive rebounds + 0.3 × defensive rebounds + steals + 0.7 × assists + 0.7 × blocks − 0.4 × fouls − turnovers (10 is a solid night, 20 a great one). Hockey's top performers and college hockey's stars are ranked by Dom Luszczyszyn's **game score**, as far as a box score goes: 0.75 a goal, 0.7 a first assist, 0.55 a second, 0.075 a shot on goal, 0.05 a blocked shot, 0.15 × plus-minus, 0.01 a faceoff won less 0.01 one lost, −0.15 a penalty taken; a goalie 0.1 a save, −0.75 a goal against (1 is a good night, 2 a big one). Football, baseball and MLS rank them by **fantasy points**, on a screen 36 rows or taller:

- **football,** half-point PPR: 1 a 25 passing yards, 4 a passing touchdown, -2 an interception; 1 a 10 rushing or receiving yards, 0.5 a catch, 6 a touchdown, -2 a fumble lost; on defence 1 a solo tackle, 0.5 an assisted one, 2 a sack, 1 a tackle for loss or pass defended, 3 an interception, 6 a touchdown; 3 a field goal, 1 an extra point (20 is a big game, 30 a great one).
- **baseball:** a hitter 3 a single, 10 a home run, 2 an RBI, a run or a walk (doubles and triples count as singles, since the box score has none by player); a pitcher 0.75 an out, 2 a strikeout, 4 a win, -2 an earned run, -0.6 a hit or walk (10 is a good night at the plate, 20 a fine start).
- **MLS,** the Premier League fantasy game's scoring (2025-26): 1 for playing, 2 for 60 minutes; a goal 10 for a keeper, 6 a defender, 5 a midfielder, 4 a forward; 3 an assist; a clean sheet (60 minutes, none let in while he was on) 4 for a keeper or defender, 1 a midfielder; a keeper 1 every three saves and 5 a penalty saved; 2 for 10 clearances, blocks, interceptions and tackles (12 for a midfielder or forward); -1 every two goals a keeper or defender lets in, -2 a penalty missed, -1 a yellow, -3 a red, -2 an own goal. The bonus points and ball recoveries (ESPN does not count them) are left out (6 is a good match, 10 a great one).

Basketball also totals the starters and the bench, the team's shooting (FG%, 3PT%, FT%, effective field goal % and true shooting) and any double-doubles. A baseball box score carries a printed box's notes (batting, baserunning, fielding and pitching; the minors' pitch-timer violations and ball-strike challenges too), the line score and every scoring play.

### Game Stats (4)

The game as a **Tale of the Tape**, one full-screen poster of who had the better of it:

- **Across the top,** the two teams in their colours: logo, record and ranking, the score in light bulbs and the score by quarter, period or inning (in soccer, when the goals came).
- **Under it, a lamp for every number,** in the colour of the team that won it, and how many each won.
- **Down the middle, the numbers,** each side's beside its name with a bar of LEDs growing outward. The winner's bar is bright and its number bold.
- **In the corners, each side's four best** with their photos, what each did most and the rest of the line. A click on one opens the player's card in the Boxscore.
- **Along the foot, how the game swung:** the home team's chance to win above the middle line, the away team's under it, each score where it came and the play that moved it most. Where there is no win probability (the NHL, the AHL, the minors, college baseball and softball, the Olympics) it is who was in front.

| Sport | On the tape | Each side's best |
| --- | --- | --- |
| Football | yards, first downs, drives that scored, 20-yard plays and time with the ball; through the air; on the ground; third and fourth downs, red zone, field goals and where drives began; turnovers, penalties, three-and-outs, tackles for loss and hits on the quarterback | the leading passer, runner, receiver and defender |
| Basketball | shooting and points per 100 trips; points in the paint, on the break, off turnovers and from the bench; rebounds; assists and turnovers; steals, blocks and fouls; biggest lead, longest run and time in front | the four best game scores |
| Hockey | shots, attempts, shots from the slot and off the net; saves; power play and penalties; faceoffs, takeaways, giveaways, hits and blocks; time in front and biggest lead | three skaters and the goalie |
| Baseball | hits, homers, extra-base hits, walks, strikeouts, steals, average and OPS; with runners in scoring position, with two out, the leadoff batter, scoring innings and runners left on; pitches, strikes, starter and bullpen; errors and double plays | three hitters and a pitcher |
| Soccer | shots, shots on target, expected goals, shots in the box and corners; possession, passes, crosses and long balls; tackles, interceptions, clearances, blocks and saves; fouls, offsides and cards | three players and the goalkeeper |

**Out of 99** is one PgDn behind the tape: both teams rated for this one game. The rule is the same everywhere: 50 is an average game of a team in this league this season, 99 is the best, and every 20 is one standard deviation, so you see what was good and what was poor, and not only what was bigger. Each team has three ratings, overall and for the two halves of its game, with what it has been all season under each. Five players a side have a rating of their own, with the photo and their line. Then come the numbers, up to 23 a team, each with the season's average a game beside it and its own rating, green for good and red for poor. What the other side did counts the other way round, and a game that is on is measured against an average game as far as it has come: everybody starts from 50.

| Sport | The two halves | The five players a side |
| --- | --- | --- |
| Football | offense and defense | the quarterback, then the four best, by fantasy points or as a defender |
| Basketball | offense and defense | the five best by game score |
| Hockey | skaters and goaltending | the goalie, then the four best skaters |
| Baseball | batting and pitching | the pitcher who started, then the four best hitters |
| Soccer | attack and defense | the goalkeeper, then the four best |

h / l pick the team and j / k go down its players and numbers; the last line says where the team stands in the league in the picked number and what the league's average is. Enter opens the player's game in the Boxscore. PgDn again has what is on neither page, in titled boxes packed to fit. A live game keeps both pages up to date. In a terminal without pictures the tape is drawn in text, with the boxes behind it.

**Before a game starts** the tab is **The Weigh-In**, the two teams as on a fight poster: each in its corner with the logo, the record, how it comes in, its best player's photo and numbers, who else carries it and its last ten games; between them twelve numbers of the season, each side's with its place in the league, and how many of them each side leads. j / k go down the numbers, and the page says who is the league's best in the picked one; h / l go to another game of the day, and enter opens that number for every team on Stats. It needs a window of about 149x36 (152x38 with CRT mode on); smaller, or without pictures, the tab is its boxes.

The tape takes a window of about 155x40. In a smaller one, or with few numbers to show, the tab is its boxes alone, the least important ones first to go when they do not fit: TEAM STATS (two-colour bars), MORE TEAM STATS and GAME LEADERS in every sport, plus its own:

| Sport | Boxes |
| --- | --- |
| Football | points by quarter; efficiency (3rd and 4th downs, red zone, turnovers and the points off them, 20-yard plays, yards a play, possession), field position and drive results, ◀ ▶ pointing at the side that won each row; defense, special teams and the longest plays; the top performers by fantasy points; win probability with its biggest swing; the officials |
| Basketball | points by quarter (by half in college); the four factors (Dean Oliver's shooting, turnovers, offensive rebounding and free throws, as facing meters); how the points came; bench and depth; more leaders; the top performers; a lead tracker; win probability with the play that swung it most; the officials; the season series |
| Hockey | goals and shots by period; shot attempts and each team's share; how the goals came; shot types; where the shots came from; special-teams time; penalties; the three stars; goaltending by strength; coaches, scratches and officials; the season series. College hockey: the attempts, where the shots came from and the ice-time leaders from College Hockey News once the game is over, the top performers by game score and win probability |
| Baseball | runs by inning with R, H, E and runners left on; each starter and bullpen at the plate and on the mound; pitch by pitch; the pitch mix; balls in play; situational hitting; how the runs scored; the top performers; win probability by half-inning; the umpires; the playoff or season series |
| Soccer | possession, shots and shots on target, corners, saves, fouls, cards, offsides, passing, crosses, tackles and clearances; each side's goalkeeper; the top performers by fantasy points; the biggest chances by expected goals; win probability: the home win, the draw and the away win stacked minute by minute, each goal a ball at its scorer's edge |

### Plays (5)

Every play of the game, in one of three styles. Y lists them, each drawn behind the list as the cursor comes to it (enter keeps it, esc puts the one before back), and the one you keep is used for every sport and league (Settings → Game day → Plays style too).

- **The Film Room**, the one it starts with: how did that play happen? Down the left side is every play of the game, by drive, period or half inning: its clock, the play in a few words, ▶ where there is a clip, then the score it made or how far it moved the chance to win. The picked one is on the screen, named in large letters, told in a sentence and drawn the way it went: a pass down the field with the yards after the catch, the line to gain and the drive so far; a shot on the court among the ones the player took before it; a goal on the rink; a ball into the ballpark, who handled it and every pitch of the at-bat in the strike zone; a shot on the soccer pitch and the goal from behind the ball, with how good a chance it was (xG). Under it are the players in it with their photos, what each did in the play and in the game, and the chance to win before and after it. Along the foot the whole game is a strip of film: who was ahead, a tick for every play and each score where it came; a click goes to that moment. It opens on the play that mattered most, and in a game being played on the newest.
- **The Timeline**: how did the game go? The whole game from left to right. A wall of lights shows the chance to win, moment by moment, the visitors above the line and the home team under it; the plays that moved it most are cards with the players' photos, each hung on a string to its moment; and along the foot runs a lane made for the sport: every drive from where it started to where it ended, the points minute by minute with the timeouts, the shots on goal with the goals and the power plays, every batter and the pitchers they faced, or who was pressing with every shot, card and change.
- **The Notebook**: who did what? The game kept by hand in a spiral notebook, a page for each team. Baseball's is a true scorecard. Football has a line a drive with every play drawn on it; basketball, hockey and soccer have a line a player with a pencil mark for each basket, miss, goal, assist, shot, foul or penalty where it came, shaded in basketball and soccer while the player was on. The picked play is marked, and told on a card at the foot.

j / k go to the next and the previous play, . and , to the next and the previous score, n / N to the next and the previous play with a clip, and enter plays it; a click picks a play too. The one you pick stays picked from one style to the next, and esc lets go of it. A game being played is followed play by play. Where there is no win probability (the NHL, the AHL, the minors, college baseball and softball, the Olympics) the lead takes its place, and a shootout is kept apart from the goals, a row of lamps for each side.

The styles are drawn with pictures: they need Kitty, Ghostty or WezTerm and a window of about 155x40. PgDn opens The Drive Chart behind them, and again the plain lists (drives, shot charts, the flow, every at-bat), which are all the tab has anywhere else.

**The Drive Chart** is the whole game on one page, a row for each piece of it:

| Sport | A row is |
| --- | --- |
| Football | a drive: an arrow down the field from where it began to where it ended, in the team's colour, with its plays, its yards, its time and how it ended |
| Basketball | a run: what each side scored from one change of the lead to the next, and the score after it |
| Hockey, soccer | five minutes: every shot where it came in them, the goals marked, with the shots and the score |
| Baseball | a half inning: every batter and what came of it, the runs marked |

Along the foot runs who was going to win, from the first play to the last (where there is no win probability, who was in front). j / k go from row to row and enter opens the picked one's plays, , and . go to the scores, [ and ] to another game of the day, and v plays the picked score's clip. A game being played grows a row at a time.

**The plain lists.** A line for the score, status, venue, crowd and weather, then two panes of titled boxes:

- **Football:** the game's flow (the margin as columns), every score, every drive, the **biggest swings** (the plays that moved win probability most) and the officials; the win probability chart is on Game Stats. j / k pick a score and **its drive** fills the bottom, play by play on the field with the down, distance and result.
- **Hockey:** the goals with strength and assists, the three stars, shots by period, penalties and officials; the **shot map** (every shot on goal on the rink) beside the **game flow** (each team's running count of shot attempts, the goals marked; shots on goal in the AHL). j / k pick a goal for its card: where it came from on the rink, when, what it did to the score, the scorer (with his photo and his goals this season), the assists, the shot's type, distance and strength, and the goalie it beat. College hockey has the shot map once College Hockey News has the final box (no game flow: its chart has no times), in a box of its own under the left pane's lists, the rink as wide as the pane, and rings a goal on the rink where it was its team's only one in the period.
- **Baseball:** the pitch-by-pitch screen (section 10), the scoring plays, the biggest swings and win probability.
- **Basketball:** the shot chart (section 11), the game's flow and its biggest runs, and in the NBA and WNBA win probability; s shows the scoring plays. College basketball has **who scored when** in win probability's place (its chart is on Game Stats): the game cut into stretches across the page (four minutes of a men's half, five of a women's quarter, an overtime in one), each side's points in each, bright where it won the stretch and dim where it lost it, its top five scorers under it with their points in each stretch, and the stretches still to play left open while the game is on. Under it, each side's **longest drought**: the longest it went without a field goal, from when to when, marked live while it is still going.
- **Soccer:** the match events in order, goals with the assist and the score after it, cards and substitutions, each at its minute (90'+5' in stoppage time); then three pictures of the match, from ESPN's play by play, that no other screen has. **Momentum:** who was pressing, minute by minute: a column a minute, up in the home side's colours and down in the visitor's, from the shots (weighed by their expected goals), the corners won and the passes, crosses and runs into the other side's last third, with each goal and red card at its minute and each side's share of the passes into the last third. **xG race:** each side's expected goals adding up shot by shot, each goal a ball on its line, the totals at the end. **Average positions:** where each starter was on the ball, on average, on the pitch: the two teams' shapes, each side's formation and starters beside it with how often each was on the ball and who went off. Win probability is on Game Stats and in the Game Center.

In Kitty and Ghostty the rink, court, diamond, strike zone, game flow, win probability and soccer's charts are pictures (section 14).

### The game's highlights (on Plays)

M plays the whole game's highlights in a card over the screen, which goes grey behind it: ESPN's "Game Highlights" video (college football, NBA, WNBA, college basketball, NHL; posted soon after the final, not for every game), MLB's recap and condensed game, and the NFL's own on YouTube. Until there are any, it searches YouTube for them. On the plain lists they have a line of their own at the foot of the scoring summary, which M picks and enter plays. sportst decodes no video itself; an installed player does:

| You have | The highlights play |
| --- | --- |
| Kitty and mpv | in the card, drawn by mpv, with sound |
| ffmpeg | in the card: sportst draws ffmpeg's frames (pictures in Kitty or Ghostty, half blocks elsewhere) and ffmpeg plays the sound |
| mpv, but no pictures or ffmpeg | in mpv's own window |
| Windows, with mpv, ffmpeg or VLC | in that player's own window (ffmpeg brings ffplay) |
| neither | in your browser |

`sudo apt install mpv ffmpeg` installs both (macOS: `brew install mpv ffmpeg`; on Windows `winget install mpv-player.mpv` is enough); the NFL's YouTube video also needs yt-dlp (`sudo apt install yt-dlp`, `brew install yt-dlp`, `winget install yt-dlp`), or it opens in the browser. In CRT mode the video takes the phosphor and the glass. Leaving the card stops the player. Settings → Clips → Play highlights with: auto, mpv, ffmpeg, a player's own window, or the browser.

### Scoring-play clips (on Plays)

In the styles ▶ marks a play with a clip of its own: n / N jump to the next or previous one, and enter plays it. On the plain lists j / k pick a scoring play, and the mark beside each says what enter will do:

| Mark | |
| --- | --- |
| ♪ | a clip with sound: it plays here, sound only, through mpv, ffplay or VLC, and the bottom line shows what is playing |
| ↗ | a clip on a web page (the NHL's video player or YouTube): it opens in your browser |
| ▶ | the clip playing now; enter again, or X, stops it |
| no mark | no free source has a clip of it; enter opens a YouTube search |

The clips come from ESPN (one-play clips in college football, the NBA, college basketball and college baseball: most touchdowns have one, ordinary field goals and baskets often do not), the NHL (ESPN's goal clips, else the NHL's own in your browser), MLB (most scoring plays) and the NFL's and AHL's YouTube channels (in the browser; their feeds list only the latest uploads, so older plays get a search, as every play does while a feed does not answer: YouTube's fail now and then, and sportst asks again a minute later, with nothing on the bottom line). A clip is matched by the players' names, the distance and the kind of play, so a play is left unmarked rather than given someone else's clip, and only clips up to two and a half minutes are used. The commentary is the broadcast the clip was cut from (usually the national or one team's TV call), never a local radio call. Settings → Clips picks the player (auto, mpv, ffplay, VLC or the browser), whether a video window opens with the sound, and whether YouTube is used for the NFL and AHL.

### Standings (6)

**The Cut Line** is who would get in if the season ended today. Every list is in the order its places are given out, with a line of light under the last one in:

- **Each team,** on its colours: its place, its logo, its record, and a bar for how far clear of the line it is (green) or short of it (red), in games, or in points in hockey and soccer. *level* is a place a tiebreaker decides; *in* and *out* are certain, whatever happens now.
- **The games the line makes,** between the lists, the home team on the right. Once the season is over they are the playoffs' own, with the scores.
- **Along the foot,** the picked team in a sentence, and its next game.

| League | Where the line is |
| --- | --- |
| NFL | seven a conference: the four division winners, then three wild cards |
| NBA | ten a conference, with a second line under the six who go straight in: the other four meet in the play-in |
| WNBA, NWSL | the first eight |
| NHL | the first three in each division, then two wild cards a conference |
| AHL | six in the Atlantic, five in the North and the Central, seven in the Pacific |
| MLB | six a league: the three division winners, then three wild cards |
| Minor League Baseball | the best team of each half in a Triple-A league, who play for its title; under them, who won the halves lower down |
| MLS | seven a conference, then the two who meet for the eighth place (the first eight in the spring of 2027's short season) |
| Premier League | four lines: the title, the Champions League, the Europa League and the drop |
| College football | the playoff's twelve, and who leads each conference |
| College basketball, baseball and softball | the first sixteen seeds, the poll's until the committee names its own, and who leads each conference |
| Men's college hockey | sixteen: each conference's leader, then the best of the rest by the NPI |
| The Olympics | who got out of the groups, and the way from there to the medals |
| F1 | the last driver who could still be champion, and the last constructor |
| NASCAR | the Chase: 16 in the Cup Series, 12 in O'Reilly, 10 in Trucks |
| Golf | the FedExCup's top 30, 50, 70 and 100 |
| Tennis (Rankings) | the top eight, the top 32 (a seed at a Grand Slam) and the top 100 |

In F1, NASCAR, golf and tennis it is the list on the left, with the picked driver or player in full beside it. Golf and tennis have it behind their own styles, or in their place if you pick it (below).

PgDn goes on to The Whole League, then to the full tables, and PgUp comes back. The Cut Line is drawn with pictures: it needs Kitty, Ghostty or WezTerm and a window of about 157x38 (150x38 in those four). Anywhere else, and with a search (/) on, the tab is the tables.

**The Whole League** is every division or conference at once. Who leads each one is a poster, with the team's best player, the streak in big letters and how far clear it is; under it every other team is a plate in its colours with its place, its record, its margin in points, goals or runs and its streak, and what it is in line for (IN THE PLAYOFFS, IN THE PLAY-IN, 2 GAMES OUT). A college league, with more conferences than fit, has a line a team. h, j, k and l go from team to team; enter opens the picked team's division as Home Field (below), `t` its page, and `s` puts the teams in another order. In F1 and NASCAR the page behind the Cut Line is the championship as The Finishing Order, and `g` there has the constructors or the owners as The Paddock (both below).

**Home Field** is one conference or division, once c, or [ and ], has picked it:

- **The picked team** at the left, on its own ground (the photo a team's page has, below): its logo, its best player and the number that makes them that, its place, its record or its points, how far ahead or behind it is and where that leaves it for the playoffs. Along the foot its next game, its last six, and how it did against each of the others.
- **The whole table** at the right, a band a team in its own colours, with the line the playoffs begin at across it: what the table goes by, how far each is behind (in the NFL's, MLB's and NHL's conferences: from the line), the streak and the next game. A small division's bands are taller, with the records at home, on the road and in the division in them.

It opens on your favorite in that conference, else on its first team. j and k go down the table and the poster follows, [ and ] turn to the next conference or division, / finds a team in any of them, enter opens the team's page, and esc goes back to the whole league. A college table goes by the record in the conference, hockey's and soccer's by points; college baseball and softball show the share of conference games won until every team's schedule is in, a few seconds after the page, and c lists the conferences ESPN has standings for. The NWSL and the Premier League, which have neither, show their whole table that way. PgDn has the table with every column. The page needs pictures too, and a window of 135x36 (138x38 with CRT mode on); anywhere else that table is all there is.

**The tables.** Divisions flow into as many columns as fit (the whole NFL at 190 columns), or it is the one you picked, and / finds a team. Under the tables (J / K scroll to them) each league adds panes of its own:

- **NHL and AHL:** **Points pace** (each team's points % as a meter, with the points it is on pace for) and **Hot and cold** (the five hottest and coldest over the last ten games, by goal differential, home and road).
- **NBA, NFL and MLB:** Hot and cold; **Win pace** (each team's win % with the record it is on pace for); and **Offence and defence**, every team placed by the points it scores and allows against the league average.
- **MLS, the NWSL and the Premier League:** on a wide screen the table stays on the left and the club picked in it fills the right with its team page: the band with its record and form, the season as a chart (in Kitty and Ghostty a column a game, outlined and lit, across the panel's width), the next game, splits and the road ahead; its whole page and its Roster open from there. Under the table, the **Golden Boot** (the top scorers, each a bar to the leader in his club's colours, with the most assists under them) and **Attack v defence**, every club by the goals it scores and concedes a game against the league's averages (in Kitty and Ghostty each club a dot in its colours with its name beside it).
- **College hockey:** the conferences two to a row, the columns as even as they can be and a long name shortened (Long Island U.) where a column needs it, so every team fits on one screen at 174 columns.
- **College football and basketball** fit one screen of boxes: the conferences (each with its leader and average margin), the picked conference's table (poll rank, records, points, streak, margin) with its games, Hot and cold, and the poll with the ranked teams by conference (college football's the AP Top 25; every poll is on the Rankings tab). h / l jump a conference; a narrower screen drops the poll, then stacks the boxes.

**A team's page.** Enter (or a second click) on a team opens its page, in one of two styles, the same in every league; Y switches between them and Settings keeps the choice (Game day → Team page style). M opens the team's Roster (below). A team on Rankings or Favorites opens the same page, and esc goes back to where it was opened.

**Full House**, the page sportst opens with, is the team at home. Its own stadium, arena or ballpark fills the page, in ESPN's photo of it, or in one of your own that you keep for it (section 14, "Your own photos of the grounds"); where there is neither, or ESPN has only one of a ground the team has left, the ground is painted: the field, the court, the ice or the diamond under the lights, with the stands full of the team's colours. In front of it:

| On the page | Shows |
| --- | --- |
| over the ground | the team's logo and its name in tall letters, its ranking, its place and how it has gone lately (after the season how it ended and the day the next one opens); at the right the ground's name, the record, and how it did at home, away and in its last games |
| the game | the picked one, to begin with the next: the other team's logo on its colours, the day and the time, the network, the ground, the books' line; once it is over the score and the record after it |
| the table | the division (the conference in college) by records, or by points in hockey and soccer; a click on a team opens that team's page |
| four players | its best, each with a photo and the number that says why |
| four numbers | its place in the league in each: gold near the top, grey in the lower half |
| along the foot | every game of the season, a tile a game: the other team's logo on its colours, dark after a loss, over the result (green for a win, red for a loss, gold for a tie or a draw) or the day. A season of 82 games takes two rows; baseball's 162 are a line each, up for a win and down for a loss |

**On Deck** is the season as five decks of cards. One card is on top in the light, the next ones wait on both sides of it, and the whole deck lies in a row along the foot. h / l flip through a deck and 1 to 5 pick another:

| Deck | A card is |
| --- | --- |
| 1 GAMES | a game: the other team's logo on its colours, when and where, the network, what the other team has done and the books' line; once it is over the score and the record after it |
| 2 MONTHS | a month: its record and every game in it, the won ones bright and the lost ones dark |
| 3 RIVALS | a team of the same table: its place, its record and this season's games with it. The team's own card has its records at home, away, in the division, against winning teams and in close games |
| 4 STARS | a player: the photo, the number that says it best and four more |
| 5 NUMBERS | the chance to win the title and the five teams with the best; then the team's place in the league in a number each, with every team on one line and the best five under it |

Enter opens the card on top: a game's scouting report or box score, a month's games, a rival's own page (esc comes back to this one), a player on the team's Roster (on the player card, in every sport but soccer), a number on the Stats tab.

Between two seasons both styles look back on the last one until the new one has begun. They are drawn with pictures: they need Kitty, Ghostty or WezTerm and a window of about 149x36 (152x38 with CRT mode on). Anywhere else the page is a plain one: the season game by game beside the season at a glance (the splits, the numbers, the report card, the next game, the road ahead, the title odds), the games and the season taking turns below 120 columns (V). Schedules come from ESPN, HockeyTech for the AHL and MLB for the minors; the Olympic tournaments have none, so the Scoreboard and the calendar have their games.

### The Roster (M on a team's page)

Who is on the team, in one of two styles, the same in every league. Y, or a click on the switch at the top right, goes from one to the other, and Settings keeps the choice (Game day → Roster style). It opens on the team's best player, or on the one you picked on the team's page or on The Player Board (on that player's card, in every sport but soccer).

**The Locker Room** hangs everybody's jersey in a stall along two walls, by position: football's offense at the left and its defense and kickers at the right, hockey's forwards and its defense and goalies, baseball's pitchers and its hitters, soccer's back and front, basketball's guards and its forwards and centers. The starters' stalls are lit, and a tag hangs on the jersey of anybody who is hurt (IR, IL, OUT, D doubtful, Q questionable) or on the practice squad (PS). Between the walls the picked player's stall stands open: a large photo, who that is, the season's numbers with their place in the league, the last games, the seasons, the awards and the latest note or headline. College football's hundred and more take both walls a half at a time.

**The Depth Chart** stands the starters at their places on the team's own field, court, ice, pitch or diamond, each in a photo, and lists who comes next under each, in red whoever cannot play. The tabs at the top turn to the other units: football's offense, defense and kicks, the NHL's lines, power play and penalty kill, and MORE, everybody without a place. At the right is the picked player's card, with everybody at that place in order.

| League | Who starts |
| --- | --- |
| NFL, NBA, NHL, MLB | who is first on ESPN's depth chart |
| College football and basketball, the WNBA, the AHL, Minor League Baseball, MLS, the NWSL and the Premier League | who started the last game, in soccer at the places of that day's formation; the rest by how much they have played |
| Men's college hockey | who has played the most games |

**The player card** (enter, or a second click on a player) is the next page in every sport but soccer: the player's season the way a video game of that sport would rate it, in a look of its own for each sport, with everybody's rating beside it or along the foot to go through. The ratings are sportst's own, worked out from the season's numbers and the plays (section 20 has the sources). They are not any video game's.

Football (the NFL and college), hockey (the NHL, the AHL and men's college) and baseball (MLB and the minors):

| On the card | Shows |
| --- | --- |
| OVERALL | the whole season as one number up to 99 beside the league's regulars at the same position (in baseball hitters, starters and relievers among themselves, in the minors those of the same level), and what kind of player that makes (possession receiver, shutdown defenseman, strikeout pitcher ...). The metal goes by it: bronze from 68, silver from 78, gold from 88, platinum from 95 |
| RATINGS, ATTRIBUTES | everything the position asks for, in groups: a quarterback's passing and decisions, a defender's coverage and tackling, a skater's shot and passes, a goalie's saves, a hitter's contact and eye, a pitcher's stuff and command. Each goes by how many of those regulars are better at it and stands beside the number it comes from. Few tries count for less |
| BADGES | what the player is among the best at: purple for the league's first 1%, gold 5%, silver 12%, bronze 25% |
| Football: FIELD MAP | the team's last ten games on a map of the field, from the words of the plays: a quarterback's throws and a receiver's targets by part of it, a back's runs by hole, the stops a defender made; red gained more than everybody's in those games, blue less. A kicker has the season's field goals by distance, a punter the average punt |
| Hockey: SHAPE OF THE GAME, SHOT MAP | the groups as a web with the league's middle in gold; on the rink goals and shots from each part of the ice, for a goalie saves and shots, red better than most from there, blue worse: the season's in the NHL, the last ten games' in the AHL |
| Baseball: STRIKE ZONE, PITCHES, SPRAY CHART | the average in each part of the strike zone, red hot and blue cold; what a pitcher throws, how each one moves, how hard and how often; where the balls go that are hit. Below Triple-A nobody tracks them: there it is how the ball left and who fielded it, off the bat, by the words of the season's plays |
| beside them | the season's numbers, the last games with the points or yards of each, the seasons, the awards and the vitals |

Basketball (the NBA, the WNBA, men's and women's college):

| On the card | Shows |
| --- | --- |
| OVERALL | the whole season as one number up to 99, and what kind of player that makes (two-way slasher, sharpshooting playmaker ...). It is John Hollinger's Game Score, a game's points, rebounds, assists, steals, blocks, misses and turnovers in one number, set beside everybody's in the league (in college the 800 players with the most minutes). The frame goes by it, from bronze, silver and gold by the gems to dark matter at 99 |
| ATTRIBUTES | twenty-one things in six groups (outside and inside scoring, playmaking, defense, rebounding, endurance), each on the same scale by how many of the league's regulars are better at it, beside the number it comes from. Few tries count for less |
| BADGES | what the player is among the best at: hall of fame for the league's first 1%, gold 5%, silver 12%, bronze 25% |
| HOT ZONES | the shots of the team's last ten games on the court: red where the player makes more of them than everybody in those games does from there (left and right taken together), blue where fewer, grey where it is about the same or fewer than three were tried |
| SCORING, FORM | where the season's points come from; the points in each of the last ten games |
| beside them | the season's numbers with their place in the league, the last games, the seasons, the awards, the vitals and the newest note or headline about the player |

**The whole card** (enter on the player card, in soccer at once) is the page behind: the players in a thin list on the left and everything there is about the picked one on the right, in boxes that fit themselves to the window: who that is beside the photo (any status but active in orange); LATEST, RotoWire's newest note or the latest headline about the player; STATS for this season, the last five, the career and the playoffs; LAST GAMES; BY SEASON; AWARDS; and TEAMS. A small screen trims the least important parts, then scrolls.

Both styles and the player card are drawn with pictures: they need Kitty, Ghostty or WezTerm and a window of 133x36 (136x38 with CRT mode on). Anywhere else the Roster is the whole card with its list. The cards come from ESPN's player pages, HockeyTech's for the AHL, MLB's for the minor leagues and College Hockey News's for college hockey; the photos of MLS, NWSL and Premier League players are the league's own. College baseball, college softball and the Olympic tournaments have no rosters.

### Stats (7), Playoffs (8), Betting (9) and Favorites (0)

These have sections of their own: the Stats tab in section 8, the playoffs and the championship odds in section 12, the lines, value picks and Ask Kim in section 9, and your teams in section 15.

### Rankings (#)

Every college sport has a Rankings tab after Betting. It opens on **Five by Five**, the whole ranking at once: a square card a team, five to a row, in the team's colours with its logo, its place, its record and how far it moved since the poll before (NEW for a team ranked for the first time this season, BACK for one that had dropped out). Beside the cards is a poster of the picked team, to begin with the first of your teams in the ranking or, without one, No. 1:

| On the poster | Shows |
| --- | --- |
| over and under its logo | its place, its name, its conference, its record and how it got there (No. 1 for five weeks running, up from 7th) |
| EVERY RANKING | its place in each poll and in the computers' rankings, with its first-place votes or its points |
| WEEK BY WEEK | its place in every poll of the season, a bar a week, yellow at No. 1 |
| LAST GAME, NEXT GAME | the two teams half and half with the score, or the day, the time and the TV; the bowl or the round, and the other team's rank that day; ON NOW with the clock while it plays; after the season its best win |
| BEST PLAYERS | its two leaders with their photos; in baseball and softball its best wins |

| Sport | The cards | The computers |
| --- | --- | --- |
| College football | the AP Top 25, the AFCA coaches' poll and, from November, the Playoff committee's rankings | ESPN's FPI |
| Men's and women's college basketball | the AP Top 25, the coaches' poll | the NCAA's NET, ESPN's BPI |
| Men's college hockey | USCHO's Top 20, then the five next in line | the NCAA's NPI |
| College baseball | D1Baseball's Top 25 | the NCAA's RPI |
| College softball | USA Softball's Top 25 | the NCAA's RPI |

PgDn goes on to **Every Ballot**: every poll side by side, a column each, and a line from a school's place in one to its place in the next, so that who is ranked alike everywhere and who is not shows at a glance; the picked school is a poster beside them, with its place in each. j / k go from school to school, h / l from poll to poll, [ and ] a week back or on, and enter opens the school's page. PgDn again goes on to the lists, and PgUp comes back. There every poll is a column, as many side by side as fit, each team with its record and its move (new for one unranked the week before). Under football's is the **field by seed**: the committee's twelve once it has picked them, before that the twelve its latest rankings would pick (each automatic bid marked, then the next in line), each with its record, the committee's rank and its conference. Under men's basketball's is **if the season ended today**: the AP poll's top 24 laid out as the NCAA tournament's top six seed lines with today's records, and each conference's ranked teams counted as a meter, a picture of where the top teams stand and not a bracketology. Hockey's, baseball's and softball's one poll has the NCAA's own ranking beside it, the ranked teams by conference, who else got votes and who dropped out.

Five by Five is drawn with pictures: it needs Kitty, Ghostty or WezTerm and a window of about 151x39 (154x41 in CRT mode). Anywhere else the tab is the lists.

### The NFL and college football

Ten of football's screens have a look of their own, in the manner of a modern football video game: slanted panels in the teams' colours, steel letters, the stadium at night, and a rating out of 99 for every team and player. The other tabs are as in every sport.

| Screen | What is on it |
| --- | --- |
| Overview (T) | **Game Week:** the game of the day, or on a day without one the game of the week. Both quarterbacks stand over their teams' ratings and what they have thrown for, with when and where it is, who shows it, the line and what it is played for. Around it are the playoffs as they stand, the league's leaders, the next games, the top story and the newest headlines |
| Scoreboard (1) | **Kickoff:** the picked game under the lights. It has the score with the clock, the down and the last play; before the game its start, the line, the total, both ratings and the chance to win. The week's other games are on tiles below it, sixteen to a page |
| Game Center (Z) | **Under Center:** the field from behind the team with the ball, and both line-ups on it with their photos and ratings. The blue line is the ball, the yellow one the line to gain. At the sides are the passer and the other team's best defender, with the drive and the last play under them; along the foot are the score, the clock, the down and the chance to win. Between two plays it draws up the last one, at the half and after the game the one that counted most. Before the game it shows both teams as they will line up |
| Scouting (2) | **Strength on Strength:** each team's best player at the sides. Between them is every unit against the one that has to stop it, each out of 99, with an arrow to the better one. Below are the three widest gaps, each with the player who makes it, and both teams' last five games |
| Boxscore (3) | **Game Ball:** everybody who played, rated for this one game, the best of the winners large with the numbers that count |
| Game Stats (4) | **The Breakdown:** the score by quarter with each team's rating for the night, the best players of both sides, the game's numbers as bars, and the chance to win with every score on it and the play that turned it |
| Plays (5) | **Play Call:** the picked play drawn up on the field from behind the offense, with who made it and what it did to the chance to win. The plays of its drive stand under it as cards, and every drive of the game runs along the top |
| Standings (6) | **Title Chase:** who leads each division or conference, or has won it, over those who are after it, with their records, ratings and seeds |
| Rankings (#) | **Front Runners**, college football only: the picked team on a poster with its ratings, its best wins and its next game, and the Top 25 as bars with how far each moved. Committee, AP or coaches, any week of the season |
| Roster (M on a team's page) | **First String:** the starters in their places on the field with photos and ratings, offense, defense or special teams, the bench by rating under them and the picked player large |

The ratings are sportst's own, not any video game's. A team's go by all it has done this season on offense and on defense beside the rest of its league, and the average team is 75. A player's is the one on the player's card, where the average starter is 75. In a rating for one game 50 is average, and 99 the best game anybody has. Colleges below the top division are not rated.

Who stands where goes by ESPN's depth chart in the NFL. In the colleges it goes by who started the last game, and in a game that is on by who is in its box score. No free source says who is on the field for a play, so the eleven are the starters. Where a play went is drawn from its words, such as "pass deep left".

These pages are drawn with pictures: they need Kitty, Ghostty or WezTerm and a window of about 155x38 (158x40 with CRT mode on). Anywhere else the tab is as in every sport. PgDn goes on to the plain page behind a tab's; in the Game Center the other styles are on Y.

### F1, NASCAR, golf and tennis

Sports of drivers and players rather than teams have tabs of their own. Each is a list on the left with the picked row in detail beside it, 118 columns and wider; on a narrower screen the detail opens in the list's place. Golf and tennis also come in three styles, drawn over these lists (below the table). A driver or player you star is starred on every one of them.

| Sport | Tabs |
| --- | --- |
| F1 | **Race:** in three styles (under this table); without pictures, in a small window or on PgDn, the Grand Prix weekend on now or next, every session with its start in your time zone, how far off it is and the TV, ✓ once run with who topped it; beside it the picked session: the race's, the sprint's or qualifying's results (grid, laps, time or gap, points, the fastest lap), practice's order with each driver's best lap and gap (from OpenF1, which answers between sessions), the grid before the race; under the sessions the championship's top five, the points still to race for and who can still win it, then the Grand Prix itself: the circuit's map beside its facts (the lap, the race distance, the lap record, how often it has been held, the most wins, when the circuit opened), who has won there as bars in the teams' colours, how many from pole, and last year's podium. Formula One's own logos for its Grands Prix may not be used without its licence, so the circuit's map stands in for one. **Schedule:** the season in three styles (below): every round in its circuit's shape, on a map or as a program, with its weekend, its winner, the circuit's facts and who has won there. The circuit's map also opens in a pop-up of its own, as large as the screen allows and as sharp (sportst asks Wikimedia for it at the size the pop-up needs; in Kitty and Ghostty, or drawn in blocks with Team logos drawn), on a light plate where its black lines would vanish on the dark screen, with the lap, the race, the lap record, when the circuit opened and who designed it under it, and the map's file on Wikimedia Commons, where its author and licence are; where Wikipedia has no map, it is sportst's own outline with the corners numbered. **Results:** in three styles (under this table); without pictures, or in a small window, every round raced, its winner and pole, and beside it the round in a page and a bit: the race flow (who led each lap, a lamp a lap in his team's colour with his code where he took the lead, and the flag under it: orange for the safety car, yellow for a virtual one, red for a red flag; from OpenF1), one table of the result (grid and the places made, laps, time or gap, points, the fastest lap) with the tyres each driver ran in his row (lamps the race long in each compound's colour, the stops marked and counted), every pit stop in columns, then qualifying (Q1, Q2, Q3) beside the sprint. **Standings:** who can still be champion, the drivers and the constructors (PgDn: the table, with the points, the wins, the gap and the most each can still reach); beside them the picked driver in full, laid out to need little scrolling: his photo beside who he is, his team's car in the top right corner (the same size for every driver: who he is wraps beside it), the season's numbers in a table, every finish as a column (drawn in Kitty and Ghostty: each race its own outlined column up to its place, a win glowing, a race not finished a red cross, the places marked down the side) and beside it, where there is room, his points against the leader's round by round, the head to head with his teammate in qualifying, races and points as rows of lamps, his career from Wikipedia, and the season round by round in bands (his grid slot, finish and points a column a round). His team's car also opens in a pop-up of its own (on the constructors' table, the picked team's): F1's picture of it as large as the screen allows and as sharp (sportst asks formula1.com for it at the size the pop-up needs; in Kitty and Ghostty, or drawn in blocks with Team logos drawn), who drives it over it, and the team's place in the constructors' championship and its drivers' places under it. **Stats** (in the three styles of section 8): every driver's season: wins, podiums, poles, top tens, fastest laps, DNFs, average finish and grid, best finish, qualifying against the teammate and sprint points. |
| NASCAR | The Cup, O'Reilly Auto Parts and Truck Series, each in full. **Race:** in the same three styles; without pictures, in a small window or on PgDn, the race weekend on now or next with every session, and while a session runs NASCAR's own timing: the running order with the gap or laps down, last and best laps, laps led, pit stops and the starting spot, under the lap, the stage and the flag, every 15 seconds; under the points, the track: its picture and facts (the lap, the turns and surface, the banking, when it opened, the seats) and who has won there this season and in the five before. **Schedule:** each series' season in three styles (below): every race in its track's shape, on a map or as a program, with its weekend, TV and radio, its winner, the track's facts, who has won there and the race's own logo. The track's map also opens in a pop-up of its own, drawn from above as large as the screen allows: an oval's turns, the start line and the way they go, and under it the lap, the race, its stages, the banking, the surface and the seats. **Results:** in the same three styles; without pictures, or in a small window, the finishing order with start, laps, laps led, points and status, then the race at a glance (who led lap by lap in the makes' colours and the flag, green or the cautions' yellow, each a row of lamps, with the stages marked; the laps each driver led as bars), each stage's top three, cautions, lead changes and the race's story. **Standings:** who makes the Chase, and by how many points (PgDn: the drivers' table with the seeding; g: the owners' and the manufacturers'); beside it the picked driver in full, laid out to need little scrolling: his photo beside who he is, his car small in the top right corner (the latest photo of it in his Wikipedia article that shows his number; none where his article has no photo of it), the season's numbers in a table, every finish as a column (drawn in Kitty and Ghostty: each race its own outlined column up to its place, a win glowing, the places marked down the side) and beside it, where there is room, his driver rating race by race from NASCAR's loop data (in Kitty and Ghostty a chart: a dot a race, gold for a win, his best ringed, on lines at 50, 100 and 150), his career from Wikipedia, and every race with start, finish, laps led and rating. The photo of his car also opens in a pop-up of its own, whole, as large as the screen allows and as sharp (sportst asks Wikimedia for it at the size the pop-up needs, no larger than the photo itself), with who he is over it, his season under it, and the photo's file on Wikimedia Commons, where its author and licence are. **Stats** (in the three styles of section 8): every driver's points, starts, wins, top fives and tens, poles, laps led, stage wins and points and DNFs. |
| PGA Tour golf | **Leaderboard:** this week's tournament: position, score to par, today's round, holes played or the tee time, each round and the total, places gained or lost, and the cut as a line across it (projected while the second round is on). **Scorecard:** the picked player's card hole by hole against par (eagles gold, birdies green, bogeys and worse red), front and back nine, every round, and the week's numbers. **Schedule:** the season (majors in gold) with each winner; beside it the picked tournament in full: where and when, its story from Wikipedia, its course's facts (par and yards, the nines, the par 3s and 5s, the longest and shortest holes, the designer, the purse and the winner's share, the defending champion, the record), the scorecard hole by hole, this week's leaderboard or the final one, the latest champions with the margin and the runner-up, and who has won it most; any tournament's leaderboard opens from it (under 118 columns enter opens the tournament first, and enter again its leaderboard). Its course opens in a pop-up, drawn as large as the screen allows from OpenStreetMap's map of it in Kitty and Ghostty: every hole numbered, a flag on each green, the fairways, tees, greens, bunkers, water, rough, woods, trees and cart paths, a north arrow and a scale (where the map has no course, its photo from Wikipedia). From the moment it starts sportst draws every course of the season ahead in the background, this week's first, so the pop-up opens at once: the maps of the 2026 and 2027 seasons' courses come inside sportst (as OpenStreetMap had them in December 2026), and a course not among them is fetched from OpenStreetMap and its map kept a month. The drawings are kept on disk, so only the first launch draws them all (about a minute, in the background at a low priority), and again only when the pop-up's size or CRT mode's colour changes. **Standings:** the FedExCup, with lines at the top 30, 50, 70 and 100 (PgDn: the table, with events, wins and money); beside it, under Season, the picked player: his photo, who he is, the season in tiles, where he ranks among the 150 in each part of his game as bars, his last events and his career from Wikipedia. **Stats** (in the three styles of section 8): the top 150's FedExCup points, money, wins, top tens, cuts, scoring average, driving distance and accuracy, greens in regulation, putting and birdies. |
| Tennis | The ATP and the WTA. **Matches:** the week's singles tournaments, live matches first, set by set with the seeds, countries, court and time, and beside each the server, ESPN's note, both rankings and the TV. **Draw:** a tournament's draw as a bracket, the sets each player won and the champion crowned; the Schedule opens any tournament's. **Schedule:** the tour's year, the Grand Slams in gold, every champion; beside it the picked tournament in full: where and when, its level, its story from Wikipedia, its venue's photo beside its facts (the surface, the draw, the prize money, the seats at the main court, when the venue opened, how long the tournament has been played, the defending champion), this year's final and semifinals (the round on now while it is played), how the top eight seeds did, the latest champions with the runner-up and the score, and who has won it most; any tournament's draw opens from it (under 118 columns enter opens the tournament first, and enter again its draw). Wikipedia has no article on many of the WTA's 125 events; there the pane has what ESPN has: the draw, and before the event last year's champion. **Rankings:** the ranking, with lines at the top eight, 32 and 100 (PgDn: the table, with the move since last week and the country); beside it the picked player: the photo, who they are, the ranking around them as bars, and the career from Wikipedia: won-lost, titles, best ranking and prize money, the Grand Slams, the Tour Finals and the Olympics, doubles and the team cups. |

**F1's and NASCAR's Race** comes in three styles. Y lists them, each drawn behind the list as the cursor comes to it, and the one you keep is used for F1 and NASCAR's three series alike (Settings → Game day → Race style too).

- **Victory Lane**, the one it starts with: who won, how, and what does it mean? The winner's photo and name in large letters, the winning margin in light bulbs, second and third on their steps. Under them how the race was won (the winner's place lap by lap and the laps that decided it), the championship, who won and lost the most places, the winners here and the whole order.
- **Trackside**: where is everybody? The circuit or the track, with every car on it where it was as the leader crossed the line, the running order beside it, and along the foot the race lap by lap: who led, the flag, the stops and the laps that made it. In qualifying it is the quickest lap, each sector in the colour of the quickest car there, and the two best laps' speed against each other.
- **The Lap Chart**: how did it unfold? A line a car, from its place on the grid to its place at the flag, with every stop, the safety cars and cautions, and who led; the gaps to the leader in F1; and beside it the picked driver's race and the laps that made it. Before the weekend it is the season so far, a column a race.

Each follows the weekend. Before it there is a countdown in light bulbs, the track, what to know about racing there and who has won here; once qualifying is run, the grid; while the race is on, the order as it stands. [ and ] go through the weekend's sessions, j / k from driver to driver, and a click does both.

On Trackside a race that is over plays back: space runs it, the cars going round and the order changing with them; h / l step a lap, , and . go to the next lap that made the race, - and + change the speed, and a click on the tape along the foot goes to that lap. The cars' places are worked out from every lap's time and the gaps, so they are right as each lap ends and at an even speed in between.

PgDn opens every table of the weekend, as the table above has it, and PgUp comes back. NASCAR's cars are on the track while a race is on, from its own live timing. OpenF1, where F1's gaps come from, is closed to the public while a session is on: until it ends F1 has the running order alone.

**The Finishing Order** is one PgDn behind the Race tab's styles, and behind the Cut Line on Standings: the plain lists, drawn. On Race every car of the picked session is a line in its team's colours (in NASCAR its make's), with the driver's photo, the car or its number, and a bar for how far behind the winner it finished, or why it did not; beside them are the track and who has won on it. On Standings it is the championship, a line a driver with the wins and the points and how far behind the leader, the picked one a poster with every race of the season as a square in the colour of the finish; in NASCAR the Chase's sixteen stand apart from those who missed it. j / k go from driver to driver, enter opens the driver's page, [ and ] another race, and `g` the weekend's other sessions. `g` on Standings has **The Paddock**: F1's constructors as cars in lanes, each as far along as its points, the picked one a poster with its two drivers; NASCAR's owners a line a car, and its makes as bars. PgDn again has the plain list.

The styles are drawn with pictures: they need Kitty, Ghostty or WezTerm and a window of about 155x40.

**F1's and NASCAR's Schedule** comes in three styles. Y lists them, each drawn behind the list as the cursor comes to it, and the one you keep is used for F1 and NASCAR's three series alike (Settings → Game day → Racing Schedule style too).

- **The Neon Wall**, the one it starts with: the whole season at once. A neon sign for every race, in its track's shape: lit in the colour of the team (in NASCAR the make) that won, with the winner's name; in bulbs for the next one; dark for those to come, with who won there last. Over the wall is every winner, a bulb a win; along its foot the picked race: the time left in bulbs, the weekend and who wins there, or once it is run the first three and the race in numbers.
- **The World Tour**: where the season goes. The world with Europe closer beside it, or the United States with the Southeast closer, in lamps; every stop in its winner's colour, the way from one to the next, and night over the world as it will lie when the picked race starts. Under the map is a boarding pass for that race: the miles from the last one, the weekend in your time and at the track, and where they go next.
- **The Race Program**: one race at a time. A poster of the track in its true shape, under the sky as it is there at the start (day, dusk or night; in F1 with a car on the road, the winner's once the race is run), beside pages with the time left, the weekend, the track in numbers, the last race there and who wins there; once the race is run, the first three, the race in numbers and the rest of the ten with the places each gained or lost.

The three share a second page: the race's and its track's story from Wikipedia, the last race there in order, and everybody who has won it since it was first run. The tab goes back three seasons and on to the newest calendar, and opens on the next season from a week after the last race.

The styles are drawn with pictures: they need Kitty, Ghostty or WezTerm and a window of about 152x40. Anywhere else the tab is a list of the season (S a sprint weekend, ◆ a race of the Chase) with the picked race in full beside it: the weekend's sessions, the track's facts, who has won there, the last race and the race's story, with the race's logo in the top right corner (in F1 the circuit's map in its place, as above).

**F1's and NASCAR's Results** come in three styles. Y lists them, each drawn behind the list as the cursor comes to it, and the one you keep is used for F1 and NASCAR's three series alike (Settings → Game day → Racing Results style too).

- **Photo Finish**, the one it starts with: how close was it? The winner in large letters and the winning margin in light bulbs over the last straight at the moment the winner crossed the line, each car standing its gap behind (the far ones drawn closer together). Then how the race was won in a few sentences, with a lamp a lap in the leader's colour; the whole order, with the places each driver won or lost since the start; and six cards for who stood out, for better or worse.
- **The Big Board**: how does it fit the season? A split-flap board with a row a driver and a flap a race, coloured by where each finished, this race framed in gold; the rows go as the drivers finished or, on s, in championship order. Under it are the winner, the moments that decided the race and the championship after it.
- **The Pylon**: what did each driver do? The finishing order on a tall LED pylon; pick a driver on it for the place held on every lap over everybody else's, the pace lap by lap, every stop, how the numbers rank in the field and the season so far.

h / l go from race to race, or a click on a tile of the season along the top; j / k go from driver to driver, and the one picked stays picked in the next race and the next style. PgDn opens the second page the three share, with every number of the race: each driver's laps, best lap, qualifying and stops in F1, NASCAR's loop data and pit stops in NASCAR, everybody's place through the race, the cautions, the stages, the sprint, the penalties and every race of the season. Enter opens the picked driver's season on Standings. A race's laps come from OpenF1 and from NASCAR's own feeds a moment after its result; until they do, each style shows what the result alone can say.

The styles are drawn with pictures: they need Kitty, Ghostty or WezTerm and a window of about 120x30 (three rows more in CRT mode). Anywhere else Results is the season's list with the picked race in full beside it, as the table above has it.

Each also has a **Betting** tab (F1's and NASCAR's as **The Contenders**: everybody in the picked market as large as the chance Kalshi's traders give, the likeliest in the middle with the photo, and what $10 would win on each; h / l go along the row, j / k to another market, PgDn to every price) of Kalshi's open markets as chances (the next race's or tournament's winner, an F1 race's by its Grand Prix, an F1 podium, a tennis match, the championships), the picked one's whole field as bars on a scale of chances with its lines marked (drawn in Kitty and Ghostty; F1's in the teams' colours, NASCAR's in the makes'; section 9), and a **Favorites** tab of drivers or players.

**Golf and tennis in three styles (Y).** The one you keep is used on every golf and tennis tab but Favorites, men's and women's. Y lists them, each drawn behind the list as the cursor comes to it: enter keeps it, esc puts the one before back. So does a click on the style's name over the tab, and Settings → Game day → Golf and tennis style.

| | The Contenders: who is winning, and how | The Old Club: the score at a glance | The Grounds: where it is played |
| --- | --- | --- | --- |
| Golf: Leaderboard | the best placed as lines through the round, hole by hole, and what it takes to catch them | the board by the 18th green: everybody's total after every hole | the course from above, with the golfers on the holes they are playing |
| Scorecard | a golfer's line beside the leader's, and every hole against the field's average | the card in pencil | a yardage book: every hole from the tee to the flag, with what the golfer took there |
| Standings | the first ten, each standing as high as their points | the order in gold leaf, with the playoffs' lines | a driving range, each ball as far out as its golfer has points |
| Stats | every golfer of the season on eight scales | the first eight in eight numbers | eight numbers, each where it happens on a hole |
| Tennis: Matches | one match in full, the rest of the day under it | the order of play, a column for each court | every match on its own court |
| Draw | how the last two got there | the sheet on the clubhouse wall, everybody's way through it in pencil | the last 32 at the two ends of a court, every winner a step nearer the net |
| Rankings | the first ten, each standing as high as their points | a ladder of name tags | everybody's year, surface by surface |
| Both: Schedule | who won each tournament, the majors on top | the season's fixtures on one board | every course or court of the season from above |
| Betting | the nine likeliest, each as large as the chance | the field and its prices in chalk | closest to the pin; the court shared out by the chances |
| Favorites | each one's season as a line | a locker for each | the season course by course, or court by court |

PgDn goes on to **Hole by Hole** in golf and **Every Court** in tennis (below), then to the lists, with every number, at whoever was picked; PgUp comes back. On golf's Standings and tennis's Rankings the lists are the Cut Line, which Y can also put in the style's place for that tab alone. On golf's Stats tab Y has The Stat Board, The Card Set and Team Select too, for that tab alone. Favorites opens on The Rafters as in every league (section 15), and Y has these three there for that tab alone. The picker's last choice, The Lists, leaves the styles out altogether. Between a tour's tournaments the tabs stay on the last one played and say what comes next; a season's Schedule goes on to the next one once the last tournament is over.

The styles are drawn with pictures: they need Kitty, Ghostty or WezTerm and a window of about 169x43 (172x45 with CRT mode on). Anywhere else the tabs are the lists. Each player's season is put together from how every tournament of it ended, which takes about a minute the first time and is then kept.

**Hole by Hole** is golf one PgDn behind a style. The Leaderboard has every hole of every golfer as a square in the colour of its score (an eagle gold, a birdie green, a bogey red), a round at a time or the whole week, with how the field played each hole along the foot and the picked golfer beside it: the photo, the rounds, all 72 holes and the week in numbers. The Scorecard is one golfer's week, a line a round, against the field's average, with the score hole by hole as a line beside the leader's. The Schedule is a wall of the season's tournaments, each with its winner; the FedExCup, the Stats and the odds are boards. j / k go from golfer to golfer, h / l from round to round, enter opens the card, and [ and ] go to another tournament.

**Every Court** is tennis one PgDn behind a style. Matches has each match of the picked round as a court in its players' countries' colours, with the flags, the seeds and the sets, and the final or the picked match large beside them; the Draw is the way to the champion, who beat whom from the groups or the first round on; the Schedule is a wall of the season, a tile a tournament with its last champion's photo, the Grand Slams in gold; the Rankings and the odds are boards. h, j, k and l go from match to match, [ and ] from round to round, enter opens the player, `d` the draw and `n` another tournament.

Both need the styles' own window; in a smaller one PgDn goes straight to the lists.

### WWE and AEW

Wrestling goes by shows: Raw, SmackDown, NXT and the big nights in WWE, Dynamite, Collision and the big nights in AEW. Both leagues have the same fifteen screens, in the manner of a wrestling video game: an arena's lights, steel letters, the wrestlers' own portraits at full height and the real belts, red, blue and silver for WWE's three shows, gold on black for AEW.

| Screen | What is on it |
| --- | --- |
| Overview (T, the league alone) | **Showtime:** the show that is on or the next one with its main event, when it starts, the rest of its card, the champions, how long until the next big night, and the news |
| 1 Match Card | every show of the last year and of the weeks to come down the side, the picked one's matches as tiles round its main event with sportst's call on each; once it has been on, who won and how |
| 2 Face to Face | the two sides of a match: who they are, a year's record, the last five, the title matches, how long their matches take, what happened between them before, and four bars out of 99 |
| 3 Match Report | how a match ended: the winner with the belt, the finish and its time, its stars, what sportst had said before the bell, what it changes, the title's last reigns or the winner's way there, and the rest of the night |
| 4 Show Report | the night in numbers: every match as long as it took, the best one and what made it that, and dials that set the night beside an average show |
| 5 Run Sheet | everything that happened on a show from its first minute to its last, the talking too, out of the league's own report, with a clip where there is one |
| 6 Champions | **The Gold:** every belt, who holds it and for how many days, the picked champion large with the defenses so far and the next one. Enter opens the title's **Lineage**: its reigns as towers, as tall as they were long, the longest of them and who had the most |
| 7 Leaders | **The Tally:** who leads in twelve numbers, four at a time, the men over the women: wins, streaks, title matches, hours in the ring, days as champion, upsets |
| 8 The Road | a board along the road for every show up to the next big night, and the ones after it. A tournament (the King of the Ring, the Continental Classic) has every match of it there, up to the winner |
| 9 Odds | **The Call:** sportst's chance for every match to come and the fair price for it, how often its favorite has won, and the upsets it saw least coming |
| # Rankings | **Pecking Order:** the men and the women by sportst's own rating, with who moved since last week |
| Ringside (Z) | the ring while a show is on, the picked match on the arena's wall of screens, the card filling up beside it and the newest clips; between shows the last one |
| Pick Your Corner (M) | the whole roster: put any two in the corners and read what would come of it |
| Spotlight (enter on a wrestler) | one wrestler in full: a year in numbers, seven attributes out of 99, the finishers, the titles won, whom they met most, the next match and the last ones |

**No result before its time.** Some shows are recorded days before they are on, and how they ended is on the internet long before that. sportst keeps it to itself: a show's results come up once it has been on, half an hour after it was to end at the earliest (mostly within two hours, now and then not before the next morning), on the pages, in the lists, in your favorites and in the one-shot modes alike. Who won comes first, how long the matches were about a day later; until then the Show Report says that the times are still to come. Ringside goes by what the league itself gives out from the start of the show until the results are in, its clips and its report; a match it has said nothing of yet has -:-- for its time.

**sportst's own numbers.** There is no official rating of wrestlers, so sportst works one out of every match of the last twelve months, one after the other: a win lifts a wrestler more over somebody better, and more where a title was at stake. The place in that order is the number out of 99, and the ratings of the two sides give each one's chance, with some more for a champion, as most of them keep the title. The stars go by who was in a match, how even it was, what was at stake and how long it went. The Call keeps count of how often it was right. No sportsbook in sportst's sources has lines on wrestling; where Kalshi lists a match, its price stands beside sportst's.

The pages are drawn with pictures: they need Kitty, Ghostty or WezTerm and a window of about 149x36 (153x38 with CRT mode on). Anywhere else each tab is a list with the same on it in words, which is also one PgDn behind every page.

### Hockey's own look: The Rink (NHL, AHL, college hockey)

Nine screens in the manner of a modern hockey video game: a rink at night, the players cut out of their photos, slanted plates in the teams' colours and big letters that lean. The NHL, the AHL and men's college hockey have the same nine, each with what its league gives out.

| Screen | What is on it |
| --- | --- |
| Overview (T, the league alone) | **Home Ice:** the game of the day on the ice with each side's leader in points, and on the scoreboard over them the score or the start, the channel, the line and the total; beside it the day's other games and the next days, along the foot the league's leaders. The picked game goes on the ice |
| 2 Scouting | **Morning Skate:** each attack against the goalie it will face: the team's top scorer, the goalie, what the attack does a game against what the defense lets in, with the places in the league; both teams' last five games, who is out (the top scorers in the AHL and college hockey, where nobody lists the injured) and sportst's call |
| 3 Boxscore | **Three Stars:** the game's three stars in their spotlights, the league's own or, where it names none, those with the best game; under them both teams' lines. The NHL's are the ones that played together, by its shift charts. Every player is rated for this one game: 50 is an average game in that league, 99 the best |
| 4 Game Stats | **Intermission:** every shot on goal where it was taken, the goals lit up with the scorer's number on a pin (a click shows that goal on Plays), the goals by period on the board over center ice, and under it what both teams did set against each other |
| 5 Plays | **Light the Lamp:** the goals one by one: who scored and from where, who set it up, what it made of the score and of the game, and its clip (▶); along the foot the game's clock with every goal and penalty. A shootout has all its tries |
| 6 Standings | **The Blue Line:** whoever would play on if the season ended today stands over the line, the next ones under it: the divisions and the wild cards in the NHL, the divisions in the AHL, the sixteen of the NCAA tournament in college hockey |
| 9 Betting | **The Puck Line:** the picked game with its two goalies, each side's chance, the moneyline, the puck line and the total with their prices, sportst's verdict, and what speaks for that bet and against it; the day's other games beside it. No book prices the AHL or college hockey, so sportst's chances and the score it expects stand there. The results are Three for Three |
| Game Center (Z) | **Rinkside:** every shot on the ice, the latest goal as the headline with the one who scored it, the last plays, who is pressing, and both teams' best; a power play with its time left and an empty net under the clock. Before the game both top scorers, how sportst has it ending and each side's last ten; once it is over the first star |
| Roster (M on a team's page) | **Line Change:** the four lines, the pairs and the goalies as they come over the boards, each with photo, rating, points and games, the others under them; the picked one large beside them with what the rating is made of and the season. The NHL's come from the depth chart; nobody lists the AHL's and the colleges', so there the lines go by points |

**The ratings** are sportst's own, out of 99: on Line Change, Home Ice and beside the players on Rinkside the season's beside everybody in the league, as on the player card; on Three Stars one game's, as on Out of 99 (Game Stats, above).

Y goes on to the styles that every sport has, PgDn to the plain page. The pages are drawn with pictures: they need Kitty, Ghostty or WezTerm and a window of about 145x36 (148x39 with CRT mode and the live wire on).

### Settings (O, the last tab)

**The Control Room.** Every setting is a control on one desk, the same desk in every league: a button for each choice, a switch with a lamp along its top, a knob in a ring of lamps for a number, a fader from 0 to 10 for each CRT effect. A control stands lit as it is set, wears a white lamp while it is not as it came, and goes dark where it does nothing in the league on screen (the style of the Race tab outside racing, say; the row over the desk counts them). Over the desk two monitors show the picked control: ON THE AIR as it is now, PREVIEW as the next press makes it, so that you see a change before you make it. They show small pictures of sportst's own pages in the league's sport: a tab in its two styles, the rail and a game in two colour schemes, the same text with less and more of a CRT effect. Beside them the prompter says what the setting does, how it came and the keys for it, and the rack has a lamp for each of sportst's sources: bright, it answered this run; red, its last request failed; unlit, this league does not use it.

| On the desk | What it has |
| --- | --- |
| THE PICTURE | the layout, the rail's width and its leagues, the colour scheme and the background, logos, meters, real pictures, court lines, the terminal's font and its size, team colours |
| THE SIGNAL | the ESPN host asked first, how often sportst asks and how long it waits, headlines, the extra stat services, which college football games |
| THE SWITCHER | the style of the Game Center, of a team's page, of its Roster and of every tab that has more than one |
| ON THE AIR | Around the Leagues, how your teams' cards turn, the live wire, score alerts with their bell and banner, the mouse |
| THE TAPE MACHINE | what plays clips and highlights |
| THE BETTING DESK | whose lines, how readily sportst bets, what it reads, the edges it takes and the ones it warns of |
| UPSET WATCH | the alerts, their bell and colour, and what counts as a favourite |
| THE TUBE | CRT mode, its phosphor, and a fader for every effect: gold ones work in any colour terminal, blue ones where pictures show |
| THE MASTER | the league sportst starts in, and what used to be under Actions: save now, reload config.json, ask every source again, empty the cache, forget the kept lines, reset |
| the rack | About sportst: THIS MACHINE (its System card), THE SOURCES, PROBLEMS, EVERY KEY, COMMAND LINE and CREDITS |

A change is used at once and saved as you go. `/` finds a control by its name, by one of its choices or by what it does, so any setting this README names by its place (Settings → Display → Pictures) is `/` and a word of it away. Long lists (the colour schemes, the fonts, the sportsbooks), the box to type a number and the long texts open over the desk. The striped buttons cannot be taken back - emptying the cache, forgetting the lines, resetting - and ask you to type yes.

The room needs a terminal that shows pictures (section 14) and a window of about 173x43. Anywhere else the tab is a list of titles, each opening a card:

**The titles and cards.** On the left, the setting groups (General, Display, Game day, Data sources, Betting, Upset watch, Clips and Actions), each with a gold count of its settings that differ from the default ("this run" in orange when A, + or - changed one for this run only). On the right, About sportst: its version, System (Python, the terminal's size, colours and pictures, CRT mode, uptime and requests, where config.json and the cache are and the cache's size, how clips and highlights play, your favorites), Data sources (every source, its host and how this run's requests to it went), Recent problems, Controls (every key), Command line, and Credits (whose the data, logos, photos and maps are, and on what terms: section 23). In Kitty and Ghostty the credits are **The Credits**, a window over the tab: a wall of plates, one for each source, with a lamp on those asked in this run, and beside them what sportst shows of the picked one, its credit and terms, and how often it was asked and answered; `/` finds one by its name. Enter, space or a second click opens a title's card.

A group's card explains the picked setting: its default, its config.json name, and whether it takes effect now or at the next start; a gold value differs from the default. Display has the Layout (Clubhouse or Classic), Rail (compact or expanded), Rail leagues (those it lists: the ones in season, or every one), League name turns (the wordmark turning into a league's name as you pick it), League bands on Today (the faint bands behind the Overview's Today list), the Colour scheme (enter lists them all under their headings, and the app behind the list shows each one as you move to it), Meters and Terminal font: h / l step through the monospaced fonts installed and the terminal switches to each a moment after you stop (Kitty and Tilix; in Ghostty, and other terminals, enter copies the line for its config), enter lists them all, and R puts the terminal's own back. A new font changes the cell's shape, so the terminal's rows and columns change with it; Font size, just under it, brings them back near. Every change is saved at once and all but the start-up league apply immediately. In Display, enter on CRT effects opens its card (section 14). Actions: save now (with the auto-refresh state and interval), reload config.json after editing it by hand, refresh all data, clear the logo and page cache, clear the betting-line history, and reset every setting (favorites and team colour overrides are kept); clearing and resetting ask you to type yes.

### The Game Center (Z, on any game)

Z puts the picked game full screen from any tab and keeps it live (every ten seconds while it is played), in every league and Olympic tournament; esc comes back. Where a league's scoreboard stands still while its plays go on (a field goal that is not in the score yet), the score and the clock follow the plays. It has three styles, and the one picked is the one every sport and league uses. Y opens the picker, and each style is drawn behind it as the cursor moves to it: enter keeps it, esc puts the one before back. So does a click on the style's name at the top (◧ UNDER THE LIGHTS), and Settings → Game day → Game Center style.

**Under the Lights**, the one it starts with, is the game as you would see it from the stands. Across the top run both teams' panels in their colours: logo, rank, name, season record and conference record, the score in big figures. Between them are the clock in light bulbs, the period and the chance to win as a gauge of thin stripes, each side's number at its end. Under the panels are the stands with the floodlights on, and the ribbon board with the teams' numbers, the visitors' left of each name and the home side's right of it. Then comes the ground itself, as wide as the screen, with the home team's logo on it and everything drawn where it happened:

| Sport | On the ground | On the panels |
| --- | --- | --- |
| Football | the drive that is on: each throw an arc, each run a line along the grass, with its yards; the last play in gold under the photo of who made it; the ball's line in blue, the line to gain in yellow, and the down and distance on an arrow painted the way the offense goes. A drive that scored stays until the kickoff, a field goal as an arc between the posts. At halftime and after the final, every score with its scorer | timeouts, a photo of a real ball by the team that has it |
| Basketball | every shot of both teams, ● in and × out, and each side's last two baskets through the air with the scorer's photo | timeouts, team fouls and BONUS, the ball by the team that has it |
| Hockey | every shot on goal, each goal glowing red under its scorer's photo; a POWER PLAY with the time left and an EMPTY NET in words on the ice. The Olympics and a college game being played have no shot locations, so there the goals stand in the order they came | shots on goal, the timeout |
| Baseball, softball | every hit in the air to where it came down, home runs in gold; the runners on their bases, the pitcher and the batter, each a photo in its place. Between half innings and after the final, who hit the home runs | the inning with the balls, strikes and outs in lamps; hits and errors |
| Soccer | every shot and where it went, each goal with its scorer's photo and the minute | the penalties, when it comes to those |

Along the foot are each side's three best players (in basketball its three top scorers), a photo and one large number each, and between them the last play in one big sentence (a football play the officials look at again says so in every style: Under review, then Call upheld or Call reversed). **Before the start** each side's best stand large on their own half of the ground, the start is in the bulbs (counting down by the second in the last hour), the ribbon has the place, the weather and the channel, and the foot the betting line with where it opened. **After the final** the winner's score turns gold, the loser's side goes dark, and between the players are the score by period and how the game went; a postponed, suspended or delayed game says so. A bowl's logo lies on the grass, and the College Football Playoff's or a rivalry's trophy stands on the side line, from your own photo of it (section 14).

What is new moves. A team that scores has its logo lit in its two colours, its score burns, and the score runs round the stands on the ribbon board. In hockey and soccer a new shot blinks five times and a goal ten; hockey's shots on goal blink when they change, a player's photo pulses white three times when the number beside it changes, and basketball's ball fades in and out by the team that has it. Under the Lights is one large picture, so a game you open or step to is a little soft at first and sharp a moment later. It needs Kitty, Ghostty or WezTerm and a window of 118x34. In a terminal that shows no pictures Broadcast takes its place, and the top line says why.

**Broadcast** and **Square cards** set the game out in parts round the sport's picture:

| Style | The layout |
| --- | --- |
| **Broadcast** | TV graphics: a scorebug strip across the top in the teams' colours (each logo straight on its team's colour, its outline glowing in the team's alternate colour so that it stands out there - Indiana's crimson trident on its crimson ringed in white - the title bar beside it with the shots on goal, fouls or timeouts under the name on chips of the slab's shade and football's ball beside the timeouts of the team that has it, the score in bulbs on a slab of the team's colour darkened almost to a scoreboard's black, the clock between on black with a gold rim, everything straight on its own colour and a thin rule under the strip), the last play on a gold lower third, the sport's picture as the main shot with the line score and the game's numbers on gold-plated panels beside it, and the players, team stats, win probability and plays along the foot. In football the drive chart is the main shot on its own (the down and distance under it while the game is on), and the foot is tall enough for three leaders and more team stats; when a leader's numbers change, the outline of their photo pulses three times in a white glow |
| **Square cards** | every part on a square card with its title in the border, in the same place in every sport: the score card (title bars, logos, the scores in bulbs with football's ball between the logo and the score of the team that has it, and between them the clock in bulbs, the period under it, and the win probability as an LED gauge of thin stripes with each side's number at its end, 64 and 36, the only win probability on the screen), then the picture, the line score and the game's numbers, the players with their photos (basketball's and college hockey's Top performers, football's leaders, soccer's best; on a narrow screen basketball's shot chart gives up to a dozen columns for them and football's are a little smaller), and the team stats (as many as their card holds) and plays |

In both, the scores and the clock (the inning in baseball) are in light bulbs like an old stadium scoreboard: real glowing bulbs in Kitty or Ghostty, ● bulbs in text. Each team's title bar, in its colours, gives its rank, name and records: in the college sports its rank in the poll before the name (the rank ESPN's scoreboard carries; D1Baseball's Top 25 in baseball), then the season record and, where there is one, the record in conference games with the conference's name, as `#13 INDIANA HOOSIERS  12-0 · 2-0 BIG TEN`. The NFL's is against its own conference (AFC or NFC), the NBA's and WNBA's East or West, college football's, basketball's and hockey's (College Hockey News's table) the team's conference; the NHL, the AHL, baseball, softball and soccer show the season record alone. A game finished before yesterday keeps the records the scoreboard gave it, as they stood after it (the pros' season record alone). A narrow screen shortens the name first.

| Sport | The parts |
| --- | --- |
| Football | the **DRIVE CHART**: every drive a bar in the offense's colours from where it began to where it ended, its result on a chip (TD, FG, PUNT, INT, FUMBLE, DOWNS ...) with its plays, yards and time, the drive under way running to the ball ● and the line to gain ┃, the down and distance under it (in Square cards THE FIELD, with the ball on it, is over the drives while the game is on); BY QUARTER over THE GAME: THE LINE (who is covering) and BIGGEST PLAY; a football beside the team that has it (in Kitty and Ghostty a photo of a real ball: the NFL's in the NFL; in college the home team's conference's, the NCAA's for the rest) and each team's timeouts; **LEADERS**, the top three by fantasy points with photo and line |
| Basketball | a TV-style scorebug by each team (possession, its yellow P fading in and out the whole time, fouls this period, BONUS, timeouts); the **SHOT CHART** on two half courts; BY QUARTER over THE GAME (runs, lead changes and ties, biggest leads, team fouls, paint and fast-break points, turnovers); **TOP PERFORMERS**, each side's best, up to four, by game score, foul trouble in amber and red |
| Hockey | a scorebug by each team (shots on goal, which blink five times when they change, POWER PLAY or SHORT-HANDED with the time left, EMPTY NET, the timeout); **SHOTS ON GOAL** on the rink with every goal (a new shot blinks five times, a goal ten); BY PERIOD over THE GAME (shots, power plays, faceoffs, hits); **GOALS** and **GOALIES**, each goal's line and each goalie's on a faint band of the team's colour, a shootout in one line under the goals; college hockey: the rink from College Hockey News's shot chart after the final, xG in THE GAME and **TOP PERFORMERS** by game score in the goals' place, each side's best in his photo; the Olympics and a college game being played have no shot locations, so their goals run on a timeline |
| Baseball | **THE DIAMOND** (the runners, the count and outs, the pitcher's and batter's day, the last pitch; SCORING PLAYS after the final); BY INNING over THE GAME, the best by fantasy points and after the final the winning, losing and saving pitchers; **PITCHING**, each team's pitchers in order with W, L and S |
| Soccer | the **SHOT MAP** (MLS): the pitch with every shot, ∘ off target or blocked, • on target, ● a goal, each side's shots and xG over it (in Kitty, Ghostty and WezTerm a real pitch, each shot sized by its expected goals); **THE MATCH**, a timeline with goals ● and cards ▮ (in Kitty and Ghostty a drawn track, each goal a ball in its scorer's colours and each card a card), then possession (a bar in the two sides' colours), shots, on target, xG, corners, fouls, saves and offsides; **TOP PERFORMERS** by fantasy points, each side's best in his photo; **GOALS** and **CARDS**; the minute in big digits |

Hockey's **TEAM STATS** run to fifteen rows, each a two-colour bar between the sides' numbers: shots on goal, shooting %, save %, the power play (goals of chances), power-play %, penalty kill %, short-handed goals, faceoffs won, faceoff %, hits, blocked shots, takeaways, giveaways, penalties and penalty minutes, all from the box score each league already gives (ESPN's for the NHL, HockeyTech's for the AHL, NCAA.com's for college hockey). A stat a league does not keep is left out, and where the card is short the last ones go first.

Every sport adds WIN PROBABILITY (ESPN's model: in Broadcast the game's swing as a line, each team's chance now before its abbreviation at its end, 38% NYG at the top and 62% IND at the bottom; in Square cards the gauge), TEAM STATS and LAST PLAYS (football's DRIVE, soccer's COMMENTARY). ESPN keeps no win probability for soccer or college hockey, so there it is sportst's own model (soccer's, in Kitty and Ghostty, the three chances stacked as on Game Stats), minute by minute, its title saying so with the chance of a draw (a tie): MLS's starts from the betting line (each side's goals to come as the three-way moneyline and the total price them) and moves with the score, the minutes left with the added time, and red cards; college hockey's starts from the two records (a home edge off neutral ice) and moves with the score and the clock, with five minutes of three on three before a regular-season tie and sudden death in the postseason. A score flashes a banner in the scoring team's colours (TOUCHDOWN, FIELD GOAL, EXTRA POINT, GOAL, RUN SCORES) and its bulbs white; the end flashes FINAL and the loser's bulbs burn low. Before the start it counts down over THE MATCHUP (the line, ESPN's predictor, the weather, the probable pitchers, form, venue, TV) and SEASON LEADERS.

While a game is on both have the live scorebugs (basketball's fouls and bonus, hockey's power play and empty net, football's ball and timeouts) and basketball's and the NHL's timeouts left, ● left and ○ used (Broadcast on a chip under the name, Square cards under the logo). College football's timeouts are counted from the plays, since ESPN takes the breaks for television off a side's three too.

**In a small window** no style fits: Broadcast and Square cards need 120x34. The Game Center is a plain page there, the title bars, the score, the clock and the same parts on cards, as many as there is room for, and the top line says what the picked style needs.

**The glow and the blink.** In Broadcast and Square cards, when a team scores, its logo's outline (in text, its badge's) pulses for three seconds in its two colours in turn: when LSU scores, purple, then gold. Highlighting a final on the Scoreboard lights the winner's logo the same way for five seconds. With pictures the logo stands with room round it, so the whole glow shows and fades out before the edge of its box: on the Scoreboard the glow takes the blank line over the logo and a line under it, and in the Game Center, whose logo boxes have no line to spare, each logo is drawn a little smaller in its box. While a game is on, a football LEADER's or basketball TOP PERFORMER's new numbers blink yellow five times, with a yellow outline blinking round his photo; in the Broadcast style the outline of the photo pulses three times in a white glow instead, the way a scoring team's logo does (the name lights up white where there is no photo). Hockey's shots on goal blink yellow five times each time the number changes, in every style, and on the rink a shot new since the last refresh blinks five times, a goal ten. Basketball's yellow P beside the team with the ball fades in and out the whole time a game is on, in every style, without redrawing the rest of the screen. Each goal's line under GOALS and each goalie's under GOALIES lie on a faint band of the team's colour, as faint as the league bands in the Overview's Today list (a picture in Kitty, Ghostty and WezTerm; a tinted background in a 256-colour terminal). All of it works in CRT mode.

j / k (or h / l, the arrows, the wheel) step through the day's other games; enter opens the box score (the scouting report before the start). The Game Center needs 50x10. On the plain page a short screen gives up the sport's picture first (below about 30 rows), then the top row of cards, then win probability; the sport's key card needs about 82 columns in hockey, 100 in soccer, 104 in baseball and 110 in football, basketball's TOP PERFORMERS about 125.

**The Event Center.** On an Olympic event from Wikipedia, Z shows the podium in gold, silver and bronze with each medallist and nation in its colours, the final's table and the event's facts (venue, dates, competitors, the winning mark). j / k step through the sport's events and enter opens every round's results.

### Around the Leagues and the BottomLine

In the Clubhouse layout the day's scores are on the rail, whichever league is on screen: under each league's name its games on now, your teams' first with a ★, or else its next one, with a new page every few seconds. In the Classic layout, and when the rail folds into the strip, they are the BottomLine, a sports channel's ticker on the row above the bottom line: one league at a time, a new page every five seconds, your teams first under ★ YOUR TEAMS. A game reads away team first: `KC 24 BUF 21 2:13 4th`, `MSU 10 9 UCLA 28 F` (9 is UCLA's ranking) or `HOU ATL 7:30p`. A click on a game opens it. Settings → Game day → Around the Leagues: auto (the BottomLine on terminals 30 rows or taller; the default), on or off (off hides the rail's too).

### The live wire (every league)

While the league on screen has a game on, and for five minutes after, the wire runs along the app's last row as a marquee, under the rail too: right to left, a cell at a time at a steady nine a second, behind THE WIRE and the league's name. Each tag (▲ UPSET ALERT, BIG NIGHT, GOAL, FINAL ...) is a square bar in the tag's own colour, then come the story, the score (the teams in their colours, the side ahead in bold) and the clock; the games being played run under one ON NOW bar, a dot apart, with a diamond between the rest:

```
 THE WIRE  CBB   ▌ ▲ UPSET ALERT  Missouri leads #24 Nebraska   MIZ 67  NEB 64  2:34 2nd    ◆    ▌ ON NOW   MIZ 67  NEB 64  2:34 2nd   ·   KU 22  CONN 33  3:11 1st
```

The rail keeps Around the Leagues meanwhile. In the Classic layout the wire is a crawl right to left above the BottomLine behind an NHL LIVE (CBB LIVE, NFL LIVE ...) bug, a cell at a time (with the rail folded it runs there too, in the marquee's look):

```
 NHL LIVE   GOAL  COL  N. MacKinnon (12), power-play goal, from C. Makar  puts them ahead   COL 2  CBJ 1  12:34 2nd  ◆
```

News goes first and stays fifteen minutes (a power play two, a puck drop five), then every game being played, tonight's finals and the games to come. College shows the ranked games and yours. The news:

- **Hockey:** GOAL (the scorer and his goals this season; power play, short-handed, empty net or penalty shot; the assists; tying, go-ahead or HAT TRICK), POWER PLAY, EMPTY NET, FIGHT, MAJOR, GAME MISCONDUCT, MATCH PENALTY, PENALTY SHOT, PUCK DROP, OVERTIME, SHOOTOUT.
- **Basketball:** TIP-OFF, a RUN of 10-0 or more, a COMEBACK (from 15 down in the NBA, 12 in college), a LEAD CHANGE or TIED in the last five minutes, a CLOSE FINISH (two minutes left, three points or fewer), a BIG NIGHT (30, 40 or 50 points in the NBA; 25 and up in college), OVERTIME.
- **Football:** KICKOFF, TOUCHDOWN and every other score, RED ZONE, OVERTIME.
- **Baseball:** FIRST PITCH, RUN SCORES, a NO-HITTER WATCH from the sixth, EXTRA INNINGS.
- **Every sport:** ▲ UPSET WATCH (section 13), in college ▲ UPSET ALERT (an unranked team, or one ten places lower, leading a ranked one in the second half), ▲ UPSET, FINAL.

A click on an item opens its game. The items come from ESPN's scoreboards, the NHL's own and HockeyTech, read every 20 to 60 seconds. Settings → Game day → Live wire turns it off.

### Score alerts

Your favorite teams' games are watched in the background, in any league. When one starts, scores or ends, a gold line takes the bottom line: `★ BUF TOUCHDOWN! BUF 21, KC 24 · 2:13 4th`, then `★ FINAL: BUF 28, KC 24 - BUF win`. Basketball says CLOSE FINISH once instead, within five points in the last two minutes.

A score also flashes a **banner** over the BottomLine for three seconds, in the team's colours and gold: `★  TOUCHDOWN ARKANSAS  ★`. Football flashes TOUCHDOWN, FIELD GOAL or SAFETY (not an extra point); hockey and soccer DETROIT GOAL; baseball ST LOUIS HOME RUN (or GRAND SLAM, RUN, 2 RUNS); basketball only a made three, OKC THREE. Settings → Game day turns the alerts off, rings the terminal bell with each, or turns the banner off.

### The mouse

Clicks pick and open things throughout and the wheel scrolls what is under the pointer (section 16 lists them). While the mouse is on, hold shift and drag to select text; Settings → Game day → Mouse turns it off.

### The calendar (C, on any tab)

In Kitty, Ghostty and WezTerm the calendar is a wall of **The League Wall** (section 4), a window over the page: the month, each day with how many games the league has, and your team's games in the other team's colours with whether they are away and how they went or when they start; today and the picked day in gold, the days on the screen behind under a blue bar. Along the foot are the picked day's games as cards, up to fifteen of them (on a day with more, yours and the ones most worth a look), and a click on one opens the day on that game. Anywhere else a month of text pops out over the screen: game days lit, the days your teams play with a ★, today underlined, the day on screen in [brackets], and under the month the picked day's games for your teams. Going to a day keeps you on a game's tab (showing that day's first game, your team's when it plays) or opens the Scoreboard; football switches to day view. Game days come from ESPN's season calendar (football's month schedule) and HockeyTech's for the AHL. The Olympics already show their whole schedule, so C does nothing there.

### The bottom line

Beside the name and version, the bottom line always lists the keys that matter on the screen in front of you, taking turns when they do not all fit (›2/3). Messages take its right-hand end.

An error does not close the app. Where a key, a click or a page runs into one, the bottom line says so until the next key (`⚠ The key S failed in …`): that one thing did not work and everything else goes on. Whatever state it leaves, esc and `q` close what is open, `q` the app, and a tab's number leads to its tab.

### Help (?, on any screen)

In Kitty and Ghostty `?` opens **The Keyboard**, a window over the page: a keyboard with every key that does something on the screen in front of you, coloured by what it is for (the screen's own keys in gold, the ones that open a screen in blue, the ones that move you about in green, the ones that work anywhere in grey), each cap with a word or two, and a second line in gold for the same key with shift. Over another window it has that window's keys. Press a key and the foot of the window says in full what it does there; press it again and it does it. Tab shows the next screen's keys, `/` finds a word, `?` again has the whole list of every key of sportst, and esc closes. In a small window, in WezTerm and without pictures `?` is the list.

### Info (I, on any screen)

It explains the screen in front of you (the league, game, player view, team page or Game Center): every column and abbreviation, every symbol and colour, how each number is worked out, and the sport's terms. In Kitty and Ghostty it is **The Tags**, on every screen and over the windows too: a gold box for each thing it tells of, with a line that leads to the thing and a frame round it. As the boxes come up, the screen fades from its colours to greys, as behind a pop-up; only what they point at stays in colour, and as they close all of it comes back. A sheet has up to nine boxes, near what they point at and never over it. j / k bring the next sheet, the last one is of the rail and the top and bottom line, `i` again has all of it as text, what is not on the screen just now included, and any other key closes them. In WezTerm, without pictures and in a window under about 135x36 (138x38 with CRT mode on) info is that text: a pop-up that j / k scroll and any other key closes.

## 7. Scouting reports

Press enter on a game that has not started, or 2 at any time; every league has one, the Olympic tournaments included. It comes in three styles. Y lists them, each drawn behind the list as the cursor comes to it, and the one you keep is used for every sport and league (Settings → Game day → Scouting style too).

- **The Chalkboard**, the one it starts with: where the game is won. The sport's field, court, rink, pitch or diamond in chalk, and on it a plate for each matchup where it is played: the attack's number, the defence's it meets and where both stand in the league, in the colour of the team with the edge (EVEN when they are within a tenth of the league of each other). A play is drawn for each team, brighter the bigger its edge. Under the board are the key players with their photos, who is out and sportst's call.
- **The Pregame Show**: who is favoured, and why. One bar split between the two teams' chances, with who else says so (the books, ESPN's predictor); three keys a team, each with two lamps on a ladder from the league's last to its first; star against star; the last five games; who is out; and how the teams come in.
- **The Scout's Report**: how good each team is, a page each. Letter grades for its units, its numbers on sliders between the league's last and first, what it does well and where to hurt it, who to watch, its season as a bar a game, and one verdict between the two.

PgDn opens the second page the three share: every attack against the defence it meets, every number side by side with its rank, the whole injury report, the headlines, how the teams come in and their last games. A game that is on or over shows its score in light bulbs over the clock, and keeps the projection from before it started.

The styles are drawn with pictures: they need Kitty, Ghostty or WezTerm and a window of about 155x40. Anywhere else the tab is two panes that scroll on their own (one stacked pane on a narrow terminal):

**Left, the matchup:** the start time, venue and TV; the betting line; ESPN's matchup predictor; the forecast for outdoor games; the season series. *Stat edges* counts the season stats each team ranks better in, and how many are big gaps. *Matchup advantages to watch* lists where one team's strength meets the other's weakness (a top-five rushing attack against a bottom-ten run defence), strongest first. Then every season stat side by side in groups: each team's number and league rank (#1 of 32 in the NFL, #1 of 365 in college basketball), the better one in its team's colour, an orange arrow on a big gap (a third of the league or more).

**Right, each team:** its form (the last five results; in basketball and baseball with each margin, beside the **tale of the tape** and the **meetings this season**), its season leaders, the injury list (Out, IR, Doubtful, Questionable, Day-to-day) and its latest headlines (▼ bad news, ▲ good, ▶ a video; none older than eight months). The AHL's report is the league's own game preview: the last ten, streak, home and road records, special teams, leading scorers, point streaks, the top rookie, records when leading or trailing after two, and the season series.

Before a season's first games the numbers are last season's where the source still has them. College teams rarely publish injury reports, so an empty list there means none listed.

### Reading a headline: the article card

n lights a headline (n and N step through both teams') and enter opens the whole story over the report: the headline, byline and date, then the text with its headings, lists and quotes (no pictures or ads). sportst lays out ESPN's HTML itself, so no text browser is needed; o opens the story on espn.com. A ▶ video, or a story that carries one, plays on enter through your clip player (sound only unless Settings → Clips shows the video too); X stops it. Items with no text (bracketology, a gallery) say so. An ESPN+ story is marked, and if ESPN sends only its opening the rest is on espn.com for subscribers.

In Kitty and Ghostty the story is **The Headline**, a window over the report: ESPN's photo of it across the top with the headline over it in large letters, whose story it is, the day and the byline, the story under it, and beside it the game's other stories, the next one a key or a click away. j / k read on, and with the first line down the photo folds to a band, so that the story has the window; n / N go to the next and the last story, and the other keys are the card's. In a small window, in WezTerm and without pictures the story opens in the card.

## 8. The Stats tab, Top 25 and conference filters

The Stats tab (7) is a league's season in numbers, in one of three styles. Y lists them, each drawn behind the list as the cursor comes to it, and the one you keep is used for every sport and league (Settings → Game day → Stats style too).

- **The Stat Board**, the one it starts with: every stat of every team, on a board as big as the tab. A column a team, its logo and its letters on top, the best in the picked stat first; a row a stat, 27 to 68 of them, each sport and league with a set of its own (the table below). A square's colour says how good a team's number is among the teams on the board: gold for the best, green near the top, red near the bottom. Along the foot: what the picked stat is, where the picked team stands in its league, who is first and the average. PgDn goes on to the stats the window has no room for.
- **The Card Set**: the best players. Ten retro trading cards, each for one number: the leader with a photo, how far clear of the next, and the four behind. A card turns over to the first ten, the rest of the leader's season and what else the leader is among the first ten in. Most leagues have a second sheet of ten.
- **Team Select**: one team in depth, picked off a grid of logos as on a video game's select screen: how good it is overall, out of 99 in light bulbs, a power meter for each part of its game (50 is the average, and two teams in three stand between 30 and 70; in basketball, where the players have such a number too, 76, and between 66 and 86) and its four best players. A second team can stand beside it, meter against meter.

In those two PgDn opens **Every Number**, a page they share: the table's numbers themselves, a column a team, in the order you like, and along the foot what the picked team is among the first five and the last five in. Enter opens the picked team's players (below).

College leagues show the Top 25's teams until you pick a conference, their places always out of every team in the country; the Minor Leagues show a level at a time. F1, NASCAR (a series at a time) and golf have the three styles too, a driver or golfer in a team's place: a photo over each column, a card for each of the first ten in points, and one of them in depth beside the nearest in the standings. Where nobody publishes a photo (college baseball and softball, most Olympic tournaments) a card has the team's logo.

The styles are drawn with pictures: they need Kitty, Ghostty or WezTerm and a window of about 155x40 (The Stat Board of a league of 30 teams or more, about 170 columns). Anywhere else, and for an Olympics still to come, the tab is its table alone.

**The table.** Every team in the league on one screen, a row a team and a column a season stat, the league's best fifth in green and worst fifth in red, with as many stat groups side by side as fit (g steps through them on a narrower screen). The pro leagues list the teams by league and division, best first within each; college ranks the whole league with a conference column. # is the rank in the sort column, and s picks the sort column or the order (by league and division, by conference, best first, A-Z). Best is always first, so the lowest ERA is #1.

**The Player Board.** Enter on a team opens its players, and in Kitty, Ghostty and WezTerm they are a board like the league's own: a column a player, the photo over it, and a row a number of the season, each square gold where the player is among the league's best in it, green where it is good and red where it is poor (among everybody in the league who has played enough to count). The last line says what the picked number means and where the player stands in it. h, j, k and l go from square to square, `s` puts the players in the order of the picked row, enter opens the player's card on the Roster, `g` has the team's last game, and [ and ] go to the next team. Soccer's and college hockey's players have their seasons here too. PgDn has the plain tables. It needs a window of about 162x36 (165x38 with CRT mode on).

**Players.** Enter on a team opens its players' season numbers: offense on the left, defense on the right, special teams underneath. [ and ] step to the previous or next team and esc goes back; g steps through the season, the team's **last game** (the same layout, players who did nothing left out and the bench dimmed) and its **team page** (section 6). The numbers come from ESPN's team pages (HockeyTech's for the AHL). The Olympic tournaments publish none, and college baseball's last game is on the Scoreboard and the calendar.

**One conference or division.** ] and [ step through the league's conferences or divisions in the c list's order, back round to All teams. Over the table the top line names the group (`◂ SEC ▸  Southeastern Conference · 16 of 138 teams`), # becomes the place within it and lg the league rank, and green and red still mark the league's best and worst. The choice also filters the Scoreboard, Standings and Betting tabs, and is kept per sport while the app runs.

### What the columns are

| League | Columns |
| --- | --- |
| Football | points, yards, passing and rushing yards, yards per carry and per pass, completion %, passer rating, third downs, sacks allowed, giveaways; the same allowed by the defence, plus sacks, interceptions and takeaways; field goal and extra point %, net punting, kick and punt returns, penalty yards; all per game |
| Basketball | points, FG%, 3P%, threes made, FT%, assists, offensive rebounds, turnovers; opponent points, FG% and 3P%, rebounds (all and defensive), steals, blocks, forced turnovers; margin and assist-to-turnover ratio |
| NHL | goals and shots for and against, shooting and save %, power play and penalty kill, power-play goals, faceoff %, shutouts, short-handed goals, penalty minutes |
| AHL | points %, goals for and against, power play and penalty kill with their goals, short-handed goals for and against, penalty minutes |
| MLB | runs, AVG, OBP, SLG, OPS, home runs, steals and strikeouts per game; ERA, runs allowed, WHIP, K/9, BB/9, HR/9 and opponent average; fielding % and errors |
| College baseball | runs per game, AVG, OBP, SLG, home runs per game, ERA, WHIP and fielding % for every Division I team (NCAA.com) |
| College softball | batting average, ERA, fielding % and runs per game (NCAA.com) |
| College hockey | goals for and against, power play and penalty kill, faceoffs, short-handed goals and penalty minutes, for every Division I team (NCAA.com) |
| MLS | points, goal difference, goals for and against, shots and shots on target, possession, pass completion, corners, clean sheets, fouls and yellow cards, a game (ESPN; the playoff games count too) |
| Olympics | win %, margin, goals or points for and against |

### What The Stat Board adds

All of the above and, where somebody publishes them:

| League | Stats |
| --- | --- |
| NFL | expected points, first downs, the red zone, fourth downs, time of possession, yards a play; yards after the catch and after contact, air yards, completions over expected, drops, broken tackles, plays of 20 yards; pressure, hits on the passer, tackles for loss, passes broken up, havoc, missed tackles; what the defence allows of most of them; kick returns allowed, punts inside the 20, penalty yards drawn |
| College football | first downs, the red zone, fourth downs, time of possession, yards a play, yards after the catch, tackles for loss, passes broken up, havoc, turnover margin, and what the defence allows |
| Basketball | offensive, defensive and net rating, pace, effective and true shooting, twos, threes and free throws tried and allowed, the shares of the rebounds and turnovers, assisted baskets, fouls both ways; in the NBA points in the paint and on the break |
| NHL | expected goals, high-danger shots, shot attempts, goals at five-on-five and by period, rebounds, goals saved over expected, hits, blocks, takeaways, penalties drawn, who scores first, holds a lead or comes back; time in the other end, bursts of speed, miles skated, shots over 90 mph |
| AHL | shots, saves, shutouts, goals at home and away, by rookies and by defensemen, one-goal games, the last ten, attendance |
| College hockey | KRACH, the NPI, the schedule's strength, shots, saves, the share of the shot attempts in all, at five-on-five and in close games, power plays, blocks, average age |
| MLB | exit speed, hard-hit balls, barrels, bat speed and what the contact should have been worth; runners in scoring position, left- and right-handers, late and close; the starters' and the bullpen's ERA, whiffs, quality starts, saves, inherited runners; double plays, caught stealing, outs and runs the fielders save |
| Minor League Baseball | the same but for the tracking of the ball and the fielders |
| College baseball and softball | doubles, triples, extra bases, walks, steals, strikeouts, hits allowed, shutouts, double plays, the record at home and away, the RPI rank |
| Soccer | expected goals (in MLS and the NWSL expected points too), big chances, what becomes of the shots, passes, long balls, crosses and through balls, tackles, interceptions, duels, saves, cards, goals at home and away |
| F1 | the last five races, places gained, the typical finish, the gap to the winner, to pole and to the teammate, the fastest laps, front rows, the shootout, laps completed |
| NASCAR | driver rating, running position, quality passes, fastest laps, laps in the top 15, places gained, average start and finish, the finish by kind of track, stage points |
| Golf | strokes gained by part of the game, club and ball speed, good drives, the approach, scrambling, putts by length, par threes, fours and fives, rounds in the 60s, cuts made in a row |
| Olympics | basketball, hockey and soccer: the same, counted from every game's box score |

They come in a few seconds after the table (college baseball's and softball's take about a minute and a half the first time) and are kept between six hours and a day.

### Top 25 and conferences

On the Scoreboard, Standings, Stats and Betting tabs, c lists the league's conferences and divisions: college conferences (with their divisions); the NFL's AFC, NFC and eight divisions; the NBA's, NHL's and MLB's conferences or leagues and divisions; the AHL's four divisions; MLS's two conferences. Pick SEC and the Scoreboard shows only games with an SEC team, the Stats tab only SEC teams; All teams clears it. The top-right corner shows the choice ("· SEC").

In college football, basketball and baseball the **Top 25** is a conference of its own, first on the c list and first after All teams for [ ]: the ranked teams (as ESPN ranks them beside each team: the AP poll, and in college football the Playoff committee's rankings from November; the D1Baseball.com Top 25 in baseball), their games on the Scoreboard and Betting tab, their rows on the Stats tab, and one table in the poll's order on Standings (the AP Top 25's in college football).

College baseball's table is read from NCAA.com a page at a time, so the first load takes up to a minute; it is then kept for 12 hours. ESPN's college baseball standings cover only a few conferences, so the rest come from each school's basketball conference (a few schools play baseball in another).

## 9. The Betting tab and value picks

Tab 9 shows every game of the day (or the football week) not yet started, the books' lines beside sportst's own read of it, with the picked game's detail under it. j / k pick a game, J / K scroll the detail, c and / filter, and h / l move the day or week.

**The Card.** In Kitty, Ghostty and WezTerm the games stand in front of the styles as tickets, each in its two teams' colours, in the order they start. A ticket says when the game starts and where to watch it, and has both logos, the spread under each side and the total between them (hockey, baseball and soccer show the price to win, soccer the draw's too). Along its foot is sportst's own word: the team it expects to win and that team's chance, then NO BET, what it LEANS to where the edge is too small, or the bet itself with its edge, which turns the foot gold. FLAGGED is an edge so large that the market likely knows something. `M` keeps the games with a bet and `s` puts the best bets first. Twelve to sixteen tickets fit a window of about 174x47, and a bowl Saturday or a college basketball night turns pages. Enter opens the whole read of the picked game in the style (PgDn does too), and PgUp or esc comes back. The Card needs a window of about 149x36 (152x38 with CRT mode on); in a smaller one, or without pictures, the tab is its style.

**Five styles (Y).** The tab comes in five layouts, and the one picked is the one every sport and league uses. Y opens the picker (j / k and enter, or a click; esc keeps the style); so does a click on the style's name at the top right, and Settings → Betting → Betting style.

| Style | |
| --- | --- |
| Ledger (the default) | one ruled table with column lines: the books' columns and sportst's under their own bands, sportst's tinted; the game picked in square cards under it |
| Face-off | the books on the left, the game in the middle, sportst on the right; under it the books' side beside sportst's (its bet in a heavy frame, its read), then the match-up |
| Bet slips | each of sportst's bets on a slip card, four across where they fit, then every game on a ruled board |
| Stadium board | the picked game on a scoreboard (MARKET, the game, SPORTST'S CALL) with big numbers and ■ lamps for the edge rating, over every game in a heavy frame |
| Report | numbered sections in plain words: 1 sportst's bets, 2 sportst's winners, 3 the books' lines, 4 the game picked |

**The slate in the Ledger and the Face-off.** THE SLATE shows seven games at a time (fewer on a short screen); j / k, the page keys or the wheel go on to the rest, and its bottom edge says which show (games 8-14 of 31) and how many have already started. The game picked's cards fill the room under it side by side, laid out whichever way takes the fewest rows, so on a big screen they fit without scrolling. Space, or a click on the ▼ at the slate's top right, rolls the slate up into one line (THE SLATE, the game picked and its place in the list) and gives its room to the cards; j / k still go from game to game, and space or a click on the line's ▲ rolls it back down.

In every style sportst's numbers (its winner, its bet, the edge rating, the stake) are in sportst's colour, gold (the Ledger uses the colour scheme's accent), under SPORTST labels, and the books' are in steel blue under THE BOOKS, so it is always plain which numbers are sportst's picks.

**The columns:** # (a value pick's rank), time and game; the books' spread (the favourite's number and price), total, moneyline (away/home) and BOOKS' WINNER (the market's favourite and its chance to win, the vig removed); then SPORTST'S WINNER (the side sportst gives the better chance, and that chance: its read, not a bet), the projected score, SPORTST'S BET, its edge, its EDGE RATING (★ out of five) and the stake. Columns drop away, least useful first, on a narrow terminal.

**Which lines (B):**

| Choice | |
| --- | --- |
| Top-3 average | FanDuel, DraftKings and BetMGM averaged for the line shown: spreads and totals to the nearest half point, prices as probabilities. Each bet is priced at whichever of the three pays most, and names it. The default; `betting_top_books` changes the three. |
| Best price | every bet's best price at any book or exchange, with its name (FD, DK, MGM, CZR, 365, BR, BOV, KAL for Kalshi, POLY for Polymarket): line shopping, the one edge anyone can take. An exchange's price is what a bet there costs with its fee in (Kalshi's 7% of the price times its complement, Polymarket's spread to the ask); Settings → Betting → Exchanges in best price leaves them out |
| One sportsbook | FanDuel, DraftKings, BetMGM, Caesars, bet365, BetRivers or Bovada alone |

The choice is saved. A book's number far from every other book's (another market filed under the game) is left out, so it cannot skew the average or pose as an edge; an exchange's is held within 2 points of the books' (8% of a big spread), as its thin markets at other numbers are not the game's line; and Action Network's consensus is left out where its two prices could not both be one book's (books that disagree which side gives the points, averaged).

**The detail.** THE BOOKS: every book's spread, total and moneyline (the best moneyline in green), Action Network's consensus and opening line, the Kalshi and Polymarket exchanges (their prices as a bet there would cost), Kalshi's own price and volume, how far the line has moved since the open (▲ the favourite stronger, ▼ weaker, ◆ the favourite flipped), and the public's share of the bets and money on each side (lit when the money runs 10 points ahead of the bets). SPORTST'S BETS: every bet sportst finds an edge in, its own bet first, each with sportst's chance, the edge, the edge rating and the stake, and why the others are not its bet (+300 or longer, an edge under the value bar, an edge over the warning and what the news check found, its poor record in the league); then the bets with no edge, and why sportst made its bet (a stale line, a move still to come, an early read, at the open, after news) with the reads and signals for and against, or why its best one is held back. SPORTST'S READ: the projected margin, win chances and score, the fair line and each read with its weight and what it says, the adjustments, sportst's own line (where it expects the market to close) and the market signals. THE MATCH-UP: in hockey the **tale of the tape** and the **score odds** (the likeliest scores, the chance of overtime and, in the NHL, of winning by two or more); in basketball and football the tale of the tape and the **margin odds**: each side's chance to win, and to win by 1-5, 6-10, 11-15 or 16 and up (football: 1-3, 4-7, 8-14, 15 and up), drawn in every style that shows them (the Ledger's and the Face-off's match-up card, the Report's THE GAME) as bars that run out from the bands, the visitor's to the left and the home side's to the right, each in its colours, the same in every terminal; then the chance to cover, and to go over at the posted total and five points either side (football: three).

**College title odds (o).** In college football and men's and women's college basketball, o opens each team's chance to win the national championship over the tab. With pictures that is **Title Shot** (section 12), the likeliest champions in a window; PgDn there, or o anywhere else, has the list: the market's strip and every team's meter with Kalshi's price and DraftKings' odds (Kalshi's alone where no sportsbook has the market). j / k scroll the list and any other key closes it.

**Three for Three.** The results (V) stand in front of the styles too, a card a bet. Every bet is asked three things: did it win, did it beat the closing line, and was it in front for longer than behind. Three make its frame gold, two silver and one bronze. The bars across the middle are the game from start to end, green while the bet was winning and red while it was not (a total is held against the pace its number needs), so a good bet that went wrong can be told from a bad one. Over the cards are every question of every bet together and how many frames of each kind there are; where the page has room, the books' own week stands beside them, the favourites that covered, the overs, the upsets and sportst's record so far. On a day without a bet the cards are sportst's reads, asked whether it called the winner, was nearer than the books and led for longer than it was behind. A league that gives no scoring times asks two things. Enter opens the game's box score, and PgDn has every final in the style, as below.

**How the day's bets did.** Once some finals are in (the week's, in football), V shows them, in the style picked, and V again goes back to the games to come; with nothing left to bet they fill the tab on their own. j / k, the page keys and the wheel scroll them. The tab grades each final on sportst's own reads before it started: the first bet it named on the game, at the number, price and stake it named, settled as a sportsbook would settle it, so you can see whether following its advice won or lost. A pick, once made, stands: sportst reads each game again and again while it runs, and a later read that drops the bet (most often because the line moved toward it) cannot take back a bet placed on its advice. A scorecard leads, in two groups. SPORTST: its bets won-lost and pushed, the units they won or lost at its stakes (1u is 1% of a bankroll), the return on those stakes, how they did against the closing line, the winners it called, and its record over the line history kept. THE DAY'S LINES: favourites against the spread, overs and unders, the upsets. Each split has a meter under it (won against lost, called right against wrong, favourites against underdogs, overs against unders). Each style lays it out its own way: the Ledger and the Report open on a summary bar, two cards of tiles (SPORTST and THE DAY'S LINES) side by side where the tiles fit; the Bet slips on two tickets, SPORTST'S DAY and THE BOOKS, as wide as the slips under them with each number in a column of its own (one above the other on a narrower screen, and never a number alone on a row); the Stadium board on a TV graphics band, SPORTST'S DAY and THE BOOKS on slabs in their colours with each number in a cell of the band and a meter or a few words under it, then THE BETS, a ▮ a bet from first to last in its result's colour. Under it the games come in groups, each with its own column lines and only the columns its games fill:

| Group | |
| --- | --- |
| SPORTST'S BETS | the games it advised a bet on, highest edge rating first: the result's square light, the units won or lost, its bet with its price, how the bet settled, the final, SPORTST'S WINNER, and VS CLOSE: what the bet was worth at the fair closing line, per $1 (above zero, it beat the close) |
| NO BET | the games it read and saw no edge in: nothing advised, nothing won or lost |
| NOT READ | the games sportst had no read of before they started, so there is nothing to grade; a long list goes two across where it fits |

| Light | |
| --- | --- |
| WON, LOST | the bet won or lost, at the price and stake sportst named: a square light in green or red (▇▇, ■ or [■], by style) |
| PUSH | the score landed on the number: the stake back |
| ½ WON, ½ LOST | a quarter line (-0.75, 2.25): half the stake on the number a quarter either side, one half won or lost and the other pushed |
| VOID | the game was postponed, cancelled, abandoned or forfeited: no action, the stake back |

How the bet settled puts the grade in words, from the very score it was graded on: "MTST lost by 21, missed by 7.5", "DRKE won by 18, covered by 0.5", "152 points, over by 13.5", "TENN won 63-60", a push or on the number, green when it won and red when it lost. The games sportst did not bet show their final, the closing line (the books' consensus, else ESPN's), who covered (a moneyline league: whether the favourite won), the total over or under, and SPORTST'S WINNER, the side sportst gave the better chance with that chance, ticked when it won (in soccer a draw is a miss for either team). The teams are plain, the winner bright, so the colour is the result's. A soccer game is settled on its ninety minutes: one that went on to extra time or penalties waits under not settled yet until sportst has the score after ninety minutes from its game file.

**Reads.** While sportst runs it reads every game still to start in the next 36 hours (a week ahead in football, where lines open days early), in each league in season with lines, the way the Betting tab would (the same lines, market, season numbers, game file, injury report and weather), whether Betting is open or not, and reads a game again whenever one of those changes; a Betting tab (or `sportst --bets`) reads the games it shows too. No game is bet, nor its read kept, before everything it is read from has come in (what fails is not waited for, nothing for more than a minute and a half): until then a bet in the Betting tab says no bet: loading. sportst keeps its last read of each game in its line history, with the first bet it named on the game (the bet the results grade) and the last fair line before the start (the close, where Action Network's closing consensus is not had), and never reads a game again once it has started, so a game that started while sportst was closed shows under not read. A game that finished while sportst was closed is graded the next time it runs: with each league's look it asks for the earlier days' scoreboards and Action Network's closing lines, a few days at a time, until every read game in the line history is graded. A game graded as it ended, before its closing consensus was posted, has it looked for once more the day after. On a neutral floor ESPN now and then changes which team is at home: the line history keeps whose each number is, so a pick stays on the team it was made on. Settings → Betting → Read every game → off leaves only the games a Betting tab shows. For the hours sportst is closed, `sportst --read` does the same and quits: run it from cron (section 13), so sportst reads each game near its opening line, where its reads are worth the most.

### How sportst projects a game

sportst starts from the **fair line**: Action Network's consensus with the vig taken out (the power method, which leaves the favourite a little more than an even split of the margin does), blended half and half with the Kalshi and Polymarket exchanges' prices where they price the game, an exchange's number moved to the books' along the league's score shape (below). The consensus is an average, so it comes after the books that move first: in football, college basketball and the NHL its spread and total are first drawn a sixth of the way to DraftKings', FanDuel's and BetMGM's own prices each. Over every price six books posted on 174 games, the consensus went a quarter of the way to each of those three within eight hours and next to nothing toward BetRivers and Caesars, so a price one of the three has to itself is less of a bargain than it looks. The market is the hardest number to beat, so sportst moves off it only as far as each read has earned:

| Read | Where | |
| --- | --- | --- |
| ESPN's predictor | NFL, CFB, NBA, WNBA, CBB, WCBB | ESPN's predicted margin (FPI, BPI) and, in the NBA, its total; elsewhere its win chance turned into points only between 10% and 90%, as past those the bell curve squashes a blowout |
| Ratings | CBB, WCBB, NHL, NFL, MLS, NWSL | Bart Torvik's projection of the game in college basketball (from his adjusted efficiencies and tempo), MoneyPuck's expected goals in the NHL, American Soccer Analysis's in MLS and the NWSL, and in the NFL a rating sportst works out from nflverse's results (every margin explained by the two sides and the home edge, carrying two-thirds of last season's) |
| Season stats | every league | each side's scoring for and against, with the adjustments below |

Each read's weight is fitted on this season's games: how far lines moved toward it between the open and the close, or how much better than the opening line it called the finals. In men's college basketball, over 1,456 games, the line moved 17% of the way toward Torvik's margin and 6% toward ESPN's by the start, so those are their weights 12 hours or more before a game; they fade to nothing at the start, as by then the closing line has taken them in. A read that has not beaten the line counts for nothing. Outside college basketball, whose weights are fitted by the hour, a quarter of each weight counts, and of the moves below: sportst reads most games once the market has already moved, and held against where the lines closed, no more of it came true. sportst's margin is therefore where it expects the market to close, and the read card shows it as sportst's own line ("its line AUB -35.5"); a bet's edge is what it should be worth there. Where no market prices a game (the AHL, the minor leagues, college softball) the reads alone make the projection.

The season stats are adjusted for injured season leaders (a starting quarterback is worth about 4 points; others less, scaled by Out, Doubtful or Questionable), rest where no move is fitted for it (below: a back-to-back in the WNBA, the AHL or college basketball, a short week or a bye in college football) and recent form; each team's numbers are shrunk toward the league average until it has played enough games. Win, cover and total chances start from the fair line's own and move only as far as sportst's margin differs from the fair one; a cover chance at another number moves along a bell curve that widens with the spread in college basketball, where a blowout lands further from its line than a close game.

**Each sport's score shape.** NFL finals pile up on 3 and 7 (a field goal, a touchdown), then on 10, 14 and 24, and land on 1, 2, 5, 9 and 11 to 13 less often than a bell curve says, so NFL spreads are priced on a bell curve reweighted to the finals of 4,557 games against their closing lines (2010-2026). On it a favourite going from -2.5 to -3.5 loses about 8 points of chance to cover, not the bell curve's 3, and a bet on a whole number counts its push as the stake back, in its edge and against the close (a 3-point favourite wins by exactly 3 about 8% of the time, a 7-point one by 7 about 5%); the read card's **key numbers** row gives those chances. College football has a curve of its own, from 2,710 finals (2024-2026): 3 and 7 count there as they do in the NFL, 10, 14, 17, 21, 24 and 28 a little more than the bell curve says. An NFL 7-point favourite wins by 8.5 on average there, as games closed at 7 did, so the margins shown are averages and sportst's own line is the number the curve makes an even bet. In the NHL a one-goal game late turns into a two-goal one on an empty-net goal, or a tie when the goalie is pulled, so the puck line is priced on a curve of regulation goals and those late ones, fitted to 3,064 games (2024-2026) and the 22% that went past regulation: it moves a puck line from -1.5 to +1.5 or 2.5 where a book's number differs, prices one posted without prices from the moneyline and total instead of calling it an even bet, and gives the read card's **puck line** row and the score odds' chance to win by two or more. A total follows the same goals: no NHL game ends level, so 5 and 7 goals come up about twice as often as 6 (3,180 games), where a bell curve has 6 the likeliest; the over's chance moves from 6.5 to 6 or 5.5 along that curve, and a total of exactly 6 gives the stake back. Baseball's run lines and soccer's goal lines still read only at their own number.

### What moves a line before the close

A line opens soft and the market bets it into shape by the close, so a bet beats the close when it is made before the line moves to where it ends. sportst adds to its line the moves it expects still to come, each fitted on past games' opening lines and Action Network's closing consensus:

| Move | Where | |
| --- | --- | --- |
| Rest | NFL | the line moved 0.23 points toward the side with a day's more rest (2024 to 2026, 560 games; a week's difference at most counts) |
| Back-to-backs | NBA, NHL | a back-to-back cost its side 0.9 points in the NBA (341 games) and 4.7 points of win chance in the NHL (453 games: the backup goalie) |
| The wind | NFL, college football, MLB | an outdoor football total fell 0.35 points for each mph of wind over 10 (278 games; college football takes the NFL's); a baseball total rose 0.01 runs for each mph blowing out toward the outfield, and fell as much blowing in (1,943 games of 2025) |
| News | where ESPN lists injuries | a season leader put on ESPN's injury report (out, doubtful or questionable) after sportst first read the game, priced as injuries are above (in baseball, a new starting pitcher is news but not priced) |

All of a move is still to come 12 hours or more before the start and none at the start, in a straight line between, and never more than the line still has to go that way since the open: a total that has already fallen four points for a gale has nothing left to fall. The read card lists each move under → to close, the weather at the start and the latest news. The cold, the referees (the NFL's crews, 2010 to 2026), travel and recent form moved no line, and every close priced the rest and the wind fully, so nothing more is made of them. In college basketball what is left of a move counts in full, elsewhere a quarter of it, as the reads' weights do.

The weather at an outdoor game's start, within three days of it (a forecast further out says little of the wind), comes from the ballpark's own report once MLB posts it (the wind's speed and where it blows), else Open-Meteo's forecast at the venue (in football its town; in baseball the park itself, with its bearing to centre field, and never under a roof that may be shut), else the forecast in ESPN's game file. Settings → Betting → Weather at the start → off leaves it out.

### Value picks and the stars

A bet's edge is its expected return per $1 at the price shown. A bet whose edge clears `betting_min_edge` (3% by default) is a value pick, rated out of five stars: up to three for the edge (★ at the value bar, ★★ a third of the way from it to the edge warning, ★★★ two thirds: 3%, 4% and 5% by default), and up to two more for sportst's record against the closing line in the league, once it has made 200 picks there: +★ when they beat the close by one standard error on average, +★★ by two; -★ once 50 picks have lost to it by two. An edge over the warning, `betting_edge_warn` (6% by default), is checked against the news first (below); one the check does not explain is flagged instead (news? or what was found, in the table and the detail) and never rated: an edge that big is almost always news the market has and sportst lacks. At any edge, and at every level of aggressiveness, a bet the line is moving against is no bet: ESPN's line has gone half a point or more the other way in the last 12 hours (2% of win chance on a moneyline), or, where ESPN has none, as in most of women's college basketball, the books' consensus has. One book moves first and the others follow, so a price that looks better than the market's just then is usually the market's next one. The list says move?, the detail how far it went. Moneylines of +300 or longer are never picked, nor flagged (a long shot's big edge is the bell curve's tail, not news), and a price of +200 or more is held to two stars. The reads and signals that agree with a bet or against it are listed beside it, no longer counted toward its stars.

The stake is an eighth of the Kelly-criterion stake, in units of 1% of a bankroll, capped at 2 units, because the edges are estimates. A game's best bet has the most stars, then the biggest edge. The games open with the value picks, ranked, then the other games by best remaining edge; s switches to start-time order, M shows value picks only, and enter opens the scouting report, which carries a one-line summary of sportst's read.

**Aggressiveness.** Settings → Betting → Aggressiveness (`betting_aggression`) sets how readily sportst bets, in three levels. Everything above is **Baseline**, the engine as sportst tunes it, and the default. **More aggressive** gives a bet its first star from two thirds of the value bar (2% at the default 3%, so 2%, 3.3% and 4.7% for one to three stars) and stakes a sixth of Kelly, capped at 3 units: more games get a pick, each a little bigger. **Most aggressive** starts at half the value bar (1.5%) and stakes a quarter of Kelly, capped at 4 units; an edge past the warning that the news check does not explain is bet as if it were at the warning (two stars at most) instead of only flagged, though news against its side or a line off the market still drops it; and moneylines are picked out to +399. Every pick is saved with the level it was made at (`level` in the line history), and the Betting tab's heading (and `--bets`') names the level when it is not Baseline.

### The news check

Before an edge over the warning is flagged, sportst looks for why it is there (Settings → Betting → Check the news):

| Found | What becomes of the bet |
| --- | --- |
| news | news against the bet's side that sportst's reads cannot know: a season leader put on ESPN's injury report in the last 36 hours or since sportst first read the game, a new probable pitcher or starting goalie, a backup goalie in net, a headline of a player ruled out. The reads are stale, and a book off the market may be the first to have priced the news, so the bet goes, with the news named |
| stale line | the book's price alone is off the fair line by half the warning or more, though it is no better than the market's at the open: a book still where the market opened, the market since moved on. The bet stands, rated on the fair line and the moves still to come, two stars at most |
| rest, wind, news | the moves still to come make the edge on their own: the bet stands at that edge, two stars at most |
| off the market | a price further off than either explains: more than twice the warning off the fair line, or better than the market's even at the open. A market the book has stopped minding (a bowl game weeks away), or a mistake it will not honour: no bet |
| moved, no news | nothing found, and the market's chance of the bet has fallen 3 points or more since the open: no bet |
| early read | college basketball only, men's and women's: nothing above, on a spread or total read 12 hours or more before the start, the market not moved against it since the open. Here the reads are ahead of the market, not behind it: rebuilt over this season at the opening line, edges like these beat the closing line by about 7% a bet. The bet stands with its edge held to the warning (6%), two stars at most. Nearer the start an edge that big stays flagged, and moneylines always do |
| no news found | no bet |

The injury report is asked for again every 10 minutes (5 near a start), and news makes sportst read the game again. Each pick keeps why it was made: at the open (a read 12 hours or more before the start of a line that had not moved), an early read, after news, a stale line, rest or the wind.

### Against the closing line

The surest sign over many bets that an edge is real is beating the closing line: getting a better price than the market's last one before the start. Each graded pick is measured against the fair closing line (Action Network's closing consensus with the vig out, else the last fair line sportst saw in the three hours before the start, else the line ESPN left on the game): VS CLOSE in the results is what the bet was worth there, per $1. The i pop-up's track record (and the end of `sportst --bets`) gives the league's picks won-lost and their return, how far they beat or lost to the close on average with its standard error and how many beat it, the picks against the close by why each was made, the winners called, and the log loss of its winners against the close's. The line history keeps each graded game's result for a year, past the days of lines it keeps, and each read notes the version of sportst that made it. With each game's first bet, and the first one a rule held back, it keeps the fair line, what every source said and every book's price at that moment, and from read to read how the market's line went.

### Ask Kim ($)

Press $ on the Betting tab and Kim appears: an 8-bit portrait (pixel art in text; his original NES-palette picture in Kitty or Ghostty) beside a comic-book speech bubble that types out the week's three best bets like an old console's text box. Kim does not explain himself: he just knows. (He is a parody character, for fun: section 23.)

```
KIM'S PICKS · NBA · NOV 5 – NOV 11

1  UTAH ML +165 · avg FD·DK·MGM  ★★★★★
   LAL @ UTAH · Sun 4:00p
   "You bet now!"

2  BKN +7.5 -102 · avg DK  ★★★★☆
   DET @ BKN · Fri 6:30p
   "Approved unanimously, as always."
```

Each pick is the bet, its price, the book (or books averaged, as chosen with B) and its stars, or lean for a bet with no star; then the game, its start and Kim's decree. Only his number one pick gets "You bet now!"; the others get one for their stars (with a second at each level for when two picks share a rating):

| Rating | Decree |
| --- | --- |
| ★★★★★ | "So decrees the Supreme Leader." |
| ★★★★☆ | "Approved unanimously, as always." |
| ★★★☆☆ | "A glorious bet, inspected by Kim." |
| ★★☆☆☆ | "Kim permits the people this bet." |
| ★☆☆☆☆ | "A modest bet for loyal citizens." |
| lean | "A lean. The revolution waits." |

The week is football's current week, or today and the next six days elsewhere. Behind the curtain it is the Betting tab's model over every game of the week with a line, one bet a game, ranked by stars, then by edge and the signals behind it. The best are then read against the league's news wire from the last 72 hours, which can move a pick within its star rating or knock it out, never past a pick with more stars. An edge over the edge warning (6%) or a price of +200 or more is skipped, and when fewer than three bets clear his bar he gives fewer. The pop-up keeps to about half the screen (the bubble alone below 71 x 23). `sportst --kim -L nfl` prints the same picks.

### Coverage

The NFL, college football (FBS), the NBA, the WNBA, men's and women's college basketball, the NHL and MLB get every book, the Kalshi and Polymarket exchanges where they price the game, the public numbers and Kalshi's own market. College baseball gets ESPN's single line where it has one. MLS, the NWSL and the Premier League get ESPN's line (a price on each team and the draw, the half-goal spread and the total) and Kalshi's three prices. F1, NASCAR, golf and tennis have Kalshi's markets alone, a race's or a tournament's whole field and each championship as chances on their own Betting tab, since no sportsbook in sportst's sources prices them: no projection and no picks. WWE and AEW have sportst's own chances on The Call (section 6), with Kalshi's price beside them where it lists a match, and no picks. The AHL has no betting feed, so it gets sportst's projection only, and men's college hockey gets sportst's projection with Kalshi's price where Kalshi lists the game, and no picks. Minor League Baseball and college softball have no lines, and Ask Kim covers only the leagues that do. Lines usually appear a few days before a game; early-season college basketball and far-off games may have none yet.

### Please bet responsibly

These are statistical estimates for entertainment, not guarantees and not betting or financial advice, and no model beats the market every week. Bet only what you can afford to lose, only where sports betting is legal for you, and only if you are of legal age. Help is available at 1-800-GAMBLER. See section 23.

## 10. Baseball: the Plays screen

Pick an MLB, Minor League, college baseball or college softball game, press 5, then PgDn for the plain lists behind the tab's styles (section 6). The screen splits in two.

**Left, the live picture:** the inning and score; the diamond, each runner's name beside his base; the count and outs; the pitcher and the batter; and **this at-bat**, pitch by pitch:

```
This at-bat
  1  92 mph  Four-seam FB   Strike Looking    0-1   2,388 rpm
  2  86 mph  Splitter       Foul Ball         0-2   1,937 rpm
  3  79 mph  Curve          Ground Out        0-2   3,148 rpm
       97 mph off the bat   0 degree launch   40 ft
```

then what happened and the recent plays.

**Right, the strike zone** as the catcher sees it, each pitch of the at-bat numbered in order and coloured by result: red a called strike, orange a swinging strike, green a ball, gold a foul, blue in play. The box is the zone measured for that batter on that pitch where MLB's feed has it, a standard zone in college. Under it: the at-bat's pitches and speeds, the game's fastest pitch and hardest-hit ball, the home runs and everything on the bases (steals, pick-offs, wild pitches, balks), then the scoring plays, the biggest swings and win probability. In Kitty and Ghostty the diamond and a TV broadcast's strike zone are pictures; elsewhere they are drawn in text.

, and . step back and forward through the at-bats; the screen opens on the latest and returns to it when you step past the end.

| League | Pitch data |
| --- | --- |
| MLB | pitch type, speed, location, spin rate, exit velocity, launch angle, distance, the zone for each batter, count, outs, runners, steals |
| Minor League | the same from MLB's Stats API: type, speed and location of every pitch and the zone for each batter, with spin and the ball off the bat where the park tracks them (Triple-A's do) |
| College baseball | pitch location, result, count, outs, runners, steals, hits; no speeds or spin, because nobody publishes Statcast for college baseball |
| College softball | as college baseball, over seven innings |

Set `"mlb_statcast": false` to skip MLB's feed and use ESPN's numbers alone: you lose spin rate, exit velocity, launch angle, distance and the per-batter zone, and everything else stays.

### Baseball's own look: Ballpark (MLB, the Minors, college baseball, college softball)

The baseball leagues have a look of their own, in the manner of a modern baseball video game: a ballpark under its lights, slanted plates in the clubs' colours, large logos, gold for whoever leads and for what is picked, and ratings out of 99. Every tab but Stats opens in it, and so do the Game Center, a team's page and a Roster.

| Screen | What is on it |
| --- | --- |
| Overview (T, the league alone) | **Tonight:** the day's best game large, with who bats and who pitches, or who starts; beside it the star of the night, the longest home run and the closest race (in college an upset and the top five), and under them every other game. Between two seasons **Hot Stove:** the days until opening day, the last champions, who won the prizes, and the first games to come |
| 1 Scoreboard | **Out-of-Town Board:** every game of the day on its clubs' colours, those being played first. Beside them the picked one: the at-bat pitch by pitch, the innings, how the runs came in and the biggest hit in a picture, or before it one side's numbers against the other's |
| Game Center (Z) | **Behind the Plate:** the park as the catcher sees it, every pitch of the at-bat where it crossed the plate, how fast it was and what came of it, the hitter and the pitcher on their cards, who is on deck and the chance to win. Before the game what speaks for either side, after it the hit that did it |
| 2 Scouting | **The Pitching Duel:** the two who start, face to face, number against number, both batting orders, and the clubs rated in six parts of the game. Most schools don't say who starts: there it is School against School, with the best of each |
| 3 Boxscore | **The Lineup Card:** both line-ups with what came of each at-bat, the pitchers, the innings on the green board, and the player of the game on a card |
| 4 Game Stats | **The Five Tools:** both clubs on home plate (hit, power, run, arm, field), who hit the ball hardest, and the chance to win from the first at-bat to the last, with pictures of what changed it |
| 5 Plays | **Pitch by Pitch:** the whole game at-bat by at-bat, the picked one large: its pitches in the strike zone, how hard and how far the ball was hit and where it went, who scored, and what it did to the chance to win |
| 6 Standings | **The Pennant Race:** every division with its leader large and the others by how far behind they are, the wild cards over and under their line; in the Minors the halves of the season, in college the conferences |
| 8 Playoffs | **October** (September in the Minors, Omaha and Oklahoma City in the colleges): every series from both sides in to the one for the title, and the picked one on a poster with its games and its star |
| 9 Betting | **The Window:** sportst's three best bets on cards, every game with its price, and what speaks for the picked one and against it. Nobody posts prices for the Minors and for most college games: there it is the three surest winners, and every game with the score sportst expects |
| # Rankings (colleges) | **The Top 25:** the No. 1 on a poster, the others on cards, each with how far it has moved |
| A team's page | **The Dugout:** the club in its own park, with its best three, its rating and the six parts it is made of, where it stands, its last games and the next |
| Roster (M on a team's page; MLB, the Minors) | **The Starting Nine:** the nine at their places on the field with photo and rating, the rotation, the bullpen and the bench beside them, and the picked one large |

**The ratings** are sportst's own. A player's is the one on the player card. A club's goes by its place among all the clubs of its league: 99 is the best, 75 the middle, 62 the last. The colleges have no ratings, since no free source has every player's numbers, and no photos: a school's best stand there in its shirt, with their places in the country.

Y goes on to the styles that every sport has, PgDn to the plain page. The pages are drawn with pictures: they need Kitty, Ghostty or WezTerm and a window of about 147x40 (150x43 with CRT mode and the live wire on).

## 11. Basketball: the shot chart

Press 5 (Plays), then V, on any NBA, WNBA or men's or women's college game: the plain lists behind the tab's styles (section 6). The right pane is the shot chart: every field-goal attempt where ESPN recorded it, ● made and ○ missed in the team's colours, both teams on one half court drawn to regulation (the NBA's 23-foot-9 arc and 16-foot lane, college's 22-foot-1¾ arc and 12-foot lane, FIBA's for the Olympics). Free throws have no location and are left out; heaves from beyond 31 feet are counted under the chart. Where two shots share a character cell a make wins over a miss. V shows both teams, the away team or the home team, which helps when their colours are close.

Under the chart, shooting by zone: **Rim** (within 4 feet), **Paint** (the rest of the lane), **Mid** (every other two), **Corner 3** and **Arc 3** (every other three).

In Kitty and Ghostty the court is a picture: hardwood, the lane painted in the home team's colour, every shot a ring or a dot. Elsewhere it is drawn in braille dots, which Linux terminals draw cleanly even when your font lacks them; if you see boxes, set `"court_lines": "dots"`.

The left pane has the game's **flow** (the margin from the tip to now, each team's lead on its side of the line, the lead changes and ties counted under it), its **biggest runs** (eight points or more without an answer) and the game. s shows the **scoring plays** by quarter (half, in college) as the whole left side; j / k pick one and its shot is ringed ◉ on the chart, and s hides them again.

### Hardwood

The NBA, the WNBA and men's and women's college basketball have a look of their own, in the manner of a basketball video game: an arena with its lights down and the lamps in both teams' colours, the players cut out in front of it, large logos, slanted headings, and a bright yellow-green on nothing but what is picked. Every tab opens in it but a team's page, and so do the Game Center and a Roster; Y has the styles of every sport, for these leagues alone (section 6, A sport's own look).

| Screen | What is on it |
| --- | --- |
| Overview (T, the league alone) | the day as a front page: every game down the left with the last evening's results under them, the picked one large on the floor with a star of each side, when and where to watch it and the line, and five tiles: the best line of that evening, the scoring leaders, the table (in college the Top 25), the longest runs and the first story. Between two seasons it has the last champions and the days until the first game |
| 1 Scoreboard | a tile a game in both teams' colours with its best scorers; beside them the picked one with its line score, the chance to win, the last basket and the players of the game, or before it both teams' ratings, their year, the line and who to watch |
| 2 Scouting | a star of each side and the two fives against each other, every player rated; under them what the two teams do well, the score sportst expects with each side's chance, and who is out. The keys to the game and the news take the first panel's place |
| 3 Boxscore | both teams' tables side by side with a grade for everybody and a green dot on who is on the floor; along the foot the picked player's game, every shot where it was taken and the points by the quarter |
| 4 Game Stats | the two sides against each other down the middle, how each shot and from where (red where more went in than usually does from there, blue where less), both teams' grades, and how the lead went |
| 5 Plays | every play in a list and the picked one on the floor as seen from behind the shot, with the ball's way to the rim, the player's other shots of the game, and what the play did to the chance to win |
| 6 Standings | both conferences side by side, every team on its colour with its rating; along the foot the picked one and the first round if the season ended today. In college two conferences at a time with their games of the day, and who of them would be in March's field |
| 7 Stats | a column a team, the best at the picked number first, and a row a number, the greener the better; along the foot the league's best five and who the number comes from |
| 8 Playoffs | the bracket from both sides to the final, its likeliest two in the middle with the trophy, every team's chance to win it all, and under them the play-in, who is next in line or the next games. A season that is over has its champion, the star of the final and every series. The seasons before are one key away |
| 9 Betting | every game still to start with the score sportst expects, its chances beside the books' and the best bet; the picked one with every kind of bet on it and what the numbers go by. The results tell what sportst had said of each game and what came of its bets. A day without a game has the next ones, or the day the league is back |
| # Rankings (college) | the Top 25 on their schools' colours, and the picked one on the floor with its ratings, its best player, its place in every ranking and every week, its last games and the next |
| Game Center (Z) | the game on its own floor with every shot and the last baskets, the ten who are playing under it, the last plays and the chance to win. Before the tip-off it is Scouting's page |
| Roster (M) | who starts as five large cards framed in the metal their rating is worth, the bench as small ones, and down the right what the picked player is good at, and worst at, with the badges |

In the playoffs, in March and on an All-Star day the Overview, the Scoreboard, Scouting and the Game Center say what a game is played for ("East Semifinals, Game 5").

**Its numbers.** A team is rated out of 99 overall, on offense and on defense, from the season's numbers beside the league's: 76 is an average team, and two in three stand between 66 and 86. Team Select on the Stats tab does the same sum and shows the same numbers in these leagues. A player's rating is the player card's, 40 to 99. One game is a letter from A+ to F, because a night is not a season: it goes by the game score beside everyone with real minutes, and C+ and B- are an ordinary one. Who is expected to win is sportst's own read before a game (section 9) and ESPN's chance while it is on.

The pages are drawn with pictures: they need Kitty, Ghostty or WezTerm and a window of 141x39 (148x41 with CRT mode on). Anywhere else each tab is its plain page, which is also one PgDn behind every one of them.

## 12. Playoffs

Press 8 (the Title Race tab in the Premier League, the Medal Round tab in an Olympic tournament). The tab has three pages: Center Stage, The Gauntlet behind it, and behind that the lists.

### Center Stage

The postseason on one screen: the bracket closes in from both sides on the league's trophy.

- **The plates.** A team on its colours, with its seed, its logo and one number: before a game sportst's chance of it going through (its odds, in football and college basketball), while one is on the score, after it the score or the games won. The beaten go dark, and the winner's line runs on into the next round.
- **Dashes** are what is not settled yet: who would meet if it all began today and, in the rounds after, where the favourites would go.
- **The lights** under a series are its games, each in its winner's colour, with the scores and days under them.
- **Under the trophy** is who is likeliest to win it, sportst's chance beside the betting market's where there is one, then what is on now and what comes next. Once it is won the champion takes the stage: its name in lights, a gold ribbon and everyone it beat.
- **Along the foot** is the series you have picked: each game's score and who made it, the next one's time, channel and arena, or what the two have done against each other this season. Enter opens its game.

A gold star marks your favorites.

| League | On the stage |
| --- | --- |
| NFL, NBA, NHL, MLB, MLS | one conference (or league) from the left, the other from the right, the byes where they join |
| WNBA, NWSL, AHL | the first eight, or the Calder Cup's four divisions |
| College football | the twelve, the committee's or the ones its rankings would put in, each bowl's logo over its game |
| College basketball | the whole field of 64, region by region. Until Selection Sunday it is a picture, not a bracketology: each conference's best by the NET, the NCAA's own ranking, then the best of the rest, with the first four out |
| Men's college hockey | four regionals of four; until March the field the NPI would pick |
| Minor League Baseball | Triple-A on the stage, the other leagues' playoffs level by level under it, each champion lit |
| College baseball and softball | the World Series as its two double-elimination brackets, the losers' games under the winners' |
| Premier League | no bracket: each club stands as far from the trophy as it is behind the leader, a ring a win, with a tail from where it stood five matches ago (green has come closer, red dropped back) |
| Olympics | the knockout games on the way to the medal, and the podium |

**Which season.** Last season's champion keeps the stage until the new season is a quarter old. Then the page is this season's, as it would stand today, and from the first round on as it is played. College basketball's turns with the season's first NET rankings, the Premier League's after three matches each, the College World Series' two days before the first pitch.

**The chances** are sportst's own, each game played out to the final: from the two records and home field, points % in hockey, the goals scored and let in in soccer, the NET in college basketball, the NPI in college hockey, and in college football the lines and the title market.

The page is drawn with pictures: it needs Kitty, Ghostty or WezTerm and a window of about 155x35 (158x37 with CRT mode on; four rows more for college basketball's 64). Anywhere else the tab is the lists. The trophies are sportst's own drawings, all but two: college football's is the photo of the real one, or your own, and men's college basketball's is your own photo of the championship trophy once you have put one in its folder (section 14).

### The Gauntlet (PgDn)

One team's road to the title. The team stands at the left with its chance to win it all in gold, and what the books and the market say of it. Each round is a column: the chance to come through it and all before it, the likeliest opponent as a large plate with how likely it is them and the chance to beat them, how the two did against each other this season, and the next two it could be. Before the playoffs it is the road as if the season ended today. Once they are on, a round that was played shows how it went, a team with a bye says so, and a team that is out says where it went out.

Along the foot is everybody in the field, each with its chance of the title: h / l go along it, [ and ] to the next conference, league, division or region, and a click on any team shows its road. It opens on your favorite, else on the likeliest champion, or on the team of the series you picked on Center Stage. Enter opens the team's page, and esc there comes back; `o` has everybody's title odds. All six rounds of a basketball tournament stand side by side in a wide window; in a narrow one j / k go along them. It needs the same window as Center Stage. The Premier League has a race and no rounds, so there PgDn goes straight to the lists.

### The lists (PgDn twice)

PgDn goes on from The Gauntlet to the lists, and PgUp comes back. Rounds run left to right, each series wired back to the ones it came from, the wire leaving from the winner's line, so you can follow a team across the page:

```
    1st Round            2nd Round           Conf Finals

 (D1) BUF      4✓──┐
 (WC1) BOS     2   ├─ (D1) BUF      3
                   │  (D3) MTL      4✓──┐
 (D2) TBL      3   │                    │
 (D3) MTL      4✓──┘                    ├─ (D1) CAR      4✓
```

Seeds are in brackets, the series or game score on the right, a check marks the winner and losers are dimmed; the champion is named at the top with a ♛, and your favorites are starred. A team with a bye starts in the round it joined, and an Olympic gold medal game has the bronze medal game under it. Last season's bracket stays up until the new season's first games. Where the screen is wide enough, MLB's postseason is drawn as MLB draws it: the American League from the left, the National League from the right, the World Series in the middle.

| League | The bracket |
| --- | --- |
| NFL | ESPN's postseason weeks, the seeds from the standings |
| College football | the College Football Playoff's twelve teams, the committee's seeds and ESPN's games, projected before the field is picked (below) |
| NBA | ESPN's playoff games by month, folded back into series with ESPN's own series scores |
| WNBA | ESPN's playoff games: the top eight, best of three, then five, then seven for the title |
| College basketball, men's and women's | the NCAA tournament from the round of 64, region by region in seed order (the First Four is left out so the bracket lines up); until its first games, a line saying when the bracket fills in |
| NHL | the NHL's own published bracket, with its seeds |
| AHL | HockeyTech's Calder Cup bracket with series wins: the first round best of three, the division rounds best of five, the last two best of seven |
| College hockey | the NCAA tournament once it starts in March: four regionals of four teams, each named by its site, then the Frozen Four |
| MLB | MLB's postseason schedule, folded back into series |
| MLS | the MLS Cup Playoffs by conference: the wild card game, Round One's best of three on one line, the conference semifinals and finals, then MLS Cup; a game settled on penalties shows the shootout's score |
| NWSL | the top eight: the quarterfinals and semifinals at the higher seed, then the championship |
| Premier League | no playoffs: the title race instead (below) |
| Minor League | MLB's Stats API, a bracket a level: Triple-A first (its two league championship series and the one-game Triple-A final), then each league's division and championship series, each champion with a ♛ |
| College baseball | the Men's College World Series as its two four-team double-elimination brackets, each game wired to the next, the championship final beside them |
| College softball | the Women's College World Series stage by stage (its brackets cross over, so the games are not wired) |
| Olympics | the knockout games, from the qualification playoffs to the gold medal game, on the Medal Round tab |

In college football and men's and women's college basketball the list is the bracket alone (the polls are on the Rankings tab, the title odds behind o on Betting), and a game not played yet has each team's odds to the right of its name: its moneyline (-180, +150), else its side of the point spread (-6.5, +6.5, PK), as the Betting tab has them (Action Network's consensus, else the sportsbooks' average, else ESPN's own line). A game with no line, or with a team still to come, has none, and from the start its score takes their place. In a narrow box the team's letters and the odds stay and the seed gives way: (12) becomes 12 in college football's boxes, and basketball's bracket drops it.

In MLS and the NWSL each round's winner sits on a bar in its alternate colour, with every club's logo beside its abbreviation in Kitty, Ghostty and WezTerm. Under the bracket, the clubs still standing (the champion's road, once there is one), each with every round won, the score and against whom, and its next match; then the playoffs in numbers: the higher seeds through, the upsets, the games settled on penalties. The season's top scorers sit under the championship odds, or under the bracket on a screen too narrow for the odds beside it.

### College football's bracket

College football's list is the College Football Playoff's bracket drawn out, with a champion's stage of its own (j / k scroll it on a short screen); every FBS poll and the field by seed are on the Rankings tab. Twelve teams, the four highest-ranked on a bye: the first round (8 v 9, 5 v 12, 6 v 11, 7 v 10) at the higher seed, its winners against 1, 4, 3 and 2 in the quarterfinals, then the semifinals and the final, with no reseeding.

The bracket is drawn out before anyone is in it. Each game is a box, its bowl and day in the top edge (a first-round game's day, kickoff and town, as it is played at the higher seed's stadium), the clock while it is on and Final after it; inside, the seeds, the teams and the score, each place still to be decided dotted, with the one it waits on: (8/9) for the first round's winner. The Fiesta, Cotton, Peach and Rose Bowls host the quarterfinals and the Orange and Sugar Bowls the semifinals; until a team is in a semifinal it says Orange or Sugar, because ESPN's schedule says which half of the bracket plays in which bowl only then (and which quarterfinal is which bowl once the committee has placed the field: before that a quarterfinal is just that). In Kitty and Ghostty each box has its bowl's logo, small, beside the teams (the Playoff's own mark in the first round, the final and a semifinal still Orange or Sugar).

In the empty room under the National Championship's box, on the right of the bracket, is the champion's stage (under the whole bracket where that room is too narrow): the title game's logo on the left, a gold-framed place for the champion's logo in the middle, dashed until the final is decided, the trophy on the right (your own photo of it where you keep one: section 14), and NATIONAL CHAMPION under them in white letters trimmed in black and gold. Where the terminal shows no pictures, the stage is drawn in text: the champion's name in its colours in a gold frame, the game's day and town, and the lettering.

Once the committee has picked the field, the bracket is its seeds, with each game's bowl and day (its kickoff in your time), each team's odds until it starts, the clock while it is on, the score and a check on the winner, and the champion with a ♛ at the top. Before that, the bracket is projected from the committee's latest rankings by its rules for 2026-27, and says so: the highest-ranked team of the ACC, the Big Ten, the Big 12 and the SEC (standing in for its champion), the highest-ranked team of the other six FBS conferences and Notre Dame when it is in the top 12 get the automatic bids, the rest go in by rank, and the twelve are seeded straight by rank. Before the committee's first rankings in November, the AP Top 25 stands in.

Every FBS poll and the field by seed (with each team's record, the committee's rank and its conference, an asterisk on an automatic bid in a projection, and the next in line) are on the Rankings tab. Each team's chance to win the national championship is on the Betting tab: o opens it (section 9).

### Championship odds

Beside the bracket (below it under 150 columns), every team's chance of winning the title: Kalshi's championship market (the middle of the bid and the ask) blended with DraftKings' futures as ESPN carries them (the bookmaker's margin taken out), the field scaled to 100%. A strip draws the whole field to scale in the teams' colours; below it the top 25 each get a meter with the market's price (mkt) and the book's odds, and teams that are out drop off. In soccer, in Kitty and Ghostty, the strip and the meters are drawn bars. Prices refresh every 10 minutes (the book every 30).

The NHL has no sportsbook board on ESPN this season, so its odds are Kalshi's alone; the WNBA's, women's college basketball's, men's college hockey's, MLS's, the NWSL's and the Premier League's come from Kalshi (the WNBA's also from a sportsbook's futures). The AHL and college baseball have no market, so sportst estimates theirs (the AHL's from the standings, points % pulled toward .500 early on; college baseball's from the D1Baseball Top 25) and says so. Minor League Baseball, college softball and the Olympics have no odds panel; college football's and men's and women's college basketball's odds are on Center Stage and behind `o` on the Betting tab, and their list is the bracket alone.

**Title Shot** is what `o` opens on college football's and college basketball's Betting tab, in Kitty, Ghostty and WezTerm: a window over the tab with the eight likeliest champions in a row, each team's best player as large as its chance, and under each a plate in the team's colours with its logo, its place in the poll, the chance in big figures and the book's price. Along the foot is the picked team's next game, with the books' line and each side's chance to win it. h / l go from team to team and j on to every other team with a chance, [ and ] show Kalshi's or the book's odds alone, enter opens the team's page (esc there comes back), and `o` or esc closes the window. PgDn has the list, which is all a smaller window or a terminal without pictures shows.

### The title race (the Premier League)

The Premier League has no playoffs, so its tab 8 is the title race. Behind Center Stage is the table, with each club's games, wins, draws and losses, goal difference and points, its gap to the top and the most points it can still reach (three for each game left of its 38), whether it can still be champion, and lines under the Champions League places, the Europa League place and above the drop. The championship odds sit beside it as for any league.

### The playoff picture

From a new season's first games until its postseason, the lists show who would be in if the season ended today, conference by conference by seed (division by division in the AHL), with the record (and points in hockey), the streak and a dashed line at the cut; the NBA adds a second line for the play-in (seeds 7 to 10). College football and basketball have no picture here: their polls are on the Rankings tab, college football's bracket is projected from the committee's rankings until the field is picked, and college basketball's tab says when its bracket fills in. Men's college hockey shows the USCHO poll, then the 16-team field today's NPI would pick, each conference's leader in with its automatic bid, in four regionals (1 v 16, 8 v 9 ...): a picture, not a bracketology, since the committee also moves teams for host sites and to keep conference rivals apart. From 128 columns its championship odds sit beside them, so the whole page fits one screen at 174.

### If the playoffs started today (NFL, MLB, NHL, AHL, NBA)

During the season the picture is followed by the bracket today's standings would make, each game or series with sportst's chance of winning it. In later rounds each favourite goes through, so it shows the likeliest path, not a prediction of every result.

- **NHL:** its own format, the top three of each division and two wild cards a conference, the better division winner meeting the second wild card (A1 is the Atlantic's first place; M Metropolitan, C Central, P Pacific). A series' chance is one game's (from the gap in points %, pulled toward the middle early on, with a little home ice) played out over seven.
- **AHL:** each division's first round in the Calder Cup format (the Atlantic's top six, the North's and the Central's top five and the Pacific's top seven, best of three, the top seeds on a bye), and the first team out with how far it trails.
- **NBA:** the play-in first (seeds 1 to 6 go straight in, 7 meets 8 for the seventh seed, 9 meets 10, the loser of 7-8 meets the winner of 9-10 for the eighth), each game's chance from win %, then 1 v 8, 4 v 5, 3 v 6 and 2 v 7, best of seven.
- **NFL:** four division winners (seeds 1 to 4) and three wild cards (5 to 7) a conference. The 1 seed sits out the wild-card round (2 v 7, 3 v 6, 4 v 5), then the field is reseeded; the higher seed is at home until the neutral Super Bowl. Each game's chance comes from the two records (log5 on win %, each pulled toward .500 by 11 games' worth) and 5 points of home field.
- **MLB** (until the real bracket): three division winners (1 to 3) and three wild cards (4 to 6) a league. The top two sit out the best-of-three wild-card round (3 v 6 and 4 v 5, all at the higher seed); the winners meet them without reseeding (1 v the 4-5 winner, 2 v the 3-6 winner) over five, then seven for the pennant and the World Series (the better record at home). A series' chance is one game's (log5 on win %, each pulled toward .500 by 70 games' worth, and home field) played out over three, five or seven.

## 13. Betting lines and upset watch

Every game carries its line: the spread (the run line in baseball, the puck line in hockey), the over/under and both moneylines, with the opening number beside the current one and an arrow when it has moved. In football the spread says who the favourite is; in hockey and baseball the spread is fixed at 1.5, so the moneyline decides it. A soccer game has a third price, the draw's, and its half-goal spread is the same three results put another way (-0.5 is a win, +0.5 a win or a draw).

**Upset watch:** when a real favourite is losing, tied late or barely ahead late, its game is tinted orange on the scoreboard and listed in the footer, and U jumps to the next one. A real favourite has a spread of at least 3 points or a moneyline of -150 or shorter (both adjustable, section 17); a three-run lead counts as safe in baseball, two goals in hockey and eight points in football.

ESPN drops the odds from its scoreboard the moment a game starts, so sportst keeps its own copy in `~/.cache/sportst/lines.json`, recording every change it sees; for a game that started before sportst saw its line, it asks ESPN's core API, which still has it. To keep tracking lines while the app is closed, run it from cron, and `--read` to have sportst read every league's games before they start while the app is closed, for the Betting tab's results and its record against the close (section 9; while it runs, the app reads every game itself). Type `crontab -e`, add these lines (with your own path from `command -v sportst`), save and close:

```
*/30 * * * * /home/you/.local/bin/sportst --scores -L nfl > /dev/null 2>&1
5,35 * * * * /home/you/.local/bin/sportst --read > /dev/null 2>&1
```

## 14. Colours and logos

### Team colours

Every team prints in its own colour wherever it appears: built-in tables for the NFL, NHL, AHL, MLB and the colleges (college baseball uses college football's), national colours for Olympic nations, and ESPN's colour for anyone else. Teams whose colour is black or near-black use their second colour so they stay readable (Raiders, Bruins, Penguins, Kings, White Sox, Padres, Missouri, Iowa, UCF, Vanderbilt).

`"team_color_overrides": {"mlb": {"SD": "#FFC425"}}` pins a team to any hex. `"color_floor": 0.62` is how bright a team colour's strongest channel must be, 0 to 1: lower it to stay closer to the official colours, raise it if your background is not very dark. `"team_colors": false` turns team colours off.

### Team badges

By default a team's mark (under a final on the Scoreboard, by the score on the Game Center's Square cards where it fits) is its badge, framed like a 1980s TV score bug: the team's letters in a bold pixel font on its colour, with a rim and a bottom bar in its second colour. It is six rows tall, needs nothing fetched, and every team gets one, the AHL, college teams and Olympic nations too. Settings → Display → Team logos, or `"team_logos"`: `badges` (the default), `drawn` (the logo in blocks, below) or `off`. In a terminal that shows pictures the real logo takes the badge's place.

### Logos drawn in blocks

With `"team_logos": "drawn"` the logo is ESPN's own artwork (the AHL's from its site; a flag in the Olympics), fetched once into `~/.cache/sportst/logos/` and drawn in colour (at most 8 rows by 24 columns), in ESPN's normal or dark-background version, whichever reads better on black. `sportst --logo-test` prints a badge and the logo in every style; set `logo_art` to the sharpest that draws cleanly:

| `logo_art` | |
| --- | --- |
| `sextants` | 2 x 3 a cell (Unicode 13, 2020); `blocks`, the default, means this too |
| `octants` | 2 x 4 a cell (Unicode 16, 2024): sharper where the font draws all 256 |
| `quadrants` | 2 x 2 a cell, classic Block Elements (Unicode 1.0, 1991): lower resolution, but every monospace font draws it evenly |
| `halfblocks` | 2 x 1 a cell, works anywhere |
| `ascii` | .:-=+*#%@ in the logo's colours |
| `off` | no logo and no badge |

### College baseball logos

ESPN numbers college baseball teams apart from its other college sports, so sportst takes their logos from ESPN's baseball data. The 26 programs whose caps carry a mark of their own show it instead of the school's logo: nine from ESPN, where the school's second logo is the caps' mark (Florida's F, Texas's T, Iowa's I, Army, Louisiana, Illinois State, Campbell, Penn and Rider), and seventeen as their Wikipedia articles show them, from Wikimedia's thumbnail host (Arkansas's A, LSU, Mississippi State, South Carolina, Clemson, Florida State, Arizona State, Kansas State, Ole Miss, Fresno State, Miami, San José State, Old Dominion, Florida Atlantic, New Mexico, Pepperdine and Wichita State). Each is fetched once and kept with the other logos; until it arrives, or while Wikimedia is busy, the school's logo stands in. Every other team shows the school's own mark from ESPN.

### College basketball's retro logos

Men's and women's college basketball show 75 schools' marks from their past in place of today's logos - Michigan's wolverine in a sailor's cap, Arizona State's Sparky over ASU, UCLA's Joe Bruin, Florida's gator in his F sweater, Texas's longhorn in his T hat - wherever the school's logo goes: beside the Game Center's score (glowing when the team scores), under a final on the Scoreboard (lit by the winner's glow), on a team's page and small down the lists. They cover most of the ACC, the Big Ten, the Big 12, the SEC and the Big East, and Boise State and Tulane:

- **ACC:** Boston College, California, Clemson, Duke, Georgia Tech, Louisville, Miami, NC State, North Carolina, Notre Dame, Pittsburgh, SMU, Stanford, Syracuse, Virginia, Virginia Tech, Wake Forest
- **Big Ten:** Iowa, Maryland, Michigan, Michigan State, Minnesota, Nebraska, Northwestern, Ohio State, Oregon, Penn State, Purdue, Rutgers, UCLA, USC, Washington, Wisconsin
- **Big 12:** Arizona, Arizona State, Baylor, BYU, Cincinnati, Colorado, Houston, Iowa State, Kansas, Kansas State, Oklahoma State, TCU, Texas Tech, UCF, West Virginia
- **SEC:** Alabama, Arkansas, Auburn, Florida, Georgia, Kentucky, LSU, Mississippi State, Missouri, Oklahoma, South Carolina, Tennessee, Texas, Texas A&M, Vanderbilt
- **Big East:** Butler, Creighton, DePaul, Georgetown, Marquette, St. John's, Seton Hall, UConn, Villanova, Xavier

Each comes from Chris Creamer's [SportsLogos.Net](https://www.sportslogos.net) (section 20), fetched once, cut to the mark and kept with the other logos: about half a second's work the first time a school shows, so a list of them fills in over a few seconds the first time; until a mark arrives the school's own logo stands in. The white of the sheet it was drawn on is cleared round the mark and in the gaps inside it (between an arm and the body, a tail and a leg); the white that belongs to the drawing stays. A school whose old marks are a Native American likeness or Confederate, or no different from today's, keeps its own logo, as every other school does.

### College hockey's retro logos

College hockey does the same for 44 of Division I's schools, from the same site. A school with a hockey mark of its own shows it - Minnesota's Goldy Gopher skating with his stick, Quinnipiac's bobcat at a puck, Merrimack's warrior on skates - and the rest their best old mark: Wisconsin's Bucky in front of the W, Michigan Tech's husky in the university's ring, Colorado College's tiger in its shield, Denver Boone, Yale's bulldog on the Y, Boston University's terrier. A school that also has a basketball mark and no hockey one shows the basketball mark (Michigan's wolverine in a sailor's cap, Michigan State's Sparty, Notre Dame's leprechaun, Boston College's eagle):

- **Atlantic Hockey America:** Air Force, Army, Bentley, Holy Cross, Mercyhurst, Robert Morris, Sacred Heart
- **Big Ten:** Michigan, Michigan State, Minnesota, Notre Dame, Ohio State, Penn State, Wisconsin
- **CCHA:** Bowling Green, Michigan Tech, Northern Michigan, St. Thomas
- **ECAC:** Brown, Colgate, Cornell, Harvard, Princeton, Quinnipiac, Yale
- **Hockey East:** Boston College, Boston University, Massachusetts, Merrimack, New Hampshire, Northeastern, Providence, UConn, UMass Lowell, Vermont
- **NCHC:** Arizona State, Colorado College, Denver, Miami, Omaha, St. Cloud State, Western Michigan
- **Independents:** Lindenwood, Stonehill

North Dakota keeps its Fighting Hawks (its old mark is the Fighting Sioux head), and Minnesota Duluth its bulldog: SportsLogos.Net does not have the old skating one. RPI, Maine and Colgate's flaming C are there only as GIFs, which sportst does not read, and RIT's tiger sits over black letters that vanish on a dark screen; the rest of Division I has no old mark there that differs from today's.

### Real pictures in Kitty, Ghostty and WezTerm

Kitty, Ghostty and WezTerm can show real images, and sportst uses them when it finds itself in one. WezTerm needs its Kitty graphics on (`config.enable_kitty_graphics = true` in its wezterm.lua; sportst's own window on Windows has them on). Wherever this README says Kitty and Ghostty, WezTerm counts too. Pictures replace the text art for:

- **the rail:** the screens, the leagues' logos (in one colour; in their own, muted, when it is expanded) and the day's scores, in light capitals;
- **the wordmark:** sportst. over its two racing stripes at the top of the rail, drawn at the terminal's own cell size, and its five turns into a league's name (in the Classic layout, the Overview's SPORTS TERMINAL title in chrome in your scheme's colours);
- **the teams' grounds** behind a team's page and Home Field's poster, in ESPN's photos or your own (below);
- **the trophies** beside a college rivalry's game on the Scoreboard, in its styles and in the list's corner (football, basketball, hockey and baseball), and the College Football Playoff's on its games, from your own photos (below);
- **the Game Center's Under the Lights style, whole:** the field, court, ice, pitch or diamond, the stands, both teams' panels, every play and the players' photos;
- **logos:** big beside the Game Center's score, under a final and on a team's page; small beside every team down the lists;
- **the Game Center's bulbs,** drawn by sportst at the terminal's own pixel size, **and its football,** a photo of a real ball (the NFL's; in college the home team's conference's);
- **college football's playoff bracket:** each game's bowl logo in its box, and the champion's stage under the National Championship: the title game's logo, the champion's logo in a gold frame, the trophy cut out of its photo (or your own photo of it, below) and NATIONAL CHAMPION lettered in white, black and gold;
- **players' photos** (drivers', golfers' and tennis players' too), **the cars** (F1's from formula1.com, NASCAR's from the photos in each driver's Wikipedia article; each large in its own pop-up too), a Grand Prix's circuit map (large in its own pop-up), a NASCAR race's logo, its track and the track's map (large in its own pop-up), a golf course drawn from its map in its own pop-up, golf's and tennis's styles and WWE's and AEW's pages whole (below), and **Kim's** original 8-bit portrait;
- **pictures under the text:** The Main Event's poster and tiles, the Scoreboard styles' cards, boards and banners with the logos and photos on them, the Tale of the Tape's colours, bulbs, lamps, bars and chart, the Scouting styles' boards, the Boxscore styles' courts, rinks, pitches, fields and diamonds with their players' photos, the Plays styles' fields, lights and notebook, the Stats styles' board, cards and meters with their logos and photos, Rankings' cards and poster, Center Stage's trophies, plates, lights and champions, the Race styles' posters, tracks, cars and charts, the racing Schedule styles' neon signs, maps and posters, the racing Results styles' letters, bulbs, lamps, flaps, cars and charts, golf's and tennis's styles (the courses, courts, boards, cards and lockers with the players' photos in them), the Favorites tab's banners and scoreboard, the Roster styles' lockers and jerseys, grounds and photos, Home Field's posters and bands on the Standings tab, the Control Room's desk and monitors on the Settings tab, the drive chart, win probability, the game flow, a NASCAR driver's rating race by race, the rink, the court, the diamond and the strike zone, and soccer's charts: win probability's three bands, the Plays tab's momentum, xG race and average positions, the season so far, team stats, the Golden Boot, attack v defence, the title odds, the Game Center's timeline and possession, a player's last ten;
- **the pages one PgDn behind the styles, and the ones before a game:** The Full Slate, Next Up, the Starting Lineups, Player Poster, The Weigh-In, The Drive Chart, The Whole League, The Player Board, Every Ballot, The Finishing Order, The Paddock, racing's Contenders, Hole by Hole, Every Court and Medal Night;
- **the windows over the page** (section 4): The Tunnel (the leagues), The League Wall (conferences, the Olympics' sports and the calendar), Title Shot, The Headline, The Keyboard and The Credits, with the page behind them in greys and in the shade; and on any page and window info's boxes, The Tags, with their lines and frames;
- **the lettering of all of these:** one typeface, Anybody, drawn by sportst from its outlines at the terminal's own pixel size, heavy and narrow for names and numbers, wide for labels (its makers and its licence: section 23). A scoreboard's bulbs and lamps, the handwriting and the neon signs keep letters of their own;
- **rounded ends** on the picked tab, the chips and the bottom line's keys.

Everything else stays text and works the same, and a menu or a card of text hides the pictures under it until it closes. Logos are fetched once more at 256 pixels for pictures and cached beside the others.

**How it knows.** Before the app starts, sportst asks the terminal its name and version, whether it takes Kitty pictures and whether it draws each frame whole (synchronized output), and each terminal gets the best it can show:

- Kitty 0.28 or newer and Ghostty draw the pictures in Unicode placeholder cells; an older Kitty gets text art.
- Kitty before 0.33 holds a frame back only while it is under 1 MB, so there a heavy page's pictures follow its words instead of coming with them.
- WezTerm draws no placeholder cells, so sportst lays each picture over its own cells after every frame. Text cannot stand on a picture there, so a news story, help, info and the credits keep their plain cards in WezTerm, and behind a picker, the calendar or the title odds the tab is its list, in its colours and without the shade.
- Ghostty before 1.4 keeps one frame a picture, so there the CRT glass's flicker and grain go as strips of frames.
- Every other terminal gets text art, and so do Kitty, Ghostty and WezTerm inside tmux or screen, which do not pass the questions on.
- Windows gives a program no way to ask, so there pictures need Settings → Display → Pictures → real images, or `SPORTST_PICTURES=images` (section 17), which sportst's own window sets.

The System card (Settings → About sportst) says what it found, in its Pictures row ("real images (kitty answered)") and its Drawing row. `"pictures"` is `auto` (ask the terminal; the default), `images` (send pictures anyway, for another terminal that shows Kitty-protocol images) or `text`. Switching to text art takes the pictures off at once, and switching back brings them back; where sportst started without them, they come at the next start.

### Meters

Every meter (the pace ladders, Hot and cold, championship and title odds, the four factors, conference strength, the CRT effects card) is lit in the team's colour (green and red for good and bad) along its scale. Settings → Display → Meters, or the CRT effects card's Meters row, picks one look for them all:

| Look | `meter_style` | |
| --- | --- | --- |
| hairlines | `hairline` | a heavy lit line over a fine grey one, the Clubhouse's (the default) |
| LED segments | `led` | an old stereo's level meter: a tall lit segment, a dark gap, the next |
| LED dots | `dots` | a row of small square lamps |
| bricks | `bricks` | blocks with a sliver of gap after and above each, stacking like bricks |
| raised blocks | `raised` | blocks with a darker right edge and foot, as though lit from the top left |
| solid bar | `solid` | one bar, the lower three quarters of each cell |
| shaded blocks | `shade` | a 1980s terminal's full blocks, the last three shading off: █████▓▒░ |

The segments are the sextant logos' characters (Symbols for Legacy Computing); with `logo_art` at quadrants, halfblocks or ascii each look falls back to plainer block elements, except shaded blocks, which every font draws. The racing charts (the race flow, the tyres, a driver against his teammate) are rows of LED segments whatever look the meters have: a lamp a lap, or a few laps. In CRT mode the bloom makes LED segments and dots glow. The two-colour bars that split a stat between the teams are shares, not meters, and stay solid.

### Colour schemes

The app's own colours (titles, headings, borders, the cursor bar, the tab bar, the Overview's title) come from the Clubhouse scheme, one of four in the spirit of a network's sports graphics from the 1970s to the 90s, or one of twenty-nine team themes; team colours are drawn on top.

| Scheme | `color_scheme` | |
| --- | --- | --- |
| Retro ESPN | `espn` | flagship red titles and cursor bar, ticker-gold headings and active tab, cream text, on black; red borders, the boxes inside them in gold |
| Retro ABC Sports | `abc` | bright yellow headings and cursor bar, white titles, royal-blue borders (the boxes inside them in yellow), on deep blue |
| Retro CBS Sports | `cbs` | royal-blue titles and cursor bar, silver headings and active tab, white text, on blue-black; royal-blue borders, the boxes inside them in silver |
| Retro NBC Sports | `nbc` | gold headings, orange titles, peacock-teal borders and active tab (the boxes inside them in peacock purple), a purple cursor bar, on ink (#0A0A10) |
| Clubhouse | `clubhouse` | cream text and mint labels on near-black ink (#0B0D11), red for what is live, gold for your teams, grey hairlines; the default |

The team themes are each in one team's own colours: its main colour on the bars (the active tab, THE WIRE), its brightest in the headings and the picked row's mark, its dark in the ink, the picked row's ground and the hairlines, the Today list's bands in its two colours, and the rail's wordmark (the letters, the full stop and the three stripes) in its colours. Red still means live (orange in the Bulls', the Blackhawks' and the Wild's, whose own red is everywhere) and gold your teams. The Phoenix Suns' theme has a sunset besides: its section labels run from gold to rose, its bars from orange into purple (their words dark on the orange) and the wordmark's three stripes through all of it, gold to purple.

| Theme | `color_scheme` | League | Colours |
| --- | --- | --- | --- |
| Chicago Bears | `bears` | NFL | navy and orange |
| Cleveland Browns | `browns` | NFL | brown and orange |
| Detroit Lions | `lions` | NFL | Honolulu blue and silver |
| Jacksonville Jaguars | `jaguars` | NFL | teal, gold and black |
| Las Vegas Raiders | `raiders` | NFL | silver and black |
| Los Angeles Chargers | `chargers` | NFL | powder blue, sunshine gold and white |
| Los Angeles Rams | `rams` | NFL | Rams royal, sol and bone |
| Miami Dolphins | `dolphins` | NFL | aqua, orange and marine blue |
| Minnesota Vikings | `vikings` | NFL | purple and gold |
| New England Patriots | `patriots` | NFL | nautical blue, red and silver |
| Pittsburgh Steelers | `steelers` | NFL | black and gold |
| Tennessee Titans | `titans` | NFL | Titans blue, red and white |
| Washington Commanders | `commanders` | NFL | burgundy and gold |
| Charlotte Hornets | `hornets` | NBA | teal, purple and grey |
| Chicago Bulls | `bulls` | NBA | red and black |
| Denver Nuggets | `nuggets` | NBA | midnight navy, sunshine yellow and flatirons red |
| Miami Heat | `heat` | NBA | red, yellow and black |
| Milwaukee Bucks | `bucks` | NBA | Good Land green and Cream City cream |
| Oklahoma City Thunder | `thunder` | NBA | Thunder blue, sunset and yellow |
| Phoenix Suns | `suns` | NBA | purple and orange, with a sunset gradient |
| Anaheim Ducks | `ducks` | NHL | orange, gold and black |
| Buffalo Sabres | `sabres` | NHL | royal blue and gold |
| Chicago Blackhawks | `blackhawks` | NHL | red, black and white |
| Colorado Avalanche | `avalanche` | NHL | burgundy, steel blue and silver |
| Minnesota Wild | `wild` | NHL | forest green, iron range red and Minnesota wheat |
| San Jose Sharks | `sharks` | NHL | deep Pacific teal, black and burnt orange |
| Seattle Kraken | `kraken` | NHL | deep sea blue and ice blue |
| Vegas Golden Knights | `goldenknights` | NHL | steel grey, gold and red |
| San Diego Padres | `padres` | MLB | brown and gold |

Settings → Display → Colour scheme steps through them with h / l, repainting as you go. enter lists them under their headings (the retro broadcasts, then the NFL, NBA, NHL and MLB teams), each with three of its colours and what they are, and the app behind the list shows the one picked as you move, so you can try them before keeping one (section 16). A background left at a scheme's own follows the new one. The schemes are colour palettes only; sportst is not affiliated with any network or team.

### CRT mode

Settings → Display → CRT effect turns sportst into an old phosphor terminal, and a new install starts with it on: the colour phosphor, every effect at the standard except a finer aperture grille, less bloom and softer focus (4), lighter grain (3) and a faint hum bar (2). It has two layers, like the real thing: what sportst draws in the text, in any colour terminal, and the glass, see-through pictures over the text in Kitty, Ghostty and WezTerm. Each effect's level lives under its name in `crt_levels` (section 17).

| Effect | `crt_levels` | What it does |
| --- | --- | --- |
| *In any colour terminal* | | |
| Phosphor | (`crt_phosphor`) | everything in one phosphor colour: green (P1), amber (P3) or white (P4); or colour, the scheme and team colours as they are |
| Raised blacks | `blacks` | the background a lit tube's faint glow, not true black |
| Power-on | `power` | a dot, a line, then the picture opening out (any key skips it) |
| Persistence | `trails` | moving text and the cursor bar leave a trail that fades in a fraction of a second |
| Burn-in | `burn` | the tab bar and borders leave a faint ghost after a minute and a half on screen |
| Sync slips | `slips` | now and then a row or two jumps a cell to the right and back |
| Typewriter | `type` | new text arrives a character at a time, as down a slow serial line (a screen in under a second) |
| POST screen | `post` | a power-on self test before the first screen (any key skips it) |
| Blinking alerts | `blink` | a score or upset alert blinks until you press a key; nothing else ever blinks |
| Update flash | `flash` | a number that changes with fresh data flashes bright for a moment |
| *Kitty, Ghostty and WezTerm, on top* | | |
| Scanlines | `scanlines` | a thin dark gap between every few rows of pixels |
| Aperture grille | `grille` | a fine red, green and blue stripe, close up |
| Bloom | `bloom` | a wide glow round bright text, meters and bars |
| Soft focus | `focus` | a tight haze over every lit cell |
| Colour fringes | `fringes` | red off the left edge of each word, blue off its right |
| Vignette | `vignette` | the edges and corners darker than the middle |
| Grain | `grain` | faint moving grain (not in WezTerm) |
| Flicker | `flicker` | a light, uneven flicker of the whole picture |
| Hum bar | `hum` | a faint brighter band drifting down the screen |
| Curvature | `curve` | the tube's face bulging out to a curved rim (the text stays on its grid) |
| Glare | `glare` | a soft oval of the room's light on the glass |
| Bezel | `bezel` | a dark frame round the picture (on a screen of 64x16 or more), taking the outer ring of cells |

The typewriter, trails, flash and glow leave alone what moves on its own (a scoring logo's glow, a leader's blink, the live wire), so it moves as cleanly as without CRT mode. In WezTerm the still layers are laid once, the glow can take up to a second to return where text has just changed, and the flicker and the hum bar are a loop WezTerm plays itself, so T cannot restart the hum bar there.

#### The CRT effects card (Settings → Display → CRT effects)

Every effect but the phosphor has a level from 0 to 10: 5 is the standard, 0 turns it off and 10 makes it twice as strong. The card lists every effect with its level as a meter and, at the top, the CRT effect switch, the phosphor, a bitmap-style font and its size, and the meters' look. Every change shows at once and is saved as you go, and the line under the list says what the picked level comes to (how long the power-on takes, how soon a border burns in). A click on a meter sets that level. The glass's levels can be set in any terminal and apply wherever there is glass. R on the CRT effects row, or Actions → "Reset settings to defaults", puts every effect back to the standard. In the Control Room each effect is a fader on the desk as well. Its keys are in section 16.

#### A bitmap-style font and its size

Pick a font from the terminals of the day on the card's Font row (h / l); sportst checks fontconfig and says whether it is installed, and "in use" when the terminal's config already sets it:

| Font | Where to get it |
| --- | --- |
| VT323 | Google Fonts (fonts.google.com, VT323) |
| Glass TTY VT220 | `sudo apt install fonts-glasstty` (or github.com/svofski/glasstty) |
| IBM 3270 | `sudo apt install fonts-3270` (or github.com/rbanffy/3270font) |
| Px437 IBM VGA | the Ultimate Oldschool PC Font Pack (int10h.org/oldschool-pc-fonts) |
| Terminus | `sudo apt install fonts-terminus-otb`; Kitty draws no bitmap fonts, so there it needs the TrueType copy, Terminus (TTF), from files.ax86.net/terminus-ttf |
| the terminal's own | sportst leaves the font alone (the standard) |

On Linux Mint or Ubuntu, this installs all of them (the last line lists the six families it put in place):

```bash
sudo apt update && \
sudo apt install -y fonts-3270 fonts-glasstty fonts-terminus-otb curl unzip && \
mkdir -p ~/.local/share/fonts/sportst-crt && \
tmp=$(mktemp -d) && \
curl -fsSL -o ~/.local/share/fonts/sportst-crt/VT323-Regular.ttf \
  https://raw.githubusercontent.com/google/fonts/main/ofl/vt323/VT323-Regular.ttf && \
curl -fsSL -o "$tmp/oldschool.zip" \
  https://int10h.org/oldschool-pc-fonts/download/oldschool_pc_font_pack_v2.2_linux.zip && \
unzip -j -o -q "$tmp/oldschool.zip" 'ttf - Px (pixel outline)/Px437_IBM_VGA_8x16.ttf' \
  -d ~/.local/share/fonts/sportst-crt && \
curl -fsSL -o "$tmp/terminus-ttf.zip" https://files.ax86.net/terminus-ttf/files/latest.zip && \
unzip -j -o -q "$tmp/terminus-ttf.zip" '*.ttf' -d ~/.local/share/fonts/sportst-crt && \
rm -rf "$tmp" && \
fc-cache -f && \
fc-list : family | grep -E '^(VT323|Glass TTY VT220|IBM 3270|Px437 IBM VGA 8x16|Terminus|Terminus \(TTF\))$' | sort -u
```

**In Kitty, sportst switches the font itself.** Enter on the Font row writes the font into a block of sportst's own at the end of kitty.conf and has Kitty reload it (SIGUSR1, as ctrl+shift+F5 does), so the whole terminal changes font and keeps it next time. The Font size row does the same for the size, half a point a step (Settings → Display → Font size is the same control); bitmap-style fonts look best a few points above Kitty's usual 11. The block, and nothing else in the file, is sportst's:

```
# sportst: the font and size from its CRT effects card - delete these lines to undo
font_family VT323
font_features VT323-Regular -liga
font_size 16
```

font_features turns off the font's ligatures, which would leave gaps in the grid. sportst keeps a copy of the file as kitty.conf.sportst-backup before it first writes, and "the terminal's own" on the Font row, or R on Font size, takes its lines back out. A font Kitty is given on its command line (`kitty -o font_family=...`, or another `--config` file) wins over kitty.conf, and then nothing changes. sportst does this only in Kitty on the same machine (it finds it by KITTY_PID); over ssh and in other terminals enter copies the line that sets the font to the clipboard (OSC 52) instead:

```
Kitty     font_family IBM 3270          in ~/.config/kitty/kitty.conf (ctrl+shift+F5 reloads it)
Ghostty   font-family = "IBM 3270"      in ~/.config/ghostty/config (ctrl+shift+, reloads it)
```

**Speed and battery.** The glass keeps the terminal redrawing about ten times a second: nothing to a graphics card, but a laptop's battery may notice, and in a terminal drawn without one (a virtual machine) it is the heavy part. Grain, Flicker and the Hum bar at 0 leave nothing moving on its own, and Settings → Display → Pictures → text art takes the glass (and the real logos) away and keeps the rest. The typewriter and update flash draw a little more while they run, and the POST screen adds about two seconds to the start. CRT mode needs colour, so `--no-color` turns it off. In config.json: `crt`, `crt_phosphor`, `crt_font` and `crt_levels` (section 17).

### Your own trophy photos

A college rivalry's trophy is drawn in its game's corner on the Scoreboard (a cup, a bell, a hat ...): college football's, and men's and women's basketball's, hockey's and baseball's (Braggin' Rights, the Beanpot, the Governor's Cup ...; I on the Scoreboard lists the league's). sportst ships no photos of them, since they belong to the schools and papers that took them, but it shows your own in a terminal that shows pictures: put a photo in `~/.local/share/sportst/trophies/` named after the trophy, as a JPEG or a PNG, and the corner cuts it to the trophy, makes a white background see-through and keeps the result in the cache. The Scoreboard's styles show the same photo. The I pop-up on a rivalry game names its trophy's file, for example `golden-boot.jpg` for LSU and Arkansas. A changed or replaced photo shows at once; take it away and the drawn trophy comes back.

The College Football Playoff's trophy goes in the same folder as `cfp-national-championship-trophy.png` (or `.jpg`), and every Playoff game's corner then shows it, within a few seconds even while sportst runs: beside the bowl's logo in the quarterfinals and semifinals the bowls host, beside the Playoff's own mark in the first round and beside the title game's logo in the National Championship (over the game's name while a logo cannot be had), at the same size in every Playoff game. The champion's stage on the Playoffs tab (section 12) uses it in place of the photo it fetches. A photo whose background is already see-through (a PNG cut out round the trophy) is used as it is. The I pop-up on a Playoff game names the file; without it the corner shows the game's logo alone.

Men's college basketball's championship trophy goes there as `ncaa-mens-basketball-championship-trophy.png` (or `.jpg`): Center Stage (section 12) then stands it on the stage in place of the drawn one, cut out the same way.

### Your own photos of the grounds

A team's page in Full House, and its poster on Home Field, stand on a photo of the team's stadium, arena or ballpark (section 6). ESPN has one of most grounds in the NFL, college football, the NBA, the WNBA, college basketball, the NHL and MLB, and where it has none the ground is painted. A photo of your own takes the place of either, in every league: put it in `~/.local/share/sportst/grounds/`, as a JPEG or a PNG, named after the ground as the page's top right corner names it. `Dodger Stadium.jpg` and `dodger-stadium.jpg` both do: capitals, spaces, dashes, accents and apostrophes make no difference. The I pop-up on a team's page and on Home Field names the file for the ground in front of you, and says whose photo is showing.

sportst ships no photos of the grounds, since they belong to whoever took them, and never sends yours anywhere: it reads the file once, makes it as large as ESPN's are (about a million pixels) and keeps that copy in the cache. The folder is looked into every few seconds, so a photo you add, replace or take away shows within about ten seconds, even while the page is open.

The page keeps the top of a photo that is taller than itself, and the middle of one that is wider, and its lower half lies behind the game, the table and the players. So a wide photo with the stands and the field in its upper half suits it best: cut yours to 16:9 with the sky trimmed off, and 1333x750 pixels is all the page uses. A JPEG of up to twelve million pixels can be read (a large one takes up to half a minute the first time, while everything else goes on), and a PNG of up to four million (8 bits a channel, not interlaced); where a photo cannot be read the page shows ESPN's as before, and the I pop-up says so. With Team logos off the ground is painted, whoever has a photo of it.

### Everything else

Orange marks upset watch in every scheme. The app paints a solid background (each scheme brings its own) unless you have chosen yours: `"background": "terminal"` gives your terminal's own back, and any hex works too.

## 15. Favorites

Press 0 (in any league), or tab across to Favorites. Everybody you have starred, in all twenty-four leagues, is on one screen.

**The Rafters.** An arena with a banner for each of your teams, drivers, players, wrestlers and nations in their own colours: the logo, photo or flag, the record, the place in the standings (or the poll), and the last ten games as lamps, lit for a win. A banner is bright on the day its team plays and dark once its season is over; under it hangs the score of a game that is on or just over, and a champion's is white and gold until the next season starts (a wrestler's for as long as they hold the title). The scoreboard in the middle has the season of the one you pick: the record, how a season that is over ended, the last results, the season as a line that climbs with every win (a driver's or golfer's as where each event ended, a nation's as its medals), the record at home, on the road and on neutral ground, the last ten, the streak, and what is next with its channel. Around the Leagues, along the foot, has everybody's games: on now, over today, then the next ones by day. Twenty-four banners fill the wall; more hang on further pages.

**Adding teams** is the page under it (PgDn), and the one Favorites opens on while you have none. It has a small banner for everybody in the league on screen, by division, conference or level (drivers, golfers, tennis players and wrestlers by their place, nations by letter), and yours are lit, with a star. The scoreboard shows the season of the one picked, so you can look before you star. A big league has a page for each conference. The ribbon along the foot goes to any league and says how many of yours are in it, and a search looks in every league at once.

What the wall says is worked out from the schedules and standings the other tabs read. The first time it opens it fills in as they arrive; after that it is there at once.

**The list.** The Rafters needs a terminal that shows pictures (section 14) and a window of about 169x43 (172x45 with CRT mode on). Anywhere else the tab is a list: what you have picked in every league, and below it the teams of the league you are editing (L switches), grouped by conference (a pro league's conference, a college's own, the AHL's division, the Minor Leagues' own leagues): yours first and always open, then each conference as a heading with how many teams it has and how many you starred (★ 2), shut until you open it. College teams in no conference sit under Other teams, and a search (/) opens every conference it finds teams in.

Starred teams float to the top of every other list, in the order they hang: your games lead the scoreboard marked with a star, your team is starred in the box score and the bracket, and the division holding a favorite is drawn first in the standings. Rows inside a division keep their real order, because that order is the standing. A star marks your drivers and players on every screen of their sport, though the Overview's cards are for teams.

A nation starred in the Winter Olympics is starred in every winter sport of every Games: its games lead the hockey scoreboard, its medals are marked in the event lists and results, and it heads the medal table under "Your nations".

Changes are saved to `~/.config/sportst/config.json` at once, and your teams appear on the Overview straight away. Section 16 has the keys.

## 16. Keys

Every key, grouped by where it works; ? shows the same list in the app. A key shown as a capital works in either case (U or u, R or r, Z or z, Q or q ...), so Caps Lock does no harm. The keys shown as small letters, `c g h j k l n o s`, keep their case because their capital is another key: C, G, H, J, K, L, N, O and S each do something of their own. In the Control Room and in a Settings card R puts a setting back to its default; everywhere else it refreshes.

### Moving around

| Key | Does |
| --- | --- |
| `j` `k`, ↓ ↑ | next / previous game, or scroll a panel |
| `J` `K` | scroll the game detail on the right; a page of Scouting, Boxscore and Game Stats' boxes |
| enter | the scouting report for a game not yet played, the box score for any other |
| `Z` | the Game Center for the game picked on any tab (the Overview, a team's page, Betting ...) |
| PgDn PgUp | ten games in a list, or a page of a panel |
| Home End, `G` | first / last |

Where two panes stand side by side (Scouting, Boxscore, Game Stats, Plays, Playoffs) each scrolls on its own: the keys above scroll the lit pane (its border in the accent colour), tab moves to the right pane when it has more to show and then to the next screen, shift-tab comes back, and the wheel scrolls and lights the pane under the pointer.

### Screens

| Key | Does |
| --- | --- |
| `H` | Overview, where sportst opens |
| `1` ... `9` | the tabs after Overview in tab-bar order (1 Scoreboard, 2 Scouting, 3 Boxscore ... 9 Betting; they depend on the league) |
| `0` | Favorites, in every league |
| `#` | Rankings, in the college sports, WWE and AEW |
| `Y` | on a tab with styles: the next one or a list of them; where the sport has a look of its own that one comes first, and what you pick is kept for that sport alone |
| `O` | Settings |
| `\` | the rail compact or expanded (Clubhouse layout) |
| tab, shift-tab | next / previous screen, from any tab (on two panes with more to show, the other pane first) |

### Leagues and sports

| Key | Does |
| --- | --- |
| `P` | the league picker (section 4) |
| `L` | the next league: NFL, CFB, NBA, WNBA, CBB, WCBB, NHL, AHL, CHKY, MLB, MiLB, CBASE, CSOFT, MLS, NWSL, EPL, F1, NASCAR, PGA, Tennis, WWE, AEW, the Olympics |
| `E` | the Olympic sport picker (in the Winter or Summer Olympics) |

### In a picker

| Key | Does |
| --- | --- |
| `j` `k`, ↓ ↑, tab, shift-tab | move |
| PgDn PgUp | ten at a time |
| Home End, `g` `G` | the top / the bottom |
| enter, space | pick |
| `1` ... `9`, `0`, `a` `d` `e` `f` `h` `i` `l` `m` `n` `o` `r` `t` `v` `w` | the league picker: that league at once |
| `/` | filter; backspace edits the filter |
| esc | clear the filter, then close (the key that opened the picker closes it too) |
| ctrl-u | at any prompt (D, /, a setting): clear the line |

### The Tunnel and The League Wall: the pickers as windows

| Key | Does |
| --- | --- |
| ← → ↑ ↓, `j` `k` | from league to league, from tile to tile (`h` `l` too, where they are no league's keys) |
| tab, shift-tab | the next, the one before |
| PgDn PgUp | five on, five back |
| Home End, `g` `G` | the first, the last |
| enter, space | pick |
| `1` ... `9`, `0`, a league's letter | the league picker: that league at once, the letter small or capital |
| `/` | type a name |
| `?` | its keys |
| esc | close, as does a click beside the window; with a name typed, first all of them again |

### Time

| Key | Does |
| --- | --- |
| `h` `l`, ← →, `[` `]` | previous / next day, week when the list shows a week, or Games in the Olympics |
| `T` | today's games, then the whole week's, in turn: football's week as ESPN numbers it, every other league's Sunday to Saturday (section 6, Scoreboard); from another day or week, back to today or this week; the current Games in the Olympics |
| `D` | jump to a date: 2026-09-13, 09/13, 13, yesterday, tomorrow |
| `C` | the calendar |
| `W` | the week round the day shown, or the day again (football: ESPN's week) |

### Filtering

| Key | Does |
| --- | --- |
| `/` | find a team: type part of a name ("new york" finds the Giants and the Jets) and the Scoreboard, Standings, Stats and Betting tabs show only the teams that match (a Stats style picks the one it finds; Olympic events: by name or nation); an empty search clears it |
| `c` | the conference / division list (Scoreboard, Standings, Stats, Betting); in college football, basketball and baseball the Top 25 is one of them |

### Overview tab

| Key | Does |
| --- | --- |
| ← → ↑ ↓ (`h` `l`) | The Main Event: the tile beside, over or under the picked one; up from the first row, back to the main event |
| `j` `k` | the next / previous tile |
| home, end | the main event / the last tile |
| enter, space | open what is on the poster: live, the Game Center; to come, Scouting; over, Game Stats; a race, golf, tennis or wrestling, its own tab |
| `Z` | its Game Center, whatever its state |
| `B` | the picked team of yours: its last result's Game Stats |
| `T` | the league on the rail alone on the page, and every sport again |
| esc | back to the main event, then to every sport |
| PgDn | The Full Slate, then the lists; PgUp from their top, or esc, comes back |

### Overview tab: The Full Slate

| Key | Does |
| --- | --- |
| `h` `j` `k` `l`, ← → ↑ ↓ | the game beside, under or over the picked one |
| `[` `]` | the day before / after, of the seven |
| enter, space | open the picked game: live, the Game Center; to come, Scouting; over, Game Stats |
| `Z` | its Game Center |
| `9` | its Betting |
| `F` | your teams' games in a band of their own, at the top |
| PgDn, PgUp | on to the lists; back to The Main Event (esc too) |

### Overview tab: the lists

| Key | Does |
| --- | --- |
| `j` `k` | pick a favorite team's card, then on down into Today |
| `h` `l`, ← → | its latest result / its next game (Classic layout, in Today: the next column) |
| enter, space | a result: its Game Stats; a next game: its Scouting report (Game Stats once live); in Today: a live game's Game Center, a game to come's Scouting report, a final's Game Stats |
| `Z` | the picked game in the Game Center |
| `B` | the latest result's Game Stats, from either side |

### Scoreboard tab

| Key | Does |
| --- | --- |
| `Y` | the tab's style, for every league: Square Off, The Jumbotron or Home and Away (a click on its name over the tab too) |
| `j` `k` | the next / previous game |
| ↓ ↑ | the same; on Square Off, the card under / over this one |
| `J` `K` | in a style: the next / previous page of games |
| enter | open the picked game: Scouting before it starts, the Boxscore after (`Z`: the Game Center) |
| PgDn | in a style: Top Billing, then the list, with every line and record and the picked game in full |
| PgUp | from the list's top, back to Top Billing (esc from anywhere), and from there to the style |
| `o` | the games being played only; again, every game (a click on the ● chip at the list's top too) |
| `U` | jump to the next game on upset watch |

### Scoreboard tab: Top Billing

| Key | Does |
| --- | --- |
| `h` `j` `k` `l`, ← → ↑ ↓ | the game beside, under or over the picked one |
| `J` `K` | the next / previous page of games |
| enter | open the picked game: Scouting before it starts, the Boxscore after (`Z`: the Game Center) |
| `[` `]` | the week, or the day, before / after |
| `T` | today's games alone, or the week's |
| PgDn, PgUp | on to the list; back to the style (esc too) |

### A day without games: Next Up

| Key | Does |
| --- | --- |
| `j` `k` | another game of the league's next day |
| enter | open it (its Scouting report) |
| `h` `l` | the day before / after |
| `C`, `T` | the calendar; the week |

### Scouting tab and the article card

| Key | Does |
| --- | --- |
| `Y` | the tab's style: The Chalkboard, The Pregame Show or The Scout's Report (a click on its name over the tab too) |
| PgDn, `j` | in a style: the second page, then down it |
| PgUp, `k` | up the second page, and from its top back to the style (Home goes to the top) |
| `n` `N` | pick the next / previous headline (▶ is a video) |
| enter | read the picked headline in the article card (with none picked, the first) |
| esc | let go of the picked headline; then back to the style |

In the article card:

| Key | Does |
| --- | --- |
| `j` `k`, ↓ ↑ | scroll a line |
| space, PgDn PgUp, `J` `K` | a page down / up |
| `G` End, `g` Home | the end, the top |
| `o` | open the story on espn.com in your browser |
| enter | play the video (a video headline, or a story that carries one); with no video, close |
| `n` `N` | the next / previous headline, without closing |
| `X` | stop the video that is playing |
| esc, `Q`, backspace | close the card (a click does too) |

### The Headline: a story as a window

| Key | Does |
| --- | --- |
| `j` `k`, ↓ ↑, space, PgDn PgUp | read on / back; one up from the top brings the photo back |
| `G` End, Home | the end, the top |
| `n` `N`, → ← | the next / previous story of the game (a click on one beside the story goes there) |
| enter | play the story's video; with none, close |
| `o` | open the story on espn.com |
| `X` | stop the video that is playing |
| esc, `Q`, backspace | close it (a click beside the window too) |

### Game Stats tab before a game: The Weigh-In

| Key | Does |
| --- | --- |
| `j` `k` | the next / previous number, and who is the league's best in it |
| `h` `l` | another game of the day |
| enter | that number of every team, on Stats |
| `Z` | the Game Center |

### Game Stats tab: the Tale of the Tape

| Key | Does |
| --- | --- |
| PgDn, `j` | on to Out of 99, then to the boxes with what is on neither |
| PgUp, `k` | from the top of a box there, back to Out of 99 (Home from anywhere); from there PgUp goes back to the tape |
| click | a player: his card in the Boxscore |

### Game Stats tab: Out of 99

| Key | Does |
| --- | --- |
| `h` `l`, ← → | the other team, or the player beside the picked one |
| `j` `k`, ↓ ↑ | the next / previous player or number; the last line says the team's place in it |
| enter | a player's game, in the Boxscore |
| PgDn, PgUp | on to the rest of the numbers; back to the tape (esc too) |
| `Z` | the Game Center |

### Boxscore tab: The Lineups and The Scorebook

| Key | Does |
| --- | --- |
| `Y` | the other style, for every league (a click on its name too) |
| `j` `k` | pick the next / previous player, shown in full |
| enter | his card, in the tables behind the style (leagues with cards, below) |
| `W` | open his page in the browser |
| esc | let go of him |
| PgDn, `J` | on to the Player Poster, then to the tables |
| PgUp, `K` | from the top of the tables, back to the style (Home from anywhere) |
| click | pick a player; click him again for his card |

### Boxscore tab: Player Poster

| Key | Does |
| --- | --- |
| `h` `l` | the next / previous player of the team |
| tab | the other team's best |
| `j` `k` | another number: its place in the league, and the season game by game |
| enter | the whole season, game by game |
| `W` | the player's page in the browser |
| click | a number: pick it |
| PgDn, PgUp | on to the tables; back to the style (esc too) |

### Boxscore tab before a game: Starting Lineups

| Key | Does |
| --- | --- |
| `h` `j` `k` `l` | the player beside, under or over the picked one |
| enter | the picked player's season |
| `g` | football: the other team's offence on the field |
| `Z` | the Game Center |

### Boxscore tab: the tables and a player's card (NHL, AHL, CHKY, NBA, WNBA, CBB, WCBB, NFL, CFB, MLB, MLS, NWSL, EPL)

| Key | Does |
| --- | --- |
| `j` `k` | pick a player: his card along the bottom |
| enter | a bigger card (in basketball with room for his shots); again, smaller |
| `W` | open his page (ESPN, theahl.com, College Hockey News) in the browser |
| esc | let go of him (the three stars or the top performers come back) |
| `J` `K`, PgDn PgUp | scroll the box score |
| click | pick a player; click him again for a bigger card |

### Plays tab: The Film Room, The Timeline and The Notebook

| Key | Does |
| --- | --- |
| `Y` | the tab's style, for every league (a click on its name over the tab too) |
| `j` `k`, ↓ ↑ | the next / previous play |
| `.` `,`, `J` `K` | the next / previous play that scored |
| `n` `N` | the next / previous play with a clip |
| Home, End | the first / the last play |
| enter | play its clip (again, to stop); for a score without one, look on YouTube |
| `M` | the whole game's highlights, in their card |
| esc | let go of the play: back to the one that mattered most, or to the newest while the game is on |
| PgDn | the plain lists (basketball: `V` goes to the shot chart there, `s` to the scoring plays) |
| PgUp, `K` | from the top of the plain lists, back to the style (Home or esc from anywhere) |
| click, wheel | a click picks a play, a second one plays its clip; the wheel goes through the plays |

### Plays tab: The Drive Chart

| Key | Does |
| --- | --- |
| `j` `k` | the next / previous drive (basketball: run; hockey, soccer: five minutes; baseball: half inning) |
| enter | its plays, one by one; enter again, the rows |
| `,` `.` | the previous / next score |
| `[` `]` | another game of the day |
| `v` | the clip of the picked score |
| `m` | the game's highlights |
| `/` | find a player |
| PgDn, esc | on to the plain lists; back to the style (PgUp too) |

### Plays tab: the plain lists

| Key | Does |
| --- | --- |
| `j` `k` | pick a scoring play (hockey: its goal card fills the bottom; football: its drive, play by play on the field) |
| enter | play its clip (again, to stop) |
| `n` `N` | next / previous play that has a clip |
| esc | hockey and football: let go of the score |
| `M` | pick the whole game's highlights at the foot of the scoring summary (j k run on to them too); enter, or a second click, plays them in their card |
| `X` | stop the clip that is playing (on any tab but Favorites, where X takes a team off) |
| `J` `K` | scroll the screen |
| `,` `.` | baseball: step back / forward through the at-bats |
| `V` | basketball: the shot chart for both teams, the away team only, the home team only |
| `s` | basketball: the scoring plays as the whole left side, or hidden again |

In the highlights card:

| Key | Does |
| --- | --- |
| space, enter | pause / play on; at the end, play them again |
| ← →, `h` `l` | back / on ten seconds |
| `R` | from the start |
| `n` `N` | the other video, where there are two (MLB: the recap, the condensed game) |
| esc, `Q`, `X`, backspace | close (a click outside the card too; a click inside it pauses) |

### Game Center (Z)

| Key | Does |
| --- | --- |
| `j` `k`, `h` `l` | the day's next / previous game (the arrows and the mouse wheel too); in the Event Center, the next / previous event |
| enter | its box score (its scouting report before the start); in the Event Center, every round's results |
| `R` | refresh now |
| `X` | stop a clip that is playing |
| `Y` | the Game Center style, for every sport and league: Under the Lights, Broadcast or Square cards, each drawn behind the picker as the cursor moves to it (enter keeps it, esc puts the one before back) |
| `?` `I` | help (The Keyboard, or the key list), the Info pop-up (over the Game Center) |
| esc, `Q`, `Z` | close |

### Standings tab

| Key | Does |
| --- | --- |
| `j` `k`, enter | pick a team; enter opens its team page |
| `[` `]` | the previous / next conference or division on its own (Home Field), round to the whole league; the NWSL and the Premier League: their whole table; on the tables: the next one's table |
| `c` | the list of them (a click on the conference's name over Home Field too) |
| `h` `l` | the Cut Line: the team across from it in the list beside; Home Field: as `[` `]`; the tables: college's previous / next conference |
| `/` | on Home Field: find a team and pick it, in its own conference where it is in another; elsewhere: only the teams that match |
| PgDn, PgUp | from the Cut Line on to The Whole League (racing: The Finishing Order), then to the tables, and back (esc too); from Home Field on to the tables |
| esc | on Home Field: the whole league |
| `m` | MLS, NWSL, Premier League: the picked club's Roster |
| `J` `K` | scroll the tables: the league's own panes (Hot and cold, the pace, the poll ...) sit under them (over them in college) |

### Standings tab: The Whole League

| Key | Does |
| --- | --- |
| `h` `j` `k` `l`, ← → ↑ ↓ | the team beside, under or over the picked one |
| enter | its division or conference on its own, as Home Field |
| `T` | its team page (esc there comes back) |
| `s` | the teams in another order |
| `/` | find a team or a conference |
| PgDn, PgUp | on to every column of the tables; back to the Cut Line |

### A team's page

| Key | Does |
| --- | --- |
| `Y` | Full House / On Deck, in every league (a click on the style's name over the page too) |
| `h` `l`, `j` `k`, ← → | the game before / after; On Deck: the card (the mouse wheel too) |
| ↑ ↓ | the same; where Full House has the season in two rows, the game above / below |
| `J` `K`, PgDn PgUp | ten on / back; Home End, the first / last |
| `T` | back to the next game (On Deck: to the card the deck opens on) |
| enter | open what is picked: a game's scouting report, or its box score; On Deck also a month's games, a rival's page, a player on the Roster, a number on the Stats tab |
| `Z` | put the game in the Game Center |
| `1` - `5`, tab, shift-tab | On Deck: the deck (a click on its name too) |
| `M` | the team's Roster (a click on ROSTER at the top left too) |
| `V` | the plain page of a small window: the games / the season at a glance (j k scroll it) |
| esc, backspace | back to where the page was opened: the standings, the rankings, Favorites, another team's page or the Stats table (a click on its name at the top left too) |

### A team's roster (M on its page)

| Key | Does |
| --- | --- |
| `Y` | The Locker Room / The Depth Chart, in every league (a click on the switch at the top right too) |
| ← → ↑ ↓, `h` `l` | the player on that side; on the player card of football ↑ ↓ the next position |
| `j` `k` | the next / previous player |
| `g` `G`, Home End | the first / last player |
| tab, shift-tab | The Locker Room: the next / previous group (centers, wingers ...); The Depth Chart: the next / previous unit (the defense, the power play ...; a click on its tab too); the player card: the next / previous position or part of the team |
| enter, space, `J`, PgDn | the player card, and on it, or in soccer at once, the whole card beside a list of the players |
| `W` | the player's page (ESPN's, the AHL's, MiLB's or College Hockey News's) in your browser |
| `R` | ask for the roster, who starts and the cards again |
| esc, `M`, `Q`, backspace | back to the team's page (from the player card esc, backspace and PgUp go back to the style) |

On the player card `j` `k`, the wheel, a click on a player (in football on a position too) and the BACK and NEXT at the top right go through the team, `Y` turns to the other style.

On the whole card, which is all there is in a small window and in a terminal without pictures:

| Key | Does |
| --- | --- |
| `j` `k`, `g` `G`, tab | pick another player, the first / last, the next group |
| `J` `K`, PgDn PgUp, space | scroll the card when a small terminal cannot hold it all |
| esc, backspace, PgUp at the card's top | back to the style |

### Stats tab: The Stat Board, The Card Set and Team Select

| Key | Does |
| --- | --- |
| `Y` | the tab's style, for every league (a click on its name over the tab too) |
| ↑ ↓, `j` `k` | The Stat Board: the stat before / after (`J` `K`, five on); The Card Set: the card above / below; Team Select: the team above / below on the grid |
| ← → | the team, the card (a driver or golfer) before / after; Home End, the first / last |
| enter | The Card Set: turn the card over, and back; elsewhere the picked team's players, or the driver's or golfer's season on Standings |
| PgDn PgUp | The Stat Board: the next stats and the ones before, where the window has not room for all; elsewhere Every Number, the page the other two share, and back (esc too) |
| `s` | pick The Stat Board's stat, or Every Number's order, from a list |
| `S` | the next stat, or the next one to sort by |
| `g` | The Card Set: the next sheet of cards |
| `V` | The Stat Board: each team's place in the league instead of its number, and back, where a column has no room for both; Team Select: a second team beside the first (← → change it); again, one alone |
| `x` | the two side by side the other way round |
| `[` `]`, `c` | one conference or division, as in the table; in the Minor Leagues the level; `c` in NASCAR the series |
| `/` | find a team, driver or golfer, on The Stat Board a stat too (`yac`, `sacks`, `era`); in The Card Set a player among the leaders |
| `f` | star or unstar the picked driver or golfer |

### Stats tab: the table, and a team's players

| Key | Does |
| --- | --- |
| `j` `k`, enter | pick a team; enter shows its players |
| `g` (the table) | the next stat group (Offense, Defense, Special teams, Batting, Pitching, Fielding ...), as many as fit, then all of them |
| `[` `]` (the table) | one conference or division at a time: the previous / next, back round to All teams |
| `c` | pick the conference or division from the full list |
| `s` | pick the sort column from a list (best is always first, so for points allowed or ERA the lowest is #1), or the order: by league and division (the pros' default), by conference, best first across the league (college's default) or A-Z; its "Only one conference" entry opens the c list |
| `S` | sort by the next column (in the s list too) |
| `/` | find a team by name |
| `g` (a team) | its season totals, its last game, its team page |
| `[` `]` (a team) | the previous / next team |
| esc, enter, backspace (a team) | back to the table |

### Stats tab: The Player Board

| Key | Does |
| --- | --- |
| `h` `j` `k` `l`, ← → ↑ ↓ | the square beside, under or over the picked one: a player's number |
| `s` | the players in the order of the picked row |
| enter | the player's card, on the Roster |
| `g` | the team's last game |
| `[` `]` | the previous / next team |
| `T` | the team's page |
| PgDn | the plain tables, with every number |
| esc | back to the league |

### Playoffs tab

| Key | Does |
| --- | --- |
| `j` `k` | Center Stage: the next / previous series, game or club; `Home` back to the first |
| `h` `l` | the one across from it, or in the round beside; at the Olympics the Games before / after |
| enter | its game: the one on now or the next one's report, else the last one's box score; a Premier League club's season |
| `Z` | the same game in the Game Center; esc comes back |
| PgDn, PgUp | from Center Stage on to The Gauntlet, then to the lists, and back (esc too) |
| `j` `k`, `J` `K` | the lists: scroll them, or the lit one of two side by side |

### Playoffs tab: The Gauntlet

| Key | Does |
| --- | --- |
| `h` `l`, ← → | the team before / after, along the foot |
| `j` `k` | along the rounds, where not all of them fit |
| `[` `]` | the next conference, league, division or region |
| enter | the picked team's page (esc there comes back) |
| `o` | everybody's title odds |
| `Z` | the team's game or series, in the Game Center |
| click | a team: its road |
| PgDn, PgUp | on to the lists; back to Center Stage (esc too) |

### Betting tab

| Key | Does |
| --- | --- |
| `j` `k` / `J` `K` | in a style: pick a game / scroll its detail; on the day's results, scroll them |
| `Y` | the Betting style, for every sport and league: Ledger, Face-off, Bet slips, Stadium board or Report; with pictures also The Card (over the results Three for Three), which stands in front of them |
| space | the Ledger and the Face-off: roll THE SLATE up into one line, so the game's cards have the screen, and back down (a click on its ▼ or ▲ too) |
| `V` | the day's (or week's) results, graded on the first bet sportst named on each game and against the closing line; again, the games to come |
| `B` | lines from: top-3 average, best price (books and exchanges), one book |
| `s` | best bets first (ranked) or start-time order |
| `M` | value picks only |
| enter | in a style: the game's scouting report |
| `$` | Ask Kim: the week's three best bets |
| `U` | jump to the next game on upset watch |
| `o` | college football and men's and women's college basketball: each team's chance to win the national championship: Title Shot (below), or without pictures the list (`j` `k` scroll it, any other key closes it) |

In Ask Kim: enter skips the talking and then closes, `j` `k` scroll the bubble, `R` asks again (everything fetched fresh), and esc, `Q` or `$` close.

### Betting tab: The Card

| Key | Does |
| --- | --- |
| `h` `j` `k` `l`, ← → ↑ ↓ | the ticket beside, under or over the picked one |
| `J` `K` | the next / previous page of tickets |
| enter, PgDn | every number of the picked game, in the style; PgUp or esc there comes back |
| `M` | the games with a bet alone; every game again |
| `s` | the best bets first; in the order they start |
| `V` | the results |
| `[` `]` | the week, or the day, before / after |

### Betting tab: Three for Three, the results

| Key | Does |
| --- | --- |
| `h` `j` `k` `l`, ← → ↑ ↓ | the card beside, under or over the picked one |
| `J` `K` | the next / previous page of cards |
| enter | the game's box score (`Z`: the Game Center) |
| `V` | the games to come |
| `[` `]` | the week, or the day, before / after |
| PgDn, PgUp | every final, in the style; back (esc too) |

### Betting tab: Title Shot (college football and basketball)

| Key | Does |
| --- | --- |
| `o` | open it; `o` again, `Q`, esc or a click beside it closes it |
| `h` `l`, ← → | the next / previous team |
| `j` `k` | on to every other team with a chance, and back |
| `[` `]` | whose odds: both, Kalshi's alone, the book's alone |
| enter | the picked team's page (esc there comes back) |
| PgDn | the list |

### Rankings tab (college)

| Key | Does |
| --- | --- |
| `j` `k`, → ← | Five by Five: the next / previous team |
| ↓ ↑ | the card below / above it |
| `h` `l` | the previous / next poll |
| enter | the team's page; esc comes back |
| PgDn, PgUp | from Five by Five on to the lists, and back (esc too) |
| `j` `k` | the lists: scroll |

### Rankings tab: Every Ballot

| Key | Does |
| --- | --- |
| `j` `k` | the next / previous school |
| `h` `l` | the poll beside |
| `[` `]` | a week back / on |
| enter | the school's team page |
| `/` | find a school |
| PgDn, PgUp | on to the lists; back to Five by Five |

### Hockey: The Rink (NHL, AHL, college hockey)

| Key | Does |
| --- | --- |
| `T` on the Overview | Home Ice, the league alone; again, or esc: every league |
| `h` `j` `k` `l`, ← ↓ ↑ → | the game, player or team beside, under or over the picked one (Home Ice, Three Stars, The Blue Line, Line Change; on The Puck Line `j` `k` the next / previous game); a click picks it too, a second click opens it |
| enter | Home Ice, space too: the game (one being played in the Game Center, one to come on Scouting, a final on Game Stats); Three Stars: the player's card; Light the Lamp: the goal's clip; The Blue Line: the team's page; The Puck Line: every number of the game in the Betting style; Rinkside: the box score (the scouting report before the start); Line Change: the player card |
| `h` `l`, `j` `k` | Light the Lamp: the goal before / after; `n` `N` the next / previous one with a clip, `m` the game's highlights, `x` stops a clip, esc goes back to the goal that counted most (in a live game the newest) |
| click | Intermission: on a goal, how it was scored (Plays) |
| `h` `l`, ← → | Morning Skate, Intermission, The Puck Line: the day before / after |
| `s` `m` `v` | The Puck Line: the best bets first, the bets alone, the results |
| tab, shift-tab | Line Change: the next / previous line, pair or group |
| `W` | Three Stars, Line Change: the player's page in the browser |
| `Z` | Rinkside, and back; in it `j` `k`, `h` `l` go to the day's other games |
| PgDn, PgUp | the plain page behind a screen, and back |
| `Y` | the styles that every sport has |

### The NFL's and college football's own screens

| Key | Does |
| --- | --- |
| `j` `k` | the next / previous game, player, number, play or team |
| `h` `l` | Kickoff: the week before / after · Strength on Strength: the other key players · Game Ball: the other team · The Breakdown: the best players · Play Call: another drive · Title Chase: the division beside · Front Runners: another poll · First String: the player beside |
| arrows | what is beside, over or under the picked one on the page |
| `J` `K` | Kickoff: a page of games on / back · Title Chase: the other conferences |
| `,` `.` | Play Call: the score before / after |
| `[` `]` | Front Runners: a week back / on |
| `V` `N` `M` | Play Call: the play's clip, where there is one · the next play that has one (Shift+N the one before) · the game's highlights |
| `W` | Game Ball, First String: the player's page in the browser |
| `C` `/` | Title Chase: one division or conference alone · find a team |
| `2` to `5` | Under Center: the game's Scouting, Boxscore, Game Stats or Plays |
| `T` | Overview: Game Week, and every league again · Under Center before a game: the other team with the ball |
| tab | First String: offense, defense, special teams |
| enter, a second click | what is picked in full: a game's Scouting, Game Center or Boxscore, a player's card, a team's page; on The Breakdown the picked number for every team, on the Stats tab |
| PgDn, PgUp | the plain page, and back |

### Basketball's tabs: Hardwood (NBA, WNBA, CBB, WCBB)

The keys that it does not share with every tab; on all of its pages `j` `k` (or ↓ ↑) pick the next / previous game, player, play, team or number, `J` `K` go five on, a click picks too, and enter or a second click opens what is picked.

| Tab | Key | Does |
| --- | --- | --- |
| Overview (T) | tab, shift-tab | the tiles along the foot (from the last one on to the next tab) |
| | `h` `l` | the day before / after that has games; esc back to today |
| | `M` | the home team's Roster |
| | `T` | every league |
| Scoreboard | `h` `l` | the day before / after |
| Scouting | tab, ← → | the other team's player |
| | `n` | the foot's first panel: the matchup, the keys to the game, the news (a click reads a story) |
| | `M` | the Roster of the picked player's team |
| Boxscore | tab, ← → | the other team's player |
| | `s` | as they started, by the points, the grade or the minutes; a click on a heading sorts by any of them |
| | enter | every number of the picked player's game |
| | `M` | the player card |
| Game Stats | enter | who did it: the Boxscore, sorted by the picked number |
| Plays | `f` | the plays that scored alone, and all of them again |
| | `[` `]` | the quarter (the half) before / after |
| | `V`, `n` `N` | the play's clip · the next / previous play with one |
| | `M` | the game's highlights |
| | enter | the player in the Boxscore |
| Scouting to Plays | `h` `l` | the game before / after |
| Game Center | arrows | one of the ten players; enter the player in the Boxscore |
| | `V` | the newest clip, after the final the game's highlights |
| Standings | `h` `l` | the other conference (in college the next ones too) |
| | `v` | the NBA by division, the WNBA by conference; in college the whole list of conferences |
| | `s` | as they stand, by the rating, the run or the margin; a click on a heading sorts by any of them |
| | `M` | the Roster |
| Roster | arrows | the player on that side; tab the five or the bench |
| | `s` | the bench by rating, points, rebounds, assists or number |
| | `h` `l` | the next / previous team in the standings |
| | enter, `W` | the player card · the player's page in your browser |
| Stats | `h` `l` | the next / previous team at the picked number |
| | `v` | the places in the numbers' stead |
| | `[` `]` | a conference (college) |
| Playoffs | `h` `l` | the round; once the season is over the games of the picked series |
| | `[` `]` | an earlier season, and back |
| | `o` | the title odds |
| Betting | `h` `l` | the day before / after |
| | `s` | best bets first, or in the order they start |
| | `M`, `V` | the bets alone · the results, and back |
| Rankings | arrows | the school on that side |
| | `h` `l` | the next / previous poll |
| | `M` | the Roster |

### Baseball's tabs: Ballpark (MLB, the Minors, college baseball, college softball)

The keys that it does not share with every tab; on its pages the arrows or `h` `j` `k` `l` pick what is beside, under or over, a click picks too, and enter or a second click opens what is picked.

| Tab | Key | Does |
| --- | --- | --- |
| Overview (T) | enter | the game: in the Game Center, on Scouting before it starts, on Game Stats once it is over; `Z` the Game Center at any time |
| | esc | back to the big game; then, as `T`, every league |
| Scoreboard | `j` `k` | the next / previous game; ↓ ↑ the one under / over it |
| | `J` `K` | a page of games on / back |
| Scoreboard, Scouting, Game Stats, Betting | `h` `l` | the day before / after |
| Boxscore | `W` | the player's page in the browser (MLB) |
| Game Stats | enter | a player's whole game (Boxscore), or the play in full (Plays) |
| Plays | `J` `K`, `.` `,` | the next / previous play that brought a run in |
| | `g` `G` | the first / the last play; esc the newest |
| | `s` | the plays with runs alone, and every at-bat again |
| | `V`, enter | the play's clip; `n` `N` the next / previous play that has one, `M` the game's highlights |
| Standings | `v` | everybody in one list, and back |
| | `c` | one division, conference or level |
| Playoffs | `j` `k` | the next / previous series; the arrows go across the bracket, in the Minors `c` to the next level |
| Rankings | `c` | the next conference alone, the other schools pale |
| Betting | `J` `K` | a page of games on / back |
| | `s` `m` `v` | the best bets first, or as they start · the bets alone · how sportst's calls have done |
| | enter | every number of the game, in the Betting style |
| A team's page | `h` `l` | the game before / after; `T` the next one to play |
| Roster | tab | the nine, the rotation, the bullpen, the bench |
| | PgDn, `J` | every player |

### F1, NASCAR, golf and tennis

| Key | Does |
| --- | --- |
| `1` ... `7` | their tabs: F1 and NASCAR Race, Schedule, Results, Standings, Stats, Betting; golf Leaderboard, Scorecard, Schedule, Standings, Stats, Betting; tennis Matches, Draw, Schedule, Rankings, Betting |
| `j` `k`, PgDn PgUp, Home End | pick a session, race, player or match; past the last one, scroll on to what is under the list (the Race tab's circuit or track) |
| PgDn, PgUp | Standings and Rankings: from the Cut Line on to the whole table, and back (esc too) |
| `J` `K` | scroll the picked row's detail beside the list |
| enter | on a Schedule, a round's results, a tournament's leaderboard or draw (golf's and tennis's under 118 columns: the tournament, then on enter again its leaderboard or draw); on golf's Leaderboard, the player's scorecard; elsewhere on a narrow screen, the picked row's detail |
| esc, backspace | back from the detail, or to this week's leaderboard or draw |
| `f` | star or unstar the picked driver or player |
| `m` | golf's Schedule: the picked tournament's course in a pop-up, drawn large; F1's and NASCAR's Schedule: the picked race's circuit or track in a pop-up, large; F1's and NASCAR's Standings: the picked driver's car in a pop-up, large (on F1's constructors' table the picked team's); in each `j` or `]` the next, `k` or `[` the one before, any other key closes it |
| `c` | NASCAR: the Cup, O'Reilly Auto Parts and Truck Series in turn; tennis: the ATP or the WTA |
| `g` | Standings: F1's drivers or constructors; NASCAR's drivers, owners or manufacturers |
| `Y` | Stats: its style; its keys are the Stats tab's (above) |
| `s` `S` | Stats: the number, or the next one; in the table, sort by the next / the previous column |
| `[` `]` | F1's and NASCAR's Schedule: the season before / after; golf's Scorecard: the player before / after on the leaderboard; tennis's Draw: the week's other tournaments |
| `h` `l`, ← → | tennis's Draw: the earlier / later rounds; NASCAR's and golf's Standings: over to the list beside |
| `t`, `C` | back to what is on now (this weekend, this week; on a racing Schedule the next race, and from there its Race tab) · the Schedule |
| `/` | find a driver or player on the screen |
| `Y` | golf and tennis: the style: The Contenders, The Old Club, The Grounds or The Lists, and on golf's Standings and tennis's Rankings the Cut Line, on golf's Stats The Stat Board, The Card Set and Team Select, for that tab alone (a click on its name over the tab too) |

In a style of golf's or tennis's:

| Key | Does |
| --- | --- |
| `j` `k`, `h` `l`, arrows | pick another golfer, player, match or tournament (a click or the wheel too); on Schedule, Matches and Draw the arrows go by where things are |
| enter | a golfer's scorecard from the Leaderboard; a tournament's leaderboard or draw from the Schedule; elsewhere the picked one in full, in the lists (a second click too) |
| PgDn, `J` | on to the tab's lists |
| PgUp, esc | back from them |
| `[` `]` | Schedule: the season before / after; Matches: the day before / after; elsewhere the pick |
| `n` `N` | Matches and Draw: the week's other tournaments; Betting: the next / previous market |
| `s` `S`, `h` `l` | Stats: another number; Scorecard (`h` `l`): another round |

On F1's and NASCAR's Race in one of its styles (section 6):

| Key | Does |
| --- | --- |
| `Y` | the style: Victory Lane, Trackside or The Lap Chart (a click on its name over the tab too) |
| `[` `]` | the session before / after, or a click on one (`h` `l` and ← → too, where no race can be played back) |
| `j` `k`, ↓ ↑ | the next / previous driver, or a click on one; `J` `K` five at a time, Home End the first and the last |
| PgDn, PgUp | every table of the weekend · back to the style |
| enter | the driver's season on Standings (a click on the picked driver too) |
| `f` `/` | star the driver · find one by name, number or team |
| `t` | back to what is on now |
| esc, backspace | let go of the driver |

Trackside plays back a race that is over:

| Key | Does |
| --- | --- |
| space | play the race, or pause it |
| `h` `l`, ← → | a lap back / on, or a click on the tape along the foot |
| `,` `.` | the lap before / after that made the race, or a click on one |
| `-` `+` | slower / faster |
| esc, backspace | the finish |

On F1's and NASCAR's Schedule in one of its styles (section 6):

| Key | Does |
| --- | --- |
| `Y` | the style: The Neon Wall, The World Tour or The Race Program (a click on its name over the tab too) |
| `h` `l`, ← → | the race before / after, or a click on one; Home End the first and the last |
| `j` `k`, ↓ ↑ | The Neon Wall: a row down / up; the other two: as `l` and `h` |
| PgDn, PgUp | the second page: the story, the last race there and everybody who has won it · back to the style |
| `[` `]` | the season before / after, or a click on its year |
| `m` | the track's map, large |
| enter | the race's results, once it is run (a click on the picked race too) |
| `c` | NASCAR's next series, or a click on its name |
| `/` | find a race by its name, town, track, country or winner |
| `t` | back to the next race; from there, the Race tab |
| esc, backspace | from the second page, back to the style; else the next race |

On F1's and NASCAR's Results in one of its styles (section 6):

| Key | Does |
| --- | --- |
| `Y` | the style: Photo Finish, The Big Board or The Pylon (a click on its name over the tab too) |
| `h` `l`, ← → | the race before / after, or a click on its tile |
| `j` `k`, ↓ ↑ | the next / previous driver, or a click on one; `J` `K` five at a time, Home End the first and the last |
| PgDn | the second page, every number of the race; there `J` `K` and PgDn PgUp scroll, and PgUp from the top goes back |
| `s` | The Big Board: the rows in championship order, or as the drivers finished |
| enter | the driver's season on Standings (a click on the picked driver too) |
| `f` `/` | star the driver · find one by name, number or team |
| `t` | back to the newest race; from there, the Race tab |
| esc, backspace | let go of the driver; from the second page, back to the style |

### F1 and NASCAR: The Finishing Order, The Paddock and The Contenders

| Key | Does |
| --- | --- |
| `j` `k` | the next / previous driver (The Paddock: team, or owner) |
| enter | the driver's page (The Paddock: the team's season) |
| `[` `]` | The Finishing Order on Race: another race |
| `g` | on Race: the weekend's other sessions; on Standings: the next table (drivers, F1's constructors, NASCAR's owners and makes) |
| `m` | the car, large |
| `c` | NASCAR: the series |
| `h` `l` | The Contenders: along the row; `j` `k` there: another market |
| `F`, `/` | star the picked driver; find one |
| PgDn, PgUp | on to the plain list, table or prices; back |

### Golf: Hole by Hole

| Key | Does |
| --- | --- |
| `j` `k` | the next / previous golfer |
| `h` `l` | the round before / after, and the whole week (on the card: the golfer) |
| enter | the golfer's card: the week, a line a round |
| `[` `]` | another tournament |
| `M` | the course, large |
| `F`, `/` | star the picked golfer; find one |
| `T` | back to now |
| PgDn, PgUp | on to the plain list; back to the style |

### Tennis: Every Court

| Key | Does |
| --- | --- |
| `h` `j` `k` `l` | the match (on the Schedule, the tournament) beside, under or over the picked one |
| `[` `]` | the round before / after (the Draw: the part of it; the Schedule: the season) |
| enter | the picked player; on the Schedule, the tournament's matches |
| `D` | the tournament's draw |
| `n` | another tournament |
| `c` | ATP or WTA |
| `F`, `/` | star the picked player; find one |
| `T` | back to now |
| PgDn, PgUp | on to the plain list; back to the style |

### WWE and AEW

| Key | Does |
| --- | --- |
| `1` ... `9` | their tabs: Match Card, Face to Face, Match Report, Show Report, Run Sheet, Champions, Leaders, The Road, Odds |
| `#` | the Rankings |
| `H`, then `T` | Showtime: the league alone on the Overview |
| `j` `k`, arrows | the next / previous match, show, wrestler, title or reign (the arrows go by where things are); a click picks one too, a second click opens it |
| `h` `l`, `[` `]` | the show before / after, the same one on tabs 2 to 5; on Leaders other numbers, on The Road another big night, in the Lineage another title, in the Spotlight the next wrestler |
| enter | the picked one in full: a show's card, a match's report (Face to Face until it has been on), a title's Lineage, a wrestler's Spotlight; on the Run Sheet the clip (at Ringside a click on a clip plays it) |
| `Z` | Ringside, and back |
| `M` | Pick Your Corner, and back; in it space goes to the other corner and `c` turns the filter |
| `t` | back to the show that is on or next |
| `f`, `/` | star the picked wrestler · find one |
| esc | back |
| PgDn, PgUp | the plain list behind a page, and back |

### The Olympics: Medal Night

| Key | Does |
| --- | --- |
| `h` `j` `k` `l`, ← → ↑ ↓ | the event, medalist or team beside, under or over the picked one |
| enter | Events: the picked event's result; Results: every round of it; Medalists: the event; Medals: who won them |
| `Z` | the podium alone (the Event Center) |
| `g` | Medals: the picked sport's medals alone, and every sport's again |
| `E` | another sport, on The League Wall |
| `[` `]` | other Games |
| `/` | find a name |
| PgDn | the list |

### Favorites tab

| Key | Does |
| --- | --- |
| `h` `j` `k` `l`, arrows | The Rafters: pick a banner; Home and End (or `G`) the first and the last |
| enter, space | its team's page, and esc comes back; for a driver, a player or a nation, the standings, rankings or medals |
| `Z` | its game in the Game Center: the one on now, today's or the next; for a driver, a player or a nation, the race, the tournament, the matches or the events |
| `X`, `F` | take it off |
| `U` | put back the one you took off last |
| `<` `>` | hang it a place before or after |
| PgDn, `J` | the teams to add, a conference or level a page; PgUp, `K` back up, and from the first page to yours |
| `/` | find a team, a driver, a player or a nation in every league (type chie, get the Chiefs); esc lets the search go |
| `[` `]` | the page before / after, of your banners or of those to add |
| | **on the teams to add:** |
| enter, space, `F` | star the one picked, or take it off |
| `L` | the next league |
| `c` | the league's pages in a list, to go straight to one |
| esc | back to yours |
| | **on the list (a small window, or no pictures):** |
| `j` `k` | move through the conferences and teams |
| enter, space | a conference: open or shut it; a team: star or unstar it |
| `l` / `h` | open the conference under the cursor / shut the one you are in |
| `/`, `X` | search the list / clear the search |
| `L` | switch which league you are picking for |

### Settings tab

In the Control Room:

| Key | Does |
| --- | --- |
| `j` `k`, ↓ ↑ | the next / previous control (`g` `G`, Home End: the first / last) |
| `J` `K`, PgDn PgUp | the next / previous panel |
| `h` `l`, ← → | turn it: the previous / next choice, a step down / up |
| enter, space | take what PREVIEW has; list the choices of a display (Colours, Logo art, Meters, Font, Lines from ...), type a dial's number, put a fader to 0 and back, open a part of the rack; a button on THE MASTER: do it |
| `R` | as it came (capital R only) |
| `/`, `n` `N` | find a control / the next, previous one found; esc ends it |
| `T` | see the picked CRT effect now; on CRT mode, the tube switching on |
| `c` | the CRT effects card |

In the titles and cards:

| Key | Does |
| --- | --- |
| `j` `k` | pick a title: a group of settings or a part of About sportst |
| `h` `l`, ← → | over to About sportst / back to the settings |
| enter, space | open the title's card |

In a group's card:

| Key | Does |
| --- | --- |
| `j` `k` | pick a setting |
| enter, space | change it: switch it, list the choices, or type a value (an action: do it; CRT effects: open its card) |
| `h` `l`, ← → | step a value down / up, or the previous / next choice |
| `R` | back to its default (capital R only) |
| enter on Colour scheme | list every scheme: `j` `k` show each on the app, enter keeps it, esc (or a click outside) puts yours back, `/` filters |
| tab, shift-tab | the next / previous group |
| esc, `Q` | close the card (a click outside it too) |

In an About sportst card: `j` `k` scroll a line, `J` `K` (PgDn PgUp, space) a page, `g` `G` the top and the end, tab and shift-tab the next and previous part, esc closes.

### Settings: The Credits

| Key | Does |
| --- | --- |
| ← → ↑ ↓, `h` `j` `k` `l` | the source beside, under or over the picked one |
| `/` | find one by its name, or by a word of what sportst shows of it |
| PgDn PgUp | the next / previous group of sources |
| Home End | the first / last |
| tab, shift-tab | the next / previous part of About sportst |
| esc, `Q` | close it (a click beside it too) |

### The CRT effects card

| Key | Does |
| --- | --- |
| `j` `k`, ↑ ↓ | pick an effect (`g` `G`, Home End: the first / last) |
| `h` `l`, ← →, `-` `+` | less / more |
| `0` ... `9` | that level at once (l goes on to 10) |
| enter, space | switch the effect off, and back to its level |
| `T` | see it now: power-on again (Power-on), a row slips (Sync slips), the screen typed out again (Typewriter), the self test (POST screen), a test alert (Blinking alerts), every number flashing (Update flash), the hum bar from the top (Hum bar); on Burn-in, wipe what has burnt in |
| `h` `l` on Font | the bitmap-style fonts; enter switches Kitty to the picked one (elsewhere it copies the line that sets it) |
| `h` `l` on Font size | half a point smaller / bigger in Kitty; enter sets it at once, `R` puts back Kitty's own |
| `h` `l` on Meters | the meters' look, everywhere in sportst |
| `R` | this effect back to the standard, 5 |
| `A` | every effect back to the standard |
| `U` | undo: every level as it was when the card opened |
| esc, `Q`, backspace | close |

### The calendar (C)

| Key | Does |
| --- | --- |
| `h` `l`, ← → | a day back / forward |
| `j` `k`, ↓ ↑ | a week |
| `[` `]`, `<` `>`, `,` `.`, PgUp PgDn | the previous / next month |
| `n` `N` | the next / previous day with games |
| `F` | your teams' next game |
| `T` | today |
| enter, space | go to that day |
| esc, `C`, `Q` | close |

With pictures the calendar is a window of The League Wall, with the same keys; a click picks a day, a second one goes to it, one on the arrows beside the month's name turns the month, and one on a game along the foot opens the day on that game.

### Mouse

| Action | Does |
| --- | --- |
| click | a screen, league or game on the rail or the strip: open it; the rail's foot: the rail compact or expanded; one of the dots under your teams' cards: that page of cards; a tab: open it; a game, team, Settings title or setting: pick it; a menu item or calendar day: choose it; a row of the Television Schedule: pick its game; a tile of The Main Event: pick it (once more, or its poster: open it); a game on a Scoreboard style: pick it; a player on the Tale of the Tape: his card in the Boxscore; a team, a number or a card on the Stats styles, a team's card on Rankings, a series or a club on Center Stage: pick it; a poll's name there: show it; a team on the Standings: pick it (once more: open its page), the conference's name over Home Field: the list of them; on a team's page a game or a card: pick it (once more: open it), a deck's name: turn to it, a team of the table, a player or a number: open that team's page, the player on the Roster or the Stats tab, ROSTER: the Roster; on that a player: pick that one, a unit's tab: turn to it, the switch: the other style; a soccer club's overview beside the table: its page; a button, an arrow or a fader in the Control Room: put it on PREVIEW; a banner on the Favorites tab: pick it (a bare pole: the teams to add; a league on the ribbon: go to it); a session, a driver or a lap on a Race style, a race, a season or a series on a racing Schedule style, a race's tile or a driver on a racing Results style: go to it, pick that driver; a game under Around the Leagues, on the BottomLine or on the live wire, or the picked game's cards beside Today: open it; outside a menu, a card or a window: close it |
| click again, double-click | open what is picked, as enter would (on the Roster, the player's whole card); in the Control Room, take what PREVIEW has |
| wheel | move through the list, or scroll the pane under the pointer; the next tile of The Main Event or game on a Scoreboard style; turn the Tale of the Tape's two pages; on a racing Schedule style, the next race; on a racing Results style, the next driver, or over the season's tiles the next race; on a Race style, the next driver, or over Trackside's tape the next lap; the next game or card on a team's page; the next number, card or team on the Stats styles; from Center Stage down to the lists and back up; the next team on Home Field; the next player on a team's Roster; the next control in the Control Room, or over the dial or fader you clicked, its value; the next banner on the Favorites tab |
| shift-drag | select text while the mouse is on |

### Everything else

| Key | Does |
| --- | --- |
| `R` | refresh now |
| `A` | auto-refresh on or off (off: nothing is fetched until you press R or open something new) |
| `+` `-` | the refresh interval up or down five seconds (`=` works as +); live games refresh twice as often |
| ctrl-l | repaint, if something garbles the screen (CRT mode's glass too) |
| any key | skips CRT mode's power-on sweep and POST screen |
| `I` | Info: what every column, symbol, colour and number on the screen means, each box of it with a line to its thing while the rest of the screen goes grey; `j` `k` bring more boxes, `I` again has all of it as text, any other key closes them |
| `?` | the keys of the screen in front of you, as The Keyboard: a key says what it does there, the same key again does it, tab has the next screen's keys, `/` finds a word, `?` again the whole key list, esc closes; without pictures the key list |
| `Q` | quit; in a pop-up or the Game Center, close it |

## 17. Config

`sportst --write-config` writes `~/.config/sportst/config.json` with every key at its default. Almost everything can be changed on the Settings tab (O) instead, which saves the file for you; `I` in the Control Room, and a group's card, show each setting's config name. A config file only needs the keys you want to change; any key it does not have uses the default.

| Key | Default | Meaning |
| --- | --- | --- |
| `league` | `nfl` | which league opens first: nfl, cfb, nba, wnba, cbb, wcbb, nhl, ahl, chky, mlb, milb, cbase, csoft, mls, nwsl, epl, f1, nascar, pga, tennis, wwe, aew, owg, osg |
| `refresh_seconds` | `30` | the poll interval; live games poll twice as often (every 10 to 60 seconds) |
| `auto_refresh` | `true` | poll in the background, or only on R; while it is on, the screens beside yours are got ready ahead of their keys (section 6), and what has not been on the screen for half an hour is dropped from memory, and loads again when you go back to it |
| `rounded_borders` | `true` | curved or square box corners |
| `cfb_group` | `80` | ESPN's college football group: 80 FBS, 81 FCS, 8 SEC, 4 Big 12 |
| `favorites` | | the per-league lists (one per league, milb, wnba, wcbb and csoft too; drivers, players and wrestlers under f1, nascar, pga, tennis, wwe and aew), managed on the Favorites tab |
| `favorites_order` | `[]` | the order their banners hang in on the Favorites tab, once you move one with < or > |
| `olympic_events` | `{}` | the sport each Olympics opens on, saved when you pick one with E |
| `layout` | `clubhouse` | clubhouse (the rail, labels and hairlines) or classic (the tab bar and boxes) |
| `rail` | `compact` | the rail's width: compact (14 columns) or expanded (28) |
| `rail_leagues` | `season` | the leagues on the rail: season (the leagues in season, any with a game today and the one on screen) or all |
| `logo_turns` | `true` | picking another league turns the rail's wordmark into its name for three seconds, by one of five turns at random; false keeps it still |
| `today_bands` | `true` | faint bands behind the Overview's Today list in the colour scheme's two colours, turning over wherever the league changes; false removes them |
| `color_scheme` | `clubhouse` | clubhouse, espn, abc, cbs, nbc, or a team theme: bears, browns, lions, jaguars, raiders, chargers, rams, dolphins, vikings, patriots, steelers, titans, commanders, hornets, bulls, nuggets, heat, bucks, thunder, suns, ducks, sabres, blackhawks, avalanche, wild, sharks, kraken, goldenknights or padres (section 14) |
| `team_colors` | `true` | false turns team colouring off |
| `color_floor` | `0.62` | the legibility floor for dark team colours |
| `team_color_overrides` | `{}` | pin any team to any hex, per league |
| `background` | `#0B0D11` | the app background (the Clubhouse's ink); terminal shows your own through |
| `court_lines` | `braille` | braille or dots, for the shot chart's court lines |
| `team_logos` | `badges` | badges, drawn (the logo, in blocks) or off; off also hides a college football game's corner on the Scoreboard |
| `logo_art` | `blocks` | how a drawn logo is built: blocks (sextants), octants, quadrants, halfblocks or ascii; off hides every logo and badge. The meters follow it |
| `meter_style` | `hairline` | how every meter is drawn: hairline, led, dots, bricks, raised, solid or shade |
| `pictures` | `auto` | real pictures in a terminal that shows them: auto (Kitty, Ghostty, WezTerm), images or text |
| `crt` | `true` | CRT mode, an old phosphor screen; false turns it off |
| `crt_phosphor` | `colour` | green, amber, white or colour |
| `crt_levels` | (below) | each CRT effect from 0 (off) to 10 |
| `crt_font` | `own` | the bitmap-style font picked on the CRT effects card: vt323, glasstty, ibm3270, px437, terminus or own (the font size lives in kitty.conf, not here) |
| `mlb_statcast` | `true` | use MLB's own feed for spin, exit velocity and the per-batter zone |
| `extra_stat_sources` | `true` | fill the Stats and Scouting tabs from the NHL, MLB, AHL and NCAA stats services as well as ESPN; false uses ESPN alone (no college baseball stats then) |
| `scouting_news` | `4` | headlines per team on Scouting; 0 hides the news |
| `scoreboard_style` | `square` | how the Scoreboard shows its games, in every league (section 6): `square` (Square Off), `jumbotron` (The Jumbotron) or `sides` (Home and Away); Y on the tab sets it |
| `scouting_style` | `chalkboard` | how Scouting lays out a game, in every league (section 7): `chalkboard`, `pregame` or `report`; Y on the tab sets it |
| `results_style` | `finish` | how F1's and NASCAR's Results show a race (section 6): `finish` (Photo Finish), `board` (The Big Board) or `pylon` (The Pylon); Y on the tab sets it |
| `race_style` | `victory` | how F1's and NASCAR's Race shows a weekend (section 6): `victory` (Victory Lane), `trackside` (Trackside) or `lapchart` (The Lap Chart); Y on the tab sets it |
| `schedule_style` | `wall` | how F1's and NASCAR's Schedule shows a season (section 6): `wall`, `tour` or `program`; Y on the tab sets it |
| `boxscore_style` | `lineups` | how the Boxscore lays out a game, in every league (section 6): `lineups` or `scorebook`; Y on the tab sets it |
| `plays_style` | `film` | how Plays tells a game, in every league (section 6): `film`, `timeline` or `notebook`; Y on the tab sets it |
| `stats_style` | `board` | how the Stats tab lays out a league, in every sport (section 8): `board`, `cards` or `select`; Y on the tab sets it |
| `golf_tennis_style` | `contenders` | how golf's and tennis's tabs are drawn (section 6): `contenders`, `club`, `grounds` or `lists`; Y on one of them sets it |
| `golf_tennis_own` | `{}` | the tabs with a style of their own, whatever `golf_tennis_style` says: `cut` on golf's Standings and tennis's Rankings, `board`, `cards` or `select` on golf's Stats, as `{"Standings": "cut", "Stats": "select"}` has it; Y there sets it |
| `betting_book` | `avg` | avg (top-3 average), best, or one book: FanDuel, DraftKings, BetMGM, Caesars, bet365, BetRivers, Bovada; B sets it in the app |
| `betting_top_books` | FanDuel, DraftKings, BetMGM | the three books averaged |
| `betting_min_edge` | `3.0` | the edge (%) a bet needs to be a value pick (one star of five); two a third of the way to `betting_edge_warn`, three two thirds, then up to two more for a record of beating the closing line |
| `betting_aggression` | `"baseline"` | how readily sportst bets (section 9): `"baseline"`, the engine as tuned; `"more"`, the first star from two thirds of `betting_min_edge` and a sixth of the Kelly stake (3 units at most); `"most"`, from half of it, a quarter of Kelly (4 units at most), an unexplained edge over `betting_edge_warn` bet at that edge (two stars at most) and moneylines to +399 |
| `betting_edge_warn` | `6.0` | an edge (%) over this is flagged (news?) and never rated, unless the news check explains it (a stale line, a move still to come, an early read in college basketball: two stars at most): almost always news the market has and sportst lacks (a +300 or longer price is never rated or flagged); 2 to 25 |
| `betting_exchanges` | `true` | false leaves the Kalshi and Polymarket exchanges out of best price; they still count in the fair line |
| `betting_news` | `true` | an edge over `betting_edge_warn` is checked against the news (the injury report, starters and goalies, headlines, the line's move since the open) before it is flagged, and news after sportst's first read of a game moves its line (section 9); false flags every such edge |
| `betting_weather` | `true` | the weather at an outdoor NFL, college football or MLB game's start within three days, from the park's own report or Open-Meteo's forecast, for the wind's move of the total; false: only the forecast in ESPN's game file (football's) |
| `betting_sources` | `true` | false: no Action Network, Kalshi, ESPN predictor or ratings (Torvik, MoneyPuck, American Soccer Analysis, nflverse), only ESPN's own line |
| `betting_style` | `ledger` | the Betting tab's style in every sport and league: ledger, faceoff, slips, stadium or report; Y sets it in the app |
| `betting_reads` | `true` | false: sportst reads only the games a Betting tab shows, not every game still to start in each league in season while it runs (section 9) |
| `betting_lines` | `true` | false turns off lines and upset watch entirely |
| `odds_provider` | `""` | prefer a sportsbook by name |
| `upset_alerts` | `true` | the orange highlight and the footer |
| `upset_color` | `#FF6F00` | the upset-watch orange |
| `upset_min_spread` | `3.0` | the smallest spread that counts as a real favourite |
| `upset_min_moneyline` | `-150` | the moneyline at or below which a team counts as a real favourite |
| `upset_close_spread` | `7.0` | how big a favourite must be for the CLOSE alert |
| `upset_bell` | `false` | ring the bell on a new alert |
| `line_history_days` | `21` | how long saved lines, and sportst's reads before each start, are kept |
| `timeout_seconds` | `15` | the per-request HTTP timeout |
| `api_host` | `site.api.espn.com` | which ESPN host to try first |
| `clip_player` | `auto` | what plays a scoring play's clip: auto, mpv, ffplay, vlc or browser |
| `clip_video` | `false` | true: the player opens a video window as well as the sound |
| `highlight_player` | `auto` | how the game's highlights play: auto, mpv or ffmpeg (in their card), window or browser |
| `youtube_clips` | `true` | false: no YouTube for NFL and AHL clips, and no YouTube searches |
| `ticker` | `auto` | Around the Leagues, the day's scores in every league (on the Clubhouse rail; the BottomLine along the foot in Classic): auto (the BottomLine on terminals 30 rows or taller), on or off |
| `live_wire` | `true` | the live wire while games are on (the Clubhouse's marquee along the foot, the Classic layout's crawl over the BottomLine); false hides it |
| `score_alerts` | `true` | your teams' starts, scores and finals on the bottom line |
| `score_bell` | `false` | ring the terminal bell with each score alert |
| `card_cycle_seconds` | `8` | how often your teams on the Overview turn to the next ones when they do not all fit: 5, 8, 12, 20 or 30, or 0 for never |
| `center_style` | `lights` | the Game Center's style in every sport and league: lights, broadcast or cards; Y sets it in the app |
| `team_style` | `house` | the style of a team's page in every league: `house` (Full House) or `deck` (On Deck); Y on a team's page sets it in the app |
| `roster_style` | `locker` | how a team's Roster is drawn, in every league (section 6): `locker` (The Locker Room) or `depth` (The Depth Chart); Y on it sets it |
| `own_looks` | `{}` | the styles picked with Y in place of a sport's own look (section 6), by sport and tab, as in `{"football": {"plays_style": "film"}}`; a tab that is not in it opens in the look |
| `score_flash` | `true` | flash a banner in the team's colours over the BottomLine for three seconds when one of your teams scores (basketball: a three) |
| `mouse` | `true` | clicks and the wheel; false leaves the mouse to the terminal |

`crt_levels` holds a level for each effect in section 14's table: blacks, power, trails, burn, slips, type, post, blink, flash, scanlines, grille, bloom, focus, fringes, vignette, grain, flicker, hum, curve, glare and bezel, for example `{"hum": 0, "type": 0}`. The defaults are 5, except grille, bloom and focus at 4, grain at 3 and hum at 2; an effect a config.json leaves out is 5. sportst adds `"scale": 2`, the standard the numbers are measured against, and a config from before 6.10.0 takes Glare from Curvature.

Environment variables:

| Variable | Meaning |
| --- | --- |
| `SPORTST_PICTURES=images` | real pictures where `pictures` is auto, for a terminal that shows Kitty's pictures but cannot be asked (Windows); `text` keeps them off. Settings → Pictures still wins. sportst's own window on Windows sets it. |
| `SPORTST_CELL_FILE=path` | a file holding a character cell's size in pixels ("9 20"), read again whenever it changes, for a terminal that cannot report it (Windows); the pictures and the glass are drawn to it. sportst's own window on Windows sets it. |
| `SPORTST_CURSES=vt` or `curses` | `vt` uses sportst's own screen code anywhere; `curses` makes it use the system's curses where it would not (Apple's and Homebrew's Python, and any Python in WezTerm) |
| `SPORTST_GLASS=still` | CRT mode's glass without its flicker and its hum bar in WezTerm, for a PC without a graphics card, whose processor draws the whole window again for every step of them. sportst.exe sets it there by itself. |
| `XDG_CONFIG_HOME`, `XDG_CACHE_HOME`, `XDG_DATA_HOME` | where the config and the cache go, and where your trophy photos are read from, in place of ~/.config, ~/.cache and ~/.local/share |

## 18. Command line

Every view also prints as plain text, in full colour when the output is a terminal and plain when it is a pipe.

| Option | Does |
| --- | --- |
| `-L`, `--league LEAGUE` | the league: nfl, cfb, nba, wnba, cbb, wcbb, nhl, ahl, chky, mlb, milb, cbase, csoft, mls, nwsl, epl, f1, nascar, pga, tennis, wwe, aew, owg, osg |
| `-E`, `--event SPORT` | an Olympic sport (hockey-m, alpine-skiing, athletics, basketball-w ...); `-E` alone finds its Games |
| `--games YEAR` | which Olympic Games, e.g. 2024 or 2026 |
| `--list-events` | list the Olympic sports of `-L owg` or `-L osg` with their `-E` names |
| `-d`, `--date YYYY-MM-DD` | the date: the day a one-shot mode prints, or the day the full-screen app opens on |
| `-w`, `--week N` | a football week |
| `--seasontype 1, 2 or 3` | preseason, regular season or postseason |
| `--season YEAR` | the season, for week lookups |
| `--today` | every league's games today: live now, coming up, final; your teams first |
| `--scores` | the scoreboard, with lines and event IDs; F1 and NASCAR: the race weekend and its latest session; golf: the leaderboard; tennis: the week's matches on both tours; WWE and AEW: the last show's results and the next one's card |
| `--box ID` | a box score (an AHL game by its HockeyTech id) |
| `--team-stats ID` | one game's team stats and leaders |
| `--plays ID` | scoring plays and drives; baseball's pitch view; basketball's shot chart |
| `--standings` | standings, using your full terminal width; F1's two championships, NASCAR's points, the FedExCup, tennis's rankings, sportst's own of WWE and AEW |
| `--stats` | every team's season stats; `--conference NAME` keeps one conference or division (SEC, "Big Ten", AFC North ...); F1, NASCAR and golf: every driver's or player's season; WWE and AEW: who leads in what |
| `--playoffs` | the bracket, or the playoff picture while the season is on; college football and basketball: the bracket alone, each team's odds in a game to come; WWE and AEW: the shows up to the next big night, and a tournament |
| `--rankings` | every poll and ranking, as the Rankings tab's lists have them, with `-L cfb`, `cbb`, `wcbb`, `chky`, `cbase` or `csoft` |
| `--medals` | an Olympic medal table (with `-L owg` or `osg`) |
| `--bets` | the Betting tab: lines, projections and value picks (each spread pick with sportst's own line), then how the day's (or week's) finished games did against sportst's reads, which it keeps, and its track record against the closing line; F1, NASCAR, golf and tennis: Kalshi's markets; WWE and AEW: sportst's chances |
| `--read` | read every game still to start in the next 36 hours (a week in football) in each league in season with lines, or `-L`'s league, as the Betting tab reads it, and keep the reads for the Betting results and the track record: for cron while the app is closed (section 13); prints each league's picks and why each was made |
| `--kim` | Ask Kim: the week's three best bets |
| `--book NAME` | with `--bets` or `--kim`: avg, best, or one sportsbook (FanDuel, DraftKings, BetMGM, Caesars, bet365, BetRivers, Bovada) |
| `--odds ID` | a game's betting line, its movement and the result against it |
| `--favorites` | your saved teams |
| `--logo-test` | a team's badge, the meter looks and the logo styles your font draws |
| `--json` | ESPN's raw payload instead of the rendered view, for `--scores`, `--box`, `--team-stats`, `--plays`, `--standings` and `--odds`; with `--stats`, sportst's merged table of every source |
| `--no-color` | no colour (CRT mode off too) |
| `--no-true-color` | map team colours onto the 256-colour cube instead of redefining exact shades |
| `--config PATH` | use another config file |
| `--write-config` | write a config file with every default |
| `--version`, `--help` | the version; every option |

```
sportst --scores -L nhl -d 2026-10-14
sportst --scores -L cfb -w 4
sportst --box 401817104 -L mlb
sportst --plays 401872924 -L nfl          # scoring plays and drives
sportst --stats -L nhl --conference "Metropolitan Division"
sportst --stats -L cbase --json           # the merged table as JSON
sportst --bets -L cfb -w 9 --book best    # next week, best prices
sportst --kim -L nba --book FanDuel
sportst --playoffs -L ahl                 # the Calder Cup bracket
sportst --rankings -L cfb                 # every FBS poll and the playoff field by seed
sportst --playoffs -L milb                # each level's bracket and champions
sportst --scores -L milb -d 2026-09-12    # every minor-league game that day
sportst --scores -L osg -E swimming       # every swimming event and podium
sportst --scores -L f1                    # the race weekend and its latest session
sportst --standings -L f1                 # the drivers' and constructors' championships
sportst --scores -L pga                   # this week's leaderboard
sportst --scores -L wwe                   # how the last show went, and the next one's card
sportst --standings -L owg -E hockey-w    # the women's groups
sportst --medals -L osg --games 2024
sportst -E alpine-skiing                  # open the app on that sport
sportst --scores --json | jq '.events[].id'
```

An `-E` name or a `--games` year that is not on file stops with a list of the ones that are.

## 19. Troubleshooting

- **A logo is a scatter of empty boxes, or looks uneven.** Run `sportst --logo-test` and set `logo_art` to the sharpest style that draws cleanly; "quadrants" uses only Block Elements from 1991, which every monospace font draws evenly.
- **Kitty or Ghostty shows text art instead of pictures.** The Pictures row of the System card (Settings → About sportst) says why. Inside tmux or screen the terminal never hears sportst's question, so run sportst outside them. If Pictures is set to text art, set it back to auto.
- **WezTerm shows the logos and the title in text.** Add `config.enable_kitty_graphics = true` to ~/.wezterm.lua (or ~/.config/wezterm/wezterm.lua) and start sportst again; the System card then says "real images (wezterm answered)". sportst's own window on Windows has it on already.
- **Empty boxes, stray marks or a blank square where a logo or Kim should be.** Pictures is set to real images in a terminal without Kitty-style images: set it to auto or text art, or `"pictures": "text"`.
- **A college baseball team shows the wrong school's logo, or its school logo instead of its baseball mark.** 6.0.0 could give a team another school's logo; 6.1.0 and later fetch them all again, so updating is the whole fix (deleting `~/.cache/sportst/logos/cbase-*.png` is safe). Most baseball marks come from Wikimedia's thumbnail host; while it is busy the school's logo stands in and the mark is asked for again next time. If a mark never arrives, check that thumb.wikimedia.org is reachable.
- **A bowl game's corner shows a drawn cup over the bowl's name.** Its logo is on its way from Wikipedia, or Wikimedia could not be reached (check that thumb.wikimedia.org is reachable); sportst asks again the next time it starts. A bowl newer than your copy of sportst has a cup until an update names its logo.
- **The game's highlights open in the browser, or the card says it could not play them.** The card needs mpv or ffmpeg (and yt-dlp for the NFL's YouTube video); the System card's Highlights line says how they play here. "no sound: ffmpeg could not reach the sound server" means ffmpeg found no PulseAudio, PipeWire or ALSA; on Windows ffmpeg has no way to play sound at all, so there auto opens a player's own window. In tmux or screen the card draws in half blocks. ESPN posts highlights soon after the final, and not for every game.
- **The font did not change after picking one on the CRT effects card.** h / l only choose it: press enter. In Kitty that switches at once, unless Kitty was started with a font of its own (`kitty -o font_family=...`, or another `--config` file). "Not installed here" means the font is missing; for Terminus in Kitty, install the TrueType copy. Elsewhere enter copies the line: paste it into the terminal's config and reload it.
- **CRT mode: the glass sits a little off the text, or the terminal feels sluggish.** ctrl-l reads the cell size again. On slow or software-only graphics, set Grain, Flicker and the Hum bar to 0, or Pictures to text art (the glass goes, the rest of CRT mode stays), or turn CRT effect off. Outside Kitty, Ghostty and WezTerm there is no glass, only the text effects.
- **The article card says "Could not load the story".** ESPN's content API did not answer, or the story is gone. The summary still shows, o opens espn.com, and sportst asks again a minute later.
- **No pitch data on a baseball game.** ESPN publishes pitch locations only for the games it covers pitch by pitch (not spring training, some college games or older games), and the screen says so. Nobody publishes pitch speeds for college baseball.
- **The bracket is empty.** The postseason has not started (the playoff picture shows instead), or the bracket is not published yet. College baseball's covers only the College World Series and the finals.
- **The footer says DNS lookup failed.** Your computer briefly could not look up an ESPN host. Each request retries once and the warning clears when one succeeds; if it persists, check `resolvectl query site.api.espn.com`.
- **Team colours look approximate.** The terminal does not allow palette redefinition, so colours map onto the 256-colour cube; check that `echo $TERM` ends in -256color. Nothing breaks either way.
- **Colours look washed out or too bright.** Lower `color_floor` toward 0.45.
- **The bottom line says that a key or this page failed, with a line number.** That is a mistake in sportst itself, not in your terminal or network. Go on with another key or tab, or press R on a page that did not come out whole. Once you have quit, the same words stand in the terminal with the version in front: copy them into a report.
- **The terminal's colours look odd after a crash.** `printf '\033]104\007'` resets the palette; a normal quit handles it.
- **Boxes are drawn with qqqq.** The terminal is not in UTF-8: check `echo $LANG`, or set `"rounded_borders": false`.
- **Nothing loads and the footer shows an HTTP error.** ESPN rate-limits now and then: press R. A server's passing trouble (HTTP 502, 503 or 504) is asked again once on its own before the footer shows it, so a warning that stays means the source is down for now. If one host is blocked on your network, set `api_host` to site.web.api.espn.com (Settings → General → ESPN host tried first).
- **College football is missing games.** The default group is FBS only: change `cfb_group`.
- **An Olympic sport says "HTTP 429 from en.wikipedia.org".** Wikipedia asks clients to slow down now and then; sportst makes one request a second at most, retries on its own, and keeps finished Games on disk for a week.
- **F1 says "HTTP 429 from api.jolpi.ca".** Jolpica allows four requests a second and 500 an hour from one address. sportst asks three times a second at most and asks again after a pause, so this shows only once the hour's allowance is spent (several copies of sportst at once, or a busy shared address): wait a few minutes.
- **F1's Results say OpenF1 gives out no laps.** OpenF1, where F1's laps, tyres and stops come from, answers only paying users while an F1 session is on. Races you have opened before keep theirs; the others get them once the session is over. The Race styles have the running order alone until then.
- **An Olympic event shows no results table.** Wikipedia fills the results in as the event happens; before then there are the schedule and the entry list.
- **College baseball's Stats tab says it is loading for a long time.** The first load reads NCAA.com page by page through ncaa-api.henrygd.me: up to a minute, once every 12 hours.
- **A Stats or Scouting number shows "-".** That source has no figure for that team yet (early in a season, before a team has played, or a stat the league does not keep). Before a new season's first games most sources still serve last season's totals.
- **The Betting tab shows only one line, or "-" in every column.** Action Network has not posted lines yet (usually a few days ahead), or api.actionnetwork.com is unreachable; sportst falls back to ESPN's single line and still projects.
- **A game shows no Kalshi row.** Kalshi lists only some games, and sportst ignores a market whose bid and ask are too far apart to give a real price.
- **The c list says it is still loading.** It comes from the standings, fetched in the background: try again a second later.
- **The AHL shows "Could not reach HockeyTech".** lscluster.hockeytech.com, the AHL's stats server, is down (and so is the league's website): try again in a minute.

### Which source is failing?

In the Control Room a red lamp on the rack is a source whose last request failed. The Settings tab's Data sources card (THE SOURCES there) lists every source with this run's requests to it (how many worked and failed, the last error and when), and Recent problems has the failures on a card of their own. If one ESPN host is blocked on your network, switch Settings → General → ESPN host tried first.

## 20. Where the data comes from

Every source is free and public: no key, no account.

| Source | Host | Supplies |
| --- | --- | --- |
| ESPN's site API | site.api.espn.com | scoreboards, box scores, plays (with every basketball shot's location), team stats, standings, teams, rankings and betting lines for the NFL, CFB, NBA, WNBA, CBB, WCBB, NHL, CHKY, MLB, CBASE, CSOFT, MLS, the NWSL and the Premier League; each team's schedule (for Rankings and for one conference's Standings the season's just over too); who starts for a team, for its Roster (the depth charts of the NFL, NBA, NHL and MLB, elsewhere the line-up of its last game), a team's last ten games for the maps on the player cards, and a soccer team's players' season numbers; an F1 weekend's sessions, their running order and TV; tennis's matches, draws and rankings, and how each of its tournaments ended; everybody's holes at a golf tournament; soccer's season leaders for the Golden Boot; the lists of clips and highlights; each league's news wire, which Ask Kim reads for late injury news; each league's injury report (the NFL's, NBA's, WNBA's, NHL's and MLB's), for the Betting tab's news check; how many games a league has on each day of a month, a small answer a day, for the calendar |
| ESPN's web API | site.web.api.espn.com | the spare ESPN host; every team's season numbers and its opponents', players' season numbers (the best of them on a team's page too), football's, basketball's and MLB's season leaders for the Stats tab, rosters with their injuries, team news, the Olympic hockey, basketball, football and baseball tournaments, and the player pages behind the player cards (MLS's, the NWSL's and the Premier League's too); golf's leaderboard, scorecards, schedule, how each tournament ended, FedExCup and players' season numbers, and each golfer's own page (who he is, his photo, his last events); each tennis tour's calendar; college football's Football Power Index, for Rankings; the NASCAR Cup standings, for its drivers' photos; who a college baseball or softball player is, for the Boxscore; basketball's teams beside their opponents, and an Olympic tournament's box scores, for The Stat Board; every player of a league with the season's numbers, a few lists a league kept six hours, for The Player Board's places and the ratings of football's, basketball's and hockey's player cards |
| ESPN's core API | sports.core.api.espn.com | betting lines after a game has started (the scoreboard drops them), championship futures, the dates of college baseball's championship rounds, of a college baseball or softball season and of every league's postseason, who won MLB's prizes (for their photos), MLS's, the NWSL's and the Premier League's team stats, their season leaders (the league's and each club's) for the Stats tab, and a match's play by play: every shot's spot and expected goals for the shot map, and each player's minutes, chances made, tackles and saves for the top performers; every action's spot and minute, for the Plays tab's momentum, xG race and average positions; the College Football Playoff committee's rankings and its seeds, for college football's bracket; for Rankings every week of the college polls, basketball's BPI, and football's and basketball's leaders of each team; ESPN's predicted margin (and, in the NBA, total) for a game still to start, for the Betting tab's read, in the NFL, CFB, NBA, WNBA, CBB and WCBB; a college baseball or softball player's season, for the Boxscore; every football, NBA and soccer team's season in full, and football's opponents' (yards after the catch, time with the ball, the red zone, tackles for loss, points in the paint, big chances), for The Stat Board on the Stats tab; the ground a team plays its home games on, for its page and its conference's Standings; who started a college football team's last game, for its Roster; a college baseball school's record, where ESPN's standings have only its games of the NCAA tournament |
| ESPN's CDN | cdn.espn.com | a standings fallback |
| ESPN's content API | content.core.api.espn.com | the whole story behind a Scouting headline (kept for an hour), or a video's details and file |
| ESPN's image CDN | a.espncdn.com | team logos, the leagues' logos on the rail, national flags, players' headshots, college football's conference logos for a title game's corner on the Scoreboard, the caps' marks of the college baseball programs that wear their school's second logo (Florida's F, Texas's T ...), the photos of NASCAR's Cup drivers, golfers and tennis players, and of the teams' own grounds for their pages; a news story's photo, for The Headline, kept three days |
| MLB Stats API | statsapi.mlb.com | MLB's Statcast (pitch speed and spin, exit velocity, launch angle, distance, each batter's zone), every MLB team's numbers, the MLB bracket with each game's pitchers, and every game's highlight clips, recap and condensed game; and all of Minor League Baseball, from the API MiLB.com uses: every level's games, live pitch-by-pitch feeds, box scores, standings (each half's too), schedules, rosters, team and player numbers, season leaders (for the Stats tab), and each level's postseason; each MLB game's park (where it is, its bearing to centre field, its roof) and the weather the park posts, for the Betting tab's read; and a minor leaguer's number, season and games, for the Boxscore; who was with a farm team at the season's end, who started its last game, and each player's card, for its Roster; every team with runners in scoring position, against left- and right-handers, its starters and its bullpen, for The Stat Board; every player of a level of the minors with the season's numbers, for The Player Board, and how many games the minors have on each day of a month, for the calendar; for baseball's player cards every hitter, pitcher and fielder of the majors or of a level of the minors, against left- and right-handers too, and of the picked player the parts of the strike zone, where the ball is hit or, below Triple-A, the season's plays; and for baseball's own look the days of a season and of the farm leagues' halves, who won the prizes, the postseason's numbers and the best player of each of its series, a pitcher's throwing hand, how far the fences of a park are and, in the Minors, the chance to win at-bat by at-bat |
| Baseball Savant | baseballsavant.mlb.com | Statcast's numbers of the MLB teams, for The Stat Board on the Stats tab: how hard they hit the ball and are hit, what they should have had for it, the speed of the bat, the outs and the runs their fielders save; seven small CSV files, asked for every twelve hours at most; the same of the players, how fast they run, their arms, and what each pitcher throws, for the player cards: eight files, every six hours at most |
| MLB's images | img.mlbstatic.com | Minor League team logos, and the players' photos on every page that shows one; for baseball's own look stills of MLB's clips (the hit that won a game, the champions' last out) |
| The NHL's web API | api-web.nhle.com | the playoff bracket; every goal's clip; each game's three stars, coaches, scratches and officials; Canada's TV channels; the live wire's goals, clock, power plays, empty nets, fights and majors; and the season's leaders, for the Stats tab; NHL Edge's tracking of each team (time in the other end, bursts of speed, miles skated, hard shots), for The Stat Board, and of the picked player (how fast, how far, the shots from each part of the ice), for the player card |
| The NHL's stats API | api.nhle.com | team shots, faceoff %, power play and penalty kill for the Stats and Scouting tabs; a game's shift chart, for the Boxscore's lines and pairs; its reports on the teams (shot attempts, hits, blocks, takeaways, who scores first and who holds a lead), for The Stat Board, and what an average game has of them, for Out of 99 |
| The NHL's images | assets.nhle.com | the three stars' headshots |
| HockeyTech | lscluster.hockeytech.com | everything for the AHL: scores, the clock, box scores, play by play with every shot's spot, standings, stats, rosters, player profiles and photos, game previews, schedules and the Calder Cup bracket; the league's own open stats service, with the public key theahl.com uses (section 21); who started an AHL team's last game, for its Roster; for The Stat Board every skater's and goalie's season summed by team, and the schedule's results; every skater and goalie of the AHL with the season's numbers, for The Player Board and the ratings of the player cards, with a team's last ten games for their shot maps |
| LeagueStat | assets.leaguestat.com | AHL team logos, and the players' photos on every page that shows one |
| NCAA.com, via ncaa-api | ncaa-api.henrygd.me | college baseball's team stats for all of Division I and the D1Baseball.com Top 25, college softball's team stats, and men's college hockey's box scores, play by play and team stats; all three's season leaders, for the Stats tab, and baseball's and softball's for the best of a school in their own look; for The Stat Board more of NCAA.com's lists (college football's red zone, baseball's and softball's hits, steals, walks and shutouts, hockey's power plays, blocks and NPI); for Rankings basketball's NET, baseball's and softball's RPI and the votes in hockey's and softball's polls; for Playoffs the NET again and men's basketball's bracket; a free, open-source service that reads NCAA.com's public stats pages and asks clients to stay under five requests a second, which sportst does |
| College Hockey News | www.collegehockeynews.com | each men's college hockey conference's standings as the conference keeps them, and the NPI that picks the NCAA tournament's field; a finished game's box score - its shot chart (every attempt's spot, for the rink), each team's expected goals and each skater's time on ice - found through the day's schedule page; and the teams' rosters (with each player's photo) and players' career pages behind the college hockey player cards, three stars and goal cards; the teams' stats pages, for the players on the Scouting tab and in Rankings and for the Roster; the page of all the teams' shots and saves and its KRACH ratings, for The Stat Board on the Stats tab; its lists of every skater and goalie in the country, for The Player Board and the ratings of the player cards |
| MLS's content API | dapi.mlssoccer.com | MLS's own list of each club's players, the one its site shows, for each player's photo on the cards, the top performers, the Stats tab and the Game Center (ESPN has a headshot of fewer than half of them) |
| MLS's images | images.mlssoccer.com | those photos, sized and sent as PNGs by MLS's image server, and cached with the other photos |
| The NWSL's sports data | api-sdp.nwslsoccer.com | the NWSL's own register of players, looked up by name for each player's photo on the cards, the top performers, the Stats tab and the Game Center (ESPN has a headshot of few of them) |
| The NWSL's images | images.nwslsoccer.com | those photos, as PNGs from the NWSL's image server |
| The Premier League's data | sdp-prem-prod.premier-league-prod.pulselive.com | the Premier League's own list of each club's squad, the one its site reads, for each player's photo |
| The Premier League's images | resources.premierleague.com | those photos |
| Jolpica F1 | api.jolpi.ca | the community-run successor of the Ergast F1 database: the calendar, every round's results, qualifying and sprint, pit stops, the drivers' and constructors' championships, every Grand Prix won at a circuit, for who has won there, and the calendars and winners of the three seasons before, for the Schedule; the Grand Prix a Kalshi race market settles on, to name the market; asked for under sportst's own name, as its guard turns away a program that says it is a web browser; at most three requests a second (it allows four), and again after a pause when it answers too many; its results are what The Stat Board's numbers of the drivers are made of |
| OpenF1 | api.openf1.org | an F1 session's lap times once it is over: each driver's best lap, the gaps and the teams for practice, where ESPN has only the order (it closes to the public while a session is on); the drivers' photos, each race's tyre stints, and who ran first, the leader's laps and race control's messages, for who led each lap and when the safety car was out (a race kept on disk a week); next season's calendar until Jolpica has it; every driver's time on every lap, the pit stops and the weather, for the Results and the Race styles; the sectors, the speed trap and the speed round the two best laps, for the Race styles |
| Formula 1's images | media.formula1.com | each team's car as formula1.com shows it this season, for a driver's page, and large for the car's pop-up, at the size it needs; and the drivers' photos, for the Stats tab and, with the cars, the Results and the Race styles |
| MultiViewer | api.multiviewer.app | each F1 circuit's shape: its line, start and turns, for the Race styles; kept on disk four months (a circuit it does not have comes inside sportst, as do the outlines the Schedule draws) |
| NASCAR's feeds | cf.nascar.com | the feeds NASCAR's own website and app read: the Cup, O'Reilly Auto Parts and Truck Series schedules, every session's results, laps led, stages and cautions, the live timing during a session, the points and each driver's season numbers; the drivers' list (team, crew chief, birthday, home), the loop data (each driver's start, running spot, rating, quality passes and fastest laps, race by race), and past seasons' races, for who has won at a track and in what car, and for the Schedule's other seasons; every car's laps and pit stops, the notes on the race and the numbers off the doors, for the Results and the Race styles; a whole season's loop data, race by race, for The Stat Board on the Stats tab |
| Action Network | api.actionnetwork.com | every game's spread, total and moneyline at FanDuel, DraftKings, BetMGM, Caesars, bet365, BetRivers and Bovada, the Kalshi and Polymarket exchanges' prices (the fair line's other half), the consensus (the closing line the Betting tab grades finals and measures sportst's picks against), the opening line, and the public's share of bets and money, for the NFL, CFB, NBA, WNBA, CBB, WCBB, NHL and MLB. It is the public JSON the Action Network website loads, not a documented API, so it could change without notice; the Betting tab then falls back to ESPN's line, one book's, at the prices ESPN gives with it. `"betting_sources": false` turns it off. |
| Kalshi | api.elections.kalshi.com | prediction-market prices for game winners and each league's champion, and for F1's, NASCAR's, golf's and tennis's races, tournaments, matches and titles, and a wrestling match where it lists one, from Kalshi's public market-data API |
| Bart Torvik | barttorvik.com | his projection of every Division I men's and women's college basketball game (points for each side, from his adjusted efficiencies and tempo), from the season's schedule file his site publishes for download (about 1.8 MB gzipped), asked for every six hours at most, for the Betting tab's read |
| MoneyPuck | moneypuck.com | each NHL team's expected goals for and against this season, adjusted for score, venue and flurries, from its downloadable team summary, for the Betting tab's read; free for non-commercial use, with credit to MoneyPuck.com; and its high-danger shots, rebounds and goals saved, for The Stat Board on the Stats tab, and every player's hits, blocks, takeaways and expected goals, for the player cards |
| American Soccer Analysis | app.americansocceranalysis.com | each MLS and NWSL team's expected goals for and against this season, from its public API, for the Betting tab's read; and, with the points they were worth, for The Stat Board on the Stats tab |
| nflverse | raw.githubusercontent.com | every NFL game's final score this season and last, from nflverse's games file on GitHub (Lee Sharpe's), for the team ratings sportst works out for the Betting tab's read |
| nflverse's data files | github.com | the NFL teams' advanced numbers game by game, for The Stat Board on the Stats tab: air yards, expected points, completions over expected, long runs and, from Pro Football Reference's charting, drops, pressure, yards after contact and missed tackles; five CSV files of the season, asked for every six hours at most (GitHub hands them on from its own file server); that charting player by player and everybody's snaps, for the player cards |
| PGA Tour stats | www.pgatour.com | the golfers' numbers of the season from the tour's statistics pages, for The Stat Board on the Stats tab: strokes gained by part of the game, driving, approaches by distance, scrambling, putts by length, scoring; 32 pages, asked for every twelve hours at most |
| Pro Wrestling Wiki | prowrestling.fandom.com | WWE's and AEW's shows: each card as it is announced, how every match of the last fourteen months ended and how long it took, the tournaments, who has held which title, a wrestler's height, weight and home; asked for as sportst, fifty pages at a time at most, kept on disk, and again only what has changed |
| Pro Wrestling Wiki's images | static.wikia.nocookie.net | the two leagues' belts, AEW's mark and its shows' logos |
| WWE.com | www.wwe.com | WWE's roster, who holds its titles, its calendar, what it writes of each show with the clips of it, a wrestler's own page and portrait, its shows' logos |
| AEW's site | www.allelitewrestling.com | AEW's roster, who holds its titles, its events, its news and what it writes of each show, a wrestler's own page and portrait |
| TVmaze | api.tvmaze.com | when the weekly wrestling shows are on, and on which channel |
| Open-Meteo | api.open-meteo.com | the hourly forecast at an outdoor NFL, college football or MLB game's venue in the three days before it (the wind, its gusts and direction, the temperature, the chance of rain), for the Betting tab's read of the total; free and keyless for non-commercial use, a place asked for every three hours at most (every hour in the last twelve before a start) |
| Open-Meteo's geocoding | geocoding-api.open-meteo.com | where a football venue's town is, by its name and state, looked up once and kept in ~/.cache/sportst/places.json |
| Wikipedia | en.wikipedia.org | the Olympic sports ESPN does not cover: events, medallists, results and medal tables (the IOC's own live results feed is licensed to broadcasters only); the careers of F1 and NASCAR drivers, golfers and tennis players, and a Grand Prix, its circuit or a NASCAR track; a golf tournament's story, champions, records and purse, and its course; a tennis tournament's story, facts and champions (a Grand Slam's from its lists of champions) and its venue; the captions of the photos in a NASCAR driver's article, to find his car; a Grand Prix's and a NASCAR race's story and history for the Schedule tabs, and everybody who has won the NASCAR race; read with the standard library's html.parser, one request a second at most, and kept in ~/.cache/sportst/wiki/; which photo stands at the head of an Olympic medalist's article, for Medal Night |
| Wikimedia Commons | upload.wikimedia.org | college football's bowl logos, for a game's corner on the Scoreboard and for the playoff bracket's games where the thumbnail host fails, asked for as sportst as Wikimedia's robot policy wants; each fetched once and cached with the other logos; the Olympic medalists' photos, for Medal Night |
| Wikimedia thumbnails | thumb.wikimedia.org | the caps' own marks of the college baseball programs that wear one (Arkansas's A, LSU's interlocking letters ...; section 14), as their Wikipedia articles show them, asked for as sportst as Wikimedia's robot policy wants; a Grand Prix's circuit map (for the circuit's pop-up again, at the width it needs: 500, 960, 1280 or 1920 pixels, kept for the run), a NASCAR track's picture, a NASCAR driver's car (from the photos in his article; for the car's pop-up again, at the width it needs, no wider than the photo), a NASCAR race's logo, a golf course's photo where its map is not to be had, a tennis venue's photo, a driver's, golfer's or tennis player's portrait where the sport's own sources have none (62 tennis players' for tennis's styles), every bowl's logo for a college football game's corner on the Scoreboard (with the Playoff's mark and its title game's logo), as a PNG even where the file is a WebP, and for college football's playoff bracket the six bowls' logos, the College Football Playoff's mark, its title game's logo and the trophy's photo (unless you keep your own: section 14); each fetched once and cached with the other logos |
| SportsLogos.Net | content.sportslogos.net | college basketball's and college hockey's retro logos (section 14): 75 schools' marks from their past in men's and women's college basketball and 36 more in college hockey, as Chris Creamer's SportsLogos.Net shows them; each PNG fetched once and cached with the other logos |
| OpenStreetMap Nominatim | nominatim.openstreetmap.org | where a golf tournament's course is, by its name and its town: one request a second at most, as its usage policy asks, under sportst's own name; only for a course sportst does not carry |
| OpenStreetMap Overpass | overpass-api.de, maps.mail.ru | the course's ground (its outline, holes, tees, fairways, greens, bunkers, water, woods and trees) for the drawing of it in the course's pop-up on golf's Schedule tab. sportst carries the 2026 and 2027 seasons' courses inside it, as OpenStreetMap had them in December 2026 (under the same licence); a course not among them is fetched ahead in the background and kept on disk a month; from the main Overpass server, or a public copy of it when that does not answer. Map data © OpenStreetMap contributors, under the Open Database Licence (openstreetmap.org/copyright) |
| YouTube | www.youtube.com | the public channel feeds (www.youtube.com/feeds/videos.xml) listing the NFL's and the AHL's latest uploads, for clips and highlights, and WWE's and AEW's, for Ringside and the Run Sheet; a feed that fails, as they do now and then, is asked again a minute later, quietly |

**Clips and highlights.** sportst reads only the lists: ESPN's game summaries, MLB's content lists (statsapi.mlb.com/api/v1/game/.../content), the NHL's goal clips (which open in the NHL's video player, players.brightcove.net, in your browser) and YouTube's feeds. The video itself is fetched by your media player straight from ESPN's or MLB's video servers (yt-dlp finds YouTube's), or shown by your browser, only when you play it; sportst never downloads or saves a clip. A highlight frame drawn as a picture reaches the terminal through a temporary file that the terminal reads and deletes at once (over ssh, through the terminal line instead).

The Settings tab's Data sources card lists every one of these with its host and how this run's requests to it have gone, and its Credits card says whose each one's data is and on what terms, as section 23 does. Nothing else is contacted, and nothing is sent anywhere. The only files written are listed in section 2 ("Files it creates"). `"extra_stat_sources": false` keeps the Stats and Scouting tabs to ESPN.

## 21. Privacy and API keys

sportst needs no account, no sign-in and no API key of your own, for any source, clips and betting included. Nothing in it identifies you, and it sends nothing about you anywhere: it only asks the services in section 20 for sports data (the weather it asks Open-Meteo for is at a game's venue, never where you are), and everything it saves stays in the two folders listed under "Files it creates" in section 2. It only reads betting prices; it cannot place bets and never touches a sportsbook account. When a clip opens in your browser, the NHL's video player (players.brightcove.net) or YouTube sees an ordinary visit from your browser, exactly as if you had clicked a link.

The program does contain one key: HockeyTech's AHL feed key (50c2cd9b5e18e390). It is not a secret and not tied to anyone. It is the public key the AHL's own website, theahl.com, sends from every visitor's browser to load its scores, so the file is safe to share as it is. The Settings tab's Data sources card shows it beside HockeyTech.

## 22. Notes if you want to extend it

- **A new ESPN league** is one entry in LEAGUES plus, optionally, a colour table in TEAM_COLOR_TABLES; teams without an entry fall back to ESPN's own colour.
- **Colour** flows through one style token. Renderers emit (text, style) spans, a style being a name like "header" or a literal "#0076B6", with ~b bold, ~s on the cursor bar, ~d a team that lost and ~u the upset tint; logo art uses "@RRGGBB" or "@RRGGBB:RRGGBB" for an exact pair with no legibility lifting. The curses palette and the ANSI printer each resolve the tokens, so the same renderers drive the app and the command line.
- **Betting lines** come through parse_line_item, which reads both of ESPN's shapes (the scoreboard's moneyline / pointSpread / total blocks with open and close strings, and the core endpoint's numeric moneyLine with open / current blocks), so a new league's odds need no new parsing. ESPN's spread is home-relative everywhere: negative means the home team lays the points.
- **Logos** decode with a small PNG reader built on zlib (png_decode), and JPEGs (College Hockey News's photos, your trophy photos) with a pure-Python reader for baseline and progressive files (jpeg_decode), so no imaging library is needed. Curses has only about 250 colour pairs, so logo art gets its own block of 48, recycled for each logo. Badges (render_badge) use a 5 x 7 pixel font (BADGE_FONT, with BADGE_BOLD for letters that do not survive a doubled stroke), two pixels to a cell.
- **Real pictures** use the Kitty graphics protocol's Unicode placeholders. A picture is sent once into one of twelve slots (200 to 211) and shows wherever cells hold U+10EEEE with that number as their 256-colour foreground and combining marks for the cell's row and column (past column 64 the mark is left off and the terminal counts on, so a picture can be 400 cells wide). To curses those cells are text, so image_cells() returns them as ordinary Lines and Graphics.flush() sends new pictures after curses draws the frame. Slots are keyed by content; the least recently shown is reused. A list's small logos are one picture per column (logo_strip, shrunk with scale_rgba), and cells on a highlighted row ask for the highlight's background (":s" on their style). title_picture() draws the title in pure Python in a few hundredths of a second.
- **WezTerm** shows Kitty's pictures but not its placeholder cells, so there TERMINAL["placements"] is set and Graphics lays the pictures itself: App.put writes spaces where a picture goes and notes the cells (note_picture, cover_cells), and after curses draws the frame flush_laid() lays each picture over them with a=p (one placement a picture, cells joined into blocks by join, pictures under text at z -1 by lay_under) and deletes the ones that went. These placements carry no number on purpose: WezTerm copies a numbered placement into every cell another picture is laid on. The CRT glass follows the same rules (CrtGlass with placements=True): its still layers are one picture made once (build_seal, kitty_blend), the only numbered one, laid last; the flicker and hum bar are one picture of frames WezTerm plays itself (build_motion, kitty_loop); and settle() lays the lot again in order when something changed, at most once a second (CRT_MEND). WezTerm hangs a picture on a line of text, and the system's curses scrolls lines, which takes the pictures along; so steady_lines() swaps in sportst's own curses there, which never scrolls. It draws its whole window again for whatever it is told, so a frame with no new cell and no new picture is not sent at all (held_begin(), Graphics.laid_as). It also leaves out letters that have the very colour of their cell's ground, so that curses writes them one level off. The Windows bundle is that WezTerm with ConPTY 1.25 beside it (which passes the pictures' escape codes through untouched), an embedded Python, start.py (which keeps the compiled program, so that only the first start reads all of it), and a WezTerm config that draws through Direct3D, sets SPORTST_PICTURES and keeps the cell size in SPORTST_CELL_FILE (read by told_cell()); its build script is attached to the release beside the zip.
- **The Main Event** (Overview) turns everything on a day into one kind of thing, OvOne: a game (SbGame, as the Scoreboard has it) or what ov_f1, ov_nascar, ov_golf, ov_tennis and ov_games make of a race, a tournament, a match and the Olympics. ov_weigh gives each its weight and the reasons for it in words, so what counts for more is changed there and in OV_WEIGHT, a number a league. OvDay puts a day in order with your favorites (ov_fan_team and its like) and the last champions (OV_CHAMPS). ma_page lays it out for a size on the Scoreboard styles' SbPage and painter: the poster (ma_hero), the rows of tiles (ov_card, ov_yours) and, between a league's seasons, its champion (ma_between). MaScreen is the App's side of it: it asks for the answers, keeps what is picked, draws the page and answers the keys and the mouse. The picture is in eight bands, of which only those with something new are painted again, and the posters a key is likely to go to next are made ahead. A new league needs its weight, its colour and its tag (OV_WEIGHT, OV_HUE, OV_TAG).
- **The Scoreboard's styles** share one reading of a game: SbGame turns the scoreboard's answer into what there is to say (the state in a few letters, the strip under a card, the chance to win, the line, the flag, each side's best), and sb_digest keeps from a game's summary only what a page needs, the last plays, the lead changes and the players, so that a night of summaries takes little memory. SbSlate puts a board's games in order and into pages. A style is one function in SB_PAGES (so_page, ju_page, ha_page) that lays a slate out for a size on SbPage: words in cells over shapes that SbPaint draws in bands off the main thread, the logos and photos in them. App.draw_sb puts one on the screen, makes the next game's and the next page's ahead while nothing else is to do, or gives way to the list. A new sport needs its names of the periods and what its strip says, not a new page.
- **The Tale of the Tape** (Game Stats) is TAPE_SHEET: a line a number, with ESPN's key or the name of one worked out, its label, its kind (a count, made and tried, a share ...) and whether lower is better, so a new number is one line there. TapeFacts works a game out once (who won each, each side's best, how the game swung), TapePage lays it out in cells and, where pictures show, as shapes that tape_png draws off the main thread: one picture under the head, one under the rest, at z -2 so that logos and photos lie over them. tape_blocks() gives its last page the boxes with no number on it.
- **The Boxscore's styles** share one reading of a game: BxNight says who played, when each was on, what each did and when, and each sport's lines, pairs, formation or batting order, from the same summary the tables use. BxLineups and BxScorebook lay it out as cells over shapes, painted off the main thread into a few wide pictures with the players' photos in them, so that twenty-odd photos take no picture slots of their own. A column of The Scorebook is one BxCol (its head, its word in full, its text and what ranks it), so a new number is one line there.
- **The Cut Line** (Standings) is CutFacts: a method a league that puts its teams in the order the places are given out (place(), with its lines) and pairs them (meet()), and from there how far each is from the line, who is in or out for certain and what the foot says. CutF1, CutNascar, CutGolf and CutTennis do the same for drivers and players. CutPage lays it out in cells and draws the bands, bars, logos and lines on CutPaint, off the main thread, as pictures under the text. Where it cannot be drawn the tab is the tables.
- **Home Field** (the Standings of one conference) is HfTable: the group in the Cut Line's own order with its lines (hf_order), and each team of it (HfTeam) with its season, read off its schedule by the same tb_games as a team's page (hf_pack). What a table goes by is one entry a league in HF_BY, its columns are hf_columns, a small one's numbers hf_figures, and what is said of a team HfTable.says. hf_page lays the poster and the table out on a team's page's brushes (TbPage), as five pictures side by side, so that a new pick paints the poster and two bands and leaves the rest. HfScreen is the App's side of it: it asks for the picked team's games, best player and ground at once and for the others' games a few at a time, keeps the page before up until the next one is whole, and paints the posters above and under the pick while nothing else is to do.
- **Five by Five** (Rankings) is RkFacts: every week of a sport's polls (rk_polls, which keeps them on disk and asks for the newest alone) turned into places, moves, streaks and records, with the teams' colours and conferences. RkWall lays out the cards and RkPoster the picked team, each a page of its own in cells over shapes. A new pick paints the light that moved (RkWall.lit) and nothing else of the cards, and the next team's poster is made while the picked one's is looked at (rk_ahead), so both follow a key at once. A poll is one line in RK_POLLS. RkPaint puts each logo at its size on the one of the team's colours it stands out from (rk_ground), with a thin light rim where its edge would be lost. Where it cannot be drawn the tab is the lists.
- **Center Stage** (Playoffs) is PoFacts: a method a league that seeds its field, pairs it, reads its games into one list of series and plays them out for everyone's chance (reach). PoStage lays the series out from both sides for a size, on PoPage's cells and shapes, and PoPaint draws those off the main thread as one picture in bands at z -2, with the logos and the trophy in it. A trophy is one function (PO_TROPHIES), a league's rounds are one entry in PO_ROUNDS, its way to play in words one in PO_WAYS. PoScreen asks for the answers, keeps the pick and says which season shows (po_which). Where it cannot be drawn the tab is the lists.
- **The Stats styles** share one reading of a season: SxFacts turns the table's rows into places, averages and ratings (50 is a number's average, 20 a standard deviation), with every number's name in plain words in SX_WORDS, so a new number is one line there and the ten cards of a league one list in SX_SHEETS. The Stat Board reads BdFacts, the same season with further numbers in it: BD_BOARDS is a league's list from top to bottom by group, BD_WORDS each number's names and what it is, bd_loads what a league asks for, each loader kept on disk by season; one that fails leaves its own numbers out. bd_board, sx_cards, sx_select and sx_every each lay a page out for a size, as cells over shapes (SxPage); SxPaint draws the shapes off the main thread into a few wide pictures at z -2 with the logos and photos in them, so that a page takes few picture slots. The leaders come through sx_leaders, a function a source, as one shape for every league.
- **The Plays styles** share one reading of a game. PlFacts turns a league's play by play into plays (what each was in a word, in a few and in a sentence, who was in it, where, the score after it and the chance to win), grouped by drive, period or half inning. PlFilm, PlTimeline and PlNotebook lay a game out as cells over shapes, painted off the main thread as the Boxscore styles are; a field is painted once, and the pen over it for each play. A sport is one reader (pl_football and its like), one PlScreen (its field, and how a play is drawn on it), one PlLane (its lane along the Timeline's foot) and one PlSheet (its page of the Notebook).
- **A team's page** is TbFacts, one reading of a season for both styles: tb_season puts it together from answers the app has anyway (the schedule, the standings, the Stats tab's numbers and Team Select's players, the poll, the title odds) and tb_ground adds the home ground. tb_house lays out Full House and tb_deck On Deck on the Scoreboard styles' SbPage and painter. A deck is a list of TbCards (tb_cards), each with a function that draws it into a box; a card is painted once at its full size and set smaller and darker beside the one on top. Without a photo of the ground tb_painted_ground paints the Game Center's under stands in the team's colours. TbScreen is the App's side of it: it asks for the answers, keeps what is picked, paints ahead what the next key is likely to need while nothing else is to do, and answers the keys and the mouse. The numbers a sport is told by are one line each in TB_RANKS. The plain page is season_numbers() (the season from the schedule), standings_index() (each team's standings row by id) and opponent_numbers() (the schedule against the standings), then one function per panel (team_card, chart_panel, next_up_panel, division_panel, splits_panel, numbers_panel, report_panel, road_panel, odds_panel), each returning Lines for a width, laid out by team_page_lines().
- **The Roster** (M on a team's page) starts from RoSquad: a team's players as RoMan, in the groups of RO_WALLS, with the units and places that the depth chart or the last line-up gives (a method a sport, place_football and its like; ro_chart and ro_lineup ask for them). RoCard makes one short card of whatever the league's player page answers, by the numbers that RO_TILE and RO_CARD name for a sport and position. RoLocker and RoDepth lay a page out in cells over shapes, on RoPage, which has the parts they share; the grounds' places are in RO_STAGE, the jerseys' cut in RO_SHIRTS. RoScreen asks for the answers, keeps the pick, leaves the page before up until the next one is whole, and says when the list behind them (draw_roster) shows instead. A new style is a class in RO_PAGES and a name in RO_STYLES. The player card behind them is PcCard in basketball and VgCard in football, hockey and baseball, with a page a sport on it (FbCard, HkCard, BbCard in VG_PAGES). VG_KINDS has what each kind of player is rated by, a line an attribute: its name, what makes its number, how it reads, its weight, how few tries count for less. vg_league reads a league's lists, VgFacts sets a team beside them, VgRates is one player's ratings and badges, each worked out when it is asked for; what a league's own site has of a player alone comes through vg_more once the pick has rested on that one.
- **The pages that stand in front of the lists** (Next Up, Starting Lineups, The Weigh-In, The Full Slate, Top Billing, Player Poster, Out of 99, The Drive Chart, The Card, Three for Three, The Gauntlet, The Whole League, Every Ballot, The Player Board, racing's, golf's and tennis's, Medal Night and The Tags) share PgScreen. App.fronts holds one of each under its name in PG_SCREENS, and App.front is the one on the screen. A page's own part says what it is of and how it is laid out (lay, which gives its place, a sign of everything it shows, the painter and the pick); PgScreen has it painted off the main thread, keeps the last pages and what was worked out for them (keep, once), and knows the page's keys, its line of hints and its part of the i pop-up. The app reads the scoreboard anew for every frame, so what a page keeps is found by values (steady(event), tuples, ids), never by the objects themselves, or the page is laid out again on every frame; and a page asks for another frame only while something on it moves (rests). Where a page cannot be drawn (no pictures, a small window, an answer it does not understand) it says so and the plain page is there. A number of Out of 99 is one line in NN_TABLES, and what puts a game where it is on Top Billing is bi_bill, the two records and what is at stake.
- **The windows over the page** (The Tunnel, The League Wall, Title Shot, The Headline, The Keyboard and The Credits) are WinScreens: PgScreens with a size they are drawn for and a least one (room), that lie over the tab in place of standing for it. The tab is drawn as ever and goes on behind; App.window is the window that is up, App.front stays the tab's own page, and pg_facing says which of the two is before the reader. lay_window cuts the tab's pictures to go round it, takes away what can be clicked behind it and lays the shade, one picture over the text and under CRT mode's glass, with the window's rounded frame in it (win_shades). A page is laid out in the window's own cells (WnPage), by a drawing of 117 by 35, and in a large terminal the window grows with it.
- **The greys behind a window or a box** come in GREY_STEPS steps on one clock (GreyFade), and App.grey_tick takes each. Letters are easy: every colour the app uses stands in a slot of the terminal's palette, and Palette.grey tells the slots anew; what a window draws takes slots of its own (Palette.window), which stay. A picture cannot be given other colours where it lies, so GreyCopy makes a copy of all that the screen shows in greys, six rows of cells a picture, off the main thread and only where something changed, and lays it over them: a step is a few see-through copies more over each other and no new picture, and at the end one solid copy hides the colours. Other frames wait meanwhile, but for a key's and those that bring what the key was pressed for (App.grey_news), and the clock stands still while one is drawn. The shade comes in the same steps. What may go grey behind a box is said in App.boxes_grey, and a failure in any of it leaves the app in its colours for the rest of the run (greys_safely). A picture that comes in meanwhile is held on the screen by a pixel until its greys are there (Graphics.late), as Kitty throws away one that lies nowhere. On the way back the copy that lies there fades over whatever changes just then, a clock or the rail's games; only another page is in its colours at once (GreyCopy.stays).
- **Info's boxes** (The Tags) point at names. Whatever draws a page says what its parts are called as it draws them: point("the clock", x, y, w, h) on a page of the app's own (TgNamed, under every one of them), App.name_part for what is drawn in the terminal's text; point_once takes the first of many alike, point_in the first of several boxes that is not most of the page. App.noted (TgNotes) has the names that are on the screen now, and for those that nobody gave it looks for the words themselves: a panel by the title in its border, a column by its heading. TgScreen matches the terms of screen_info_sections with them, leaves out what has no place, and has tg_place lay the rest out, sheet after sheet, so that no box covers another or what one points at and the lines are short and cross nothing. What the boxes point at is App.lit (TgLight), in cells and in pixels: there the letters are drawn in colours that the greys leave alone (Palette.twin), the grey copy of the pictures is laid round it to the pixel (grey_places), and the shade has a hole. So a new page needs its names, in the words that info uses, and nothing else.
- **The Tunnel** (P) is tu_tunnel, which turns the picked league's game, race or tournament into a Tunnel (two TuSides, the clock, the words), and tu_page, which lays it out. Its ground is one picture behind the page's bands: everything in it is placed in metres and brought onto the page by one camera (TuCam), with a floor a sport (TU_FLOORS). What takes long is worked out once and kept on disk (TU_SHELF): the stands are a sheet of one byte a pixel that says what is there and in how much light, which a table of colours dresses for each game. The logos over it are flat (TuPainter.crest); the soft light round one is worked out on a whole plane of bytes held as one large number (tu_soft), so that a step is one sum over the picture and not one a pixel. A new league needs its floor, its mark and its name there.
- **The painted letters** are one typeface's outlines, six cuts of it (the narrowest, the plain and the widest, each in the heaviest and the thinnest weight) packed in the file; gt_glyph blends any cut between them, gt_cast says which one a page's words take at their size (GT_CASTS has the ones with a name), and gt_width and gt_type_fit measure with the same outlines that are painted.
- **A game under way** is told by two of ESPN's answers that do not move together: the scoreboard has the score, the clock and the ball, the game's summary has everything else. What either has wrong while a game is played is put right once, as it is read, so that every screen has it right: live_status_right (points by period that add up to the score, 0:00 once a period is over); football_spots_right, football_drives_right, football_points_after, football_drive_now and football_ball_time, all in prepare_summary (a ball behind a goal line, where a drive began, a touchdown's extra point, how long the drive under way has lasted, the time of possession); football_sixes, in the same place (a touchdown that the live answer counts as its kick alone); football_timeouts; football_between, football_red_zone, football_try_words and football_review (the down between two quarters, the red zone by where the ball is, an extra point in words, the play as it stands after a review); nhl_double_minor and penalties_on in App.hockey_live and ahl_power_play (which penalty a goal ends, by the rule book). event_by_plays gives the event with the score, the clock and the period of the plays where they are ahead of it: ESPN's scoreboard can stand still for minutes, and HockeyTech's clock moves at stoppages alone. App.summary_good says how long a summary is good for: a game's last answer from before its end is asked for again until it has the end in it too. chky_summary does the same for NCAA.com's pages, ahl_scoreboard and ahl_summary for HockeyTech's. A betting line is the one from before the start: a book's prices for a game being played are left out as they are read (in_play_line for ESPN's, _an_side_line for Action Network's).
- **An error in the app** is taken in by its loop (App.run) and by nobody else: press has a net round a key, _draw_frame and frame_failed round a page, turn_failed and safely round what the loop does in between. App.fault puts it on the bottom line with the function and the line it came from, and main prints it again once the app has ended. A test or a tool that calls handle_key or draw itself gets the error as it is (App.netted).
- **What stays in memory.** Fetcher notes when each answer was last asked for and lets go of it half an hour later (KEPT_FOR; KEPT_BEHIND for what is asked for behind the screen). What a Loader puts together stays for its whole ttl, since some sources are to be asked every few hours at most, and what a page asks for while it is drawn stays as long as that page is on the screen (Fetcher.place): some answers are only asked for when it is laid out. App.forget looks once a minute, and lets go of what the pages made of such an answer too: a page that keeps something made of an answer keeps it as (the answer, what was made ..) in one of the stores App.forgotten goes through, never under the answer's id() alone. Python's look for objects that refer to each other stops the whole app and goes through everything there is, so gc_ease puts aside what has been looked at (gc.freeze). What is put aside is still freed the moment nothing refers to it, but two objects that refer to each other stay until gc_thaw looks through everything again, once a day at most and only when nobody has pressed a key for 40 minutes, since that look does stop the app: a page should not hold itself.
- **Baseball pitch locations** arrive in ESPN's pixel grid, seen from behind the plate. x = 117 - 38.118 * pX and y = 238.78 - 27 * pZ convert MLB's feet-from-the-plate coordinates into it, and px_to_feet goes the other way, which puts ESPN's locations and MLB's measured zones on one picture.
- **Brackets** are one small model (rounds of series, each with two sides, a seed, a score and a winner) fed by a builder per league. bracket_rows() lays any of them out as a tree from the final back, matching each series to the ones whose winners it holds, so a builder may list its series in any order; a series nothing fed takes the next free slot, and a game between losers (a bronze medal game) goes under the final.
- **A league from somewhere other than ESPN** is an adapter that speaks ESPN. Every API method returns (source, [fallbacks]), a source being a URL or a Loader, a function that makes its own requests and returns ESPN-shaped JSON through the same cache and background threads. The AHL adapter turns HockeyTech's games, summaries and standings into ESPN's payloads, so every NHL screen works for the AHL unchanged. Minor League Baseball is MLB's Stats API made to speak ESPN (milb_scoreboard, milb_summary with its pitch-by-pitch plays, milb_standings and the rest), its play text put into ESPN's past tense (MILB_TENSE) so that everything that reads a play's words reads it unchanged. MODEL_LEAGUE names the league each new one follows (the WNBA the NBA, women's college basketball men's, the minors MLB, softball college baseball), like() answers "which rules?" where the code asks, and _borrow_tables() fills every per-league table the new league lacks.
- **Where Python has no curses** (Windows) or one too old for the mouse wheel (Apple's and Homebrew's Python), _vt_curses_module() stands in: the part of curses sportst uses, written as VT escape codes, with the keyboard and mouse read from the console's input records (Windows) or the terminal's escape codes (anywhere else; SPORTST_CURSES=vt tries it, SPORTST_CURSES=curses keeps the system's).
- **What each system lacks:** a date without its leading zero goes through strf(), since Windows spells %-d as %#d; Windows has no database of time zones, so zone_utc() falls back on a table of North America's, and zone_name() has the short names of its long ones; plain_output() writes UTF-8 to files and pipes there; mac_certificates() lends python.org's Python the Mac's own certificates until its own are installed, and windows_root() sends Windows to a site that Python does not trust yet, since Windows fetches a certificate only when one of its own programs meets it; program_path() finds the players where their installers leave them.
- **A sport of drivers or players** (F1, NASCAR, golf, tennis) has its tabs in SOLO_TABS and a builder for each, which returns a solo_page: the caption, the list's Lines, its picks (the row each key is on) and a detail function that draws the picked row for a width. draw_solo_tab lays the list beside its detail or, on a narrow screen, one at a time; the same builders print the one-shot modes through SoloPrinter, a stand-in for the App whose fetcher asks at once. Its data comes in through Loaders like any other source.
- **The Race styles** share one set of facts too: RcF1 and RcNascar work a weekend out as it stands at any lap (the order, the gaps, who led, the stops, the laps that made it), so the replay is the same page made again a lap on. A page (RcPage, listed in RC_PAGES) draws its shapes into two or three pictures side by side under the text; the replay moves the cars alone, as small pictures over them. RACE_SHAPES has the tracks' outlines.
- **The racing Schedule styles** share theirs as well: a season is worked out once (sked_f1_season, sked_nascar_season: a SkedSeason, every race with its track, day, state and winner) and the picked race again when an answer comes in (sked_f1_race, sked_nascar_race). A style is one class (WallPage, TourPage, ProgramPage; AroundPage is the second page) that puts words and pictures on a grid of cells; SkedPaint draws the pictures in bands off the main thread, at z -2 so that logos and photos lie over them, and lay_page shows each band's words only with its own picture. A new track is an outline in RACE_SHAPES; without one its sign is its three letters.
- **The racing Results styles** share one set of facts: F1RaceFacts and NascarRaceFacts turn each sport's sources into the same cars, laps, stops, moments and awards, so a style is written once for both. A style is a page (ResultPage, listed in RACE_PAGES): its text goes on a canvas in cells and its shapes into parts that RacePaint draws off the main thread, one picture a part under the text. TAB_STYLES lists the styles for Y and for Settings.
- **Golf's and tennis's styles** (Y) share GtFacts, which works out from the lists' own answers what there is to say (who leads and by how much, each golfer's holes against the field, a player's road through a draw, everybody's season) and keeps each part until an answer behind it changes. A page is one function a style and tab, marked with @gt_page: it takes a GtPage, writes words into its cells and lays shapes under them (GtArt), which GtPaint, ScoutPaint with more brushes, draws in bands off the main thread. Painted words are the outlines of the typeface (above), pencil letters strokes (GT_LETTERS), the courses the maps of the course pop-up. A page says what can be picked where (page.pick, page.picks), and the keys, the clicks and the wheel go by that. App.draw_gt puts one on the screen, or gives way to the lists.
- **WWE and AEW** are a stretch of the program of their own, at its end. WwWire reads the sources and keeps what it has read in one file, so that a start asks only for what is new; WwBook makes a league out of it (the shows, the matches, everybody's rating match by match, the titles, the stars) and is the one place that decides what may be told yet: a show's results are not in it before the show has been on. Each page is a class (WwPage and the ones after it) that draws from the book, WwScreen puts the page of the tab on the screen and takes its keys and clicks, and ww_list makes the same tab in words. Another league of wrestlers is an entry in LEAGUES, its shows in WW_WEEKLY, its belts and a reader of its own site.
- **A sport's own look** is an entry in LOOKS: its name, its leagues and, for each tab that has one, the key, name and words of its style, the smallest page it fits and its class. look_styles puts it first among the tab's styles and look_kept says which of them shows, and everything else goes by those two: Y, the settings, the line of hints, the i pop-up. A page of it is a LookScreen, a PgScreen that stands in the tab's place and not in front of it; it says with lay() what it shows, or why it cannot, and then the tab is as in every sport.
- **Football's look** is laid out in the cells of one page of 156 by 44 (GiPage), which GiArt scales to the window, so a page is written once for every size. GiStore keeps what its pages share: the teams of a league, their ratings (GiRates) and their players with theirs (GiMen, from the Roster's own squads). GiField is the stadium at night as one camera sees it, so what is put on the grass is given in yards. Each page is a GiScreen, whose told() gives the i pop-up only the rows whose part is on the page.
- **Baseball's look**, Ballpark, is the stretch under "baseball's own look": a page and a screen each (DiTonight and DiStove, DiBoard, DiCenter, DiDuel, DiCard, DiTools, DiPlays, DiRace, DiOctober, DiTop, DiWindow, DiDugout, and DiNine for the Roster). A page is laid out in the dots of one sheet of 1714 by 968 (DiPage) and stretched to the window; its headings are painted, the terminal's own letters stand in the heads and in sentences alone. DiCam sees the park from behind the plate, DiGround has the measures of a league's field. DiDesk keeps what the pages share: the clubs, the ratings (di_rate, di_curve), a game's digest (di_digest), the prizes, a season's days, the stills.
- **Hockey's own look** is a class a page (HgHome, HgScout, HgBox, HgTape, HgLamp, HgLine and HgField, HgBets, HgRink and HgAhead, HgChange), each but the Roster's with a screen that takes its keys and clicks, in one stretch under "hockey's own look"; LOOKS["hockey"] says which tab gets which. They draw from the facts the other styles work out (ScoutFacts, BxNight, PlFacts, the betting slate, the Cut Line's), so a number is the same in both. HgPage has what they share: the slanted plates, the letters that lean, the boards and the glass, and a player cut out of a photo (hg_cut, hg_face), which is kept on disk.
- **Basketball's own look**, Hardwood, is made the same way, in the stretch under "basketball's own look": a page and a screen each (HwHome, HwBoard, HwScout, HwBox, HwWeigh, HwPlays, HwCenter, HwTable, HwRoster, HwStats, HwRanks; HwRoad2 and HwCrown for the Playoffs, HwBets and HwBetsOver for Betting, further down). A page is laid out in the pixels of one window (HwPage) and fitted to any other; HwPaint paints it, the arena and its floor (HwHall, HwEye) once for a size and two teams. HwTeams, HwSide and HwNight rate a league's teams, a team's players and one game, each of them out of what Team Select, the player card and Out of 99 work out.
- **The Rafters** (Favorites) turns every favorite into one kind of record, whatever its sport: raf_team, raf_driver, raf_racer, raf_player and raf_nation each read the answers the other tabs ask for too, so a new league of teams needs nothing here but its name in the order a season is counted in (RAF_ENDS, RAF_BEGINS) and its rounds' names in RAF_ROUNDS. raf_wall lays your teams out and raf_choose the teams to add (raf_teams and its like make its pages), on golf's and tennis's GtPage and painter. RafHeld keeps the records from one frame to the next, each until an answer behind it changes; an answer that cannot be read costs its team its numbers, not the page.
- **The Control Room** (Settings) has every row of SETTING_GROUPS on its desk. A new setting is its row there, with `say`, the sentence on the prompter, and its key in RM_PANELS and on that panel of RmDesk (until then it comes after the rest, under MORE SETTINGS); a tab's new style is a name on its row of RM_SWITCHER. rm_idle() says where a setting does nothing, from the tables the rest of the app goes by. RmFacts reads how everything stands, RmDesk lays the desk out, RmWall and RmScene the two monitors, RmSide the prompter and the rack, all painted off the main thread as the pages above are. RM_SHOT_BUNDLE holds the small pictures of sportst's own pages, a set a sport.
- **Olympic sports** are generated from OLYMPIC_GAMES: each sport of each Games becomes a LEAGUES entry like owg2026.hockey-m, so a new Games is one entry there. ESPN tournaments carry their ESPN path; the rest are read from Wikipedia by title ("Luge at the 2030 Winter Olympics"), with WIKI_SPORT_PAGES for sports that share a page.

## 23. License, credits and disclaimers

### License

sportst is free and open source under the MIT License:

```
MIT License

Copyright (c) 2026 BravoDeltaThr33

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

The license covers sportst's own code and text. It does not cover the data, logos, clips or pages sportst shows, which belong to the people who publish them, nor five of the things from others that come inside it: the photos of the Game Center's footballs, the golf courses' maps, the race tracks' outlines, the logos and photos on the Control Room's small pictures, and the typeface of its painted words (below).

### Credits

sportst's own code and text are under the MIT License above. Everything else it shows belongs to others, credited here; the same list is in the app, under Settings → About sportst → Credits.

**As it runs.** Each copy asks for these itself, from your computer, as you use it (section 20 lists every host). It keeps a cache on your computer and passes none of it on.

| Whose | What sportst shows | Credit and terms |
| --- | --- | --- |
| ESPN | scores, box scores, plays, stats, standings, schedules, rankings, news and betting lines for most leagues; golf's leaderboards, tennis's draws and F1's weekends; team logos, flags and the photos of players, drivers, golfers and tennis players | © ESPN Enterprises, Inc.; [ESPN's terms of use](https://disneytermsofuse.com/english/) apply |
| MLB | MLB's and Minor League Baseball's games, numbers, clips and stills of them, and its players' photos; Statcast's numbers of the teams and the players, from Baseball Savant; the Minor League teams' logos | © MLB Advanced Media, L.P.: [individual, non-commercial, non-bulk use only](http://gdx.mlb.com/components/copyright.txt) |
| The NHL | the bracket, the goals' clips, the three stars and their headshots, the teams' numbers, NHL Edge's among them | © NHL |
| The AHL | everything AHL, from its HockeyTech service; the teams' logos from LeagueStat | © American Hockey League |
| NCAA.com | college baseball's, softball's and hockey's team numbers, football's red zone, D1Baseball.com's top 25, basketball's NET and the men's bracket, baseball's and softball's RPI and college hockey's box scores, through [ncaa-api](https://github.com/henrygd/ncaa-api) | © NCAA; ncaa-api is open source (MIT License, © 2024 henrygd) |
| College Hockey News | college hockey's standings, the NPI, KRACH, box scores, team numbers, rosters and the players' photos | © College Hockey News |
| MLS | its players and their photos | © Major League Soccer |
| The NWSL | its players' photos | © National Women's Soccer League |
| The Premier League | its clubs' squads and the players' photos | © The Premier League |
| Formula 1 | the drivers' photos and the teams' cars | © Formula One World Championship Limited; F1, FORMULA 1 and related marks are trade marks of Formula One Licensing B.V. |
| [Jolpica F1](https://github.com/jolpica/jolpica-f1) | F1's calendar, results, standings, pit stops and who has won where | data under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/): non-commercial use, with credit |
| [OpenF1](https://openf1.org) | F1's session times, every lap, the tyres and race control's messages | data under CC BY-NC-SA 4.0: non-commercial use |
| [MultiViewer](https://multiviewer.app) | the shapes of F1's circuits | © MultiViewer |
| NASCAR | the schedules, results, live timing, laps, pit stops, points and loop data | © NASCAR |
| The PGA Tour | its golfers' numbers of the season | © PGA TOUR, Inc. |
| WWE | its roster, champions, calendar and what it writes of its shows; the wrestlers' portraits, the clips' addresses and its shows' logos | © World Wrestling Entertainment, LLC; the names, belts and logos are its trademarks |
| AEW | its roster, champions, events, news and results; the wrestlers' portraits, cut out of their wall by sportst | © All Elite Wrestling, LLC; the names, belts and logos are its trademarks |
| [Pro Wrestling Wiki](https://prowrestling.fandom.com) | WWE's and AEW's cards, results, tournaments, reigns and the wrestlers' facts; the pictures of the belts and of AEW's logos | text under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/), by the authors in each page's history; the belts and the logos are the leagues' |
| [TVmaze](https://www.tvmaze.com) | when the wrestling shows are on, and where | data by TVmaze.com, under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| Action Network | the sportsbooks' lines and the public's bets | © Action Network |
| Kalshi | the prediction markets' prices | © Kalshi |
| [Bart Torvik](https://barttorvik.com) | college basketball's game projections (T-Rank) | © Bart Torvik |
| [MoneyPuck](https://moneypuck.com) | the NHL teams' expected goals, high-danger shots and goals saved, and its players' hits, blocks, takeaways and expected goals | data from MoneyPuck.com: [free for non-commercial use, with credit](https://moneypuck.com/data.htm) |
| [American Soccer Analysis](https://www.americansocceranalysis.com) | MLS's and the NWSL's teams' expected goals and points | © American Soccer Analysis |
| [nflverse](https://github.com/nflverse/nfldata) | the NFL's final scores, for sportst's own team ratings, and its teams' and players' advanced numbers, some of them charted by Pro Football Reference | Lee Sharpe's games file in nflverse's nfldata, and [nflverse-data](https://github.com/nflverse/nflverse-data)'s files, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [Open-Meteo](https://open-meteo.com) | the weather forecast at a game's venue, and where its town is | [Weather data by Open-Meteo.com](https://open-meteo.com/), under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), free for non-commercial use; the towns from [GeoNames](https://www.geonames.org), under CC BY 4.0 |
| Wikipedia | Olympic results; careers; tournaments', races' and venues' stories and facts, shortened, under a Wikipedia label | text under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), by the authors in each article's history |
| Wikimedia Commons | bowl logos, caps' marks, circuit maps, tracks, cars, venues, race logos, some portraits and the Olympic medalists' photos | each picture's licence and author are on its own file page (on Commons or Wikipedia); some logos are not free and belong to their owners |
| Tennis photos | the photos in tennis's styles of 62 players ESPN has none of, cut out by sportst | from Wikimedia Commons: 29 by Hameltion, 17 by si.robi, two each by Kuberzog and Nuță Lucian, and by BugWarp, Crosscourt View, Daniel Cooper, Karney Hatch, Mideal, Navin75, Peter Arnold, SaidSimmons and Skyscraper2010, under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/) or [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/); by Raffaele Di Buono and the Philippine Sports Commission, free of any |
| [SportsLogos.Net](https://www.sportslogos.net) | college basketball's and college hockey's retro logos, the schools' marks from their past | Credit: Chris Creamer's SportsLogos.Net, [www.sportslogos.net](https://www.sportslogos.net); shown for personal, non-commercial reference, as the site allows; the logos are the schools' trademarks |
| The CFP | the College Football Playoff's mark, its title game's logo and a photo of its trophy, in college football's bracket and on its champion's stage (the photo not asked for when you keep your own) | from Wikimedia Commons: the trophy's [photo](https://commons.wikimedia.org/wiki/File:2019_CFP_-_trophy_on_the_sidelines_(crop).jpg) by Legoktm, under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), cut out by sportst; the mark and the logo are the College Football Playoff's trademarks |
| [OpenStreetMap](https://www.openstreetmap.org/copyright) | where a golf course is (Nominatim) and its ground (Overpass, at overpass-api.de or maps.mail.ru), for its map | map data © OpenStreetMap contributors, under the [Open Database Licence 1.0](https://opendatacommons.org/licenses/odbl/1-0/) |
| YouTube | the NFL's, the AHL's, WWE's and AEW's channels' feeds, for clips | the videos belong to the channels that post them |
| Polls | the AP's, the coaches', USCHO's, D1Baseball.com's and the rest, as ESPN and NCAA.com list them | they belong to whoever publishes them |

**Inside sportst.** The only parts of the `sportst` file that are not its own, and not under its MIT License:

- **The footballs:** the Game Center's 12 photos of Wilson footballs: the NFL's, the NCAA's, and the SEC's, the Big Ten's, the Big 12's, the ACC's, the Pac-12's, the American's, Conference USA's, the MAC's, the Mountain West's and the Sun Belt's. The photos belong to their photographers, and Wilson's and the leagues' and conferences' names and marks are their trademarks; they are shown only to say which ball is in play.
- **The golf courses:** the 2026 and 2027 PGA Tour seasons' course maps, with their names, places, pars and yards from ESPN and Wikipedia. Map data © OpenStreetMap contributors, packed under the [Open Database Licence 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
- **The race tracks:** the outlines of F1's circuits and NASCAR's tracks, as they were in December 2026. F1's are after MultiViewer's; NASCAR's are © OpenStreetMap contributors, packed under the Open Database Licence 1.0; San Diego's is after a [map](https://commons.wikimedia.org/wiki/File:Coronado_Street_Course_2026.png) by WL2392, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), and St. Petersburg's after [one](https://commons.wikimedia.org/wiki/File:St._Petersburg_street_%26_airport_racing_circuit.svg) by Will Pittenger, [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/), and these two outlines are under the same licences.
- **The Control Room's pictures:** the small pictures of sportst's own pages on the Settings tab's monitors, as they were in December 2026. The logos on them are their teams', leagues' and races' trademarks; the players' photos are © ESPN and The Premier League, the F1 drivers' and cars' © Formula One World Championship Limited, the numbers off the NASCAR cars © NASCAR, and the golf course's map © OpenStreetMap contributors, under the Open Database Licence 1.0. They are shown only to say what a setting looks like.
- **The lettering:** the typeface of every painted word and number, [Anybody](https://github.com/Etcetera-Type-Co/Anybody), by the Etcetera Type Company: the outlines of its letters in six cuts, a few signs moved up to stand in the middle of a line. Copyright 2020 The Anybody Project Authors, under the [SIL Open Font License 1.1](https://openfontlicense.org), which stands in the file beside the outlines; whatever is made from them stays under it.
- **The maps in lamps:** the world, Europe and the United States on racing's Schedule, made with [Natural Earth](https://www.naturalearthdata.com) and the US Census Bureau's state boundaries, both in the public domain.

**In the screenshots.** The pictures in `screenshots/` that are someone else's:

| Screenshot | Picture | Credit |
| --- | --- | --- |
| nascar-driver-profile.png | Kyle Larson's No. 5 car at Las Vegas, 2025 | [photo](https://commons.wikimedia.org/wiki/File:Kyle_Larson_5_Las_Vegas_2025.jpg) by TaurusEmerald, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), scaled down; his headshot © ESPN |
| nascar-car.png | Kyle Larson's No. 5 car at Las Vegas, 2025 | [photo](https://commons.wikimedia.org/wiki/File:Kyle_Larson_5_Las_Vegas_2025.jpg) by TaurusEmerald, CC BY-SA 4.0, scaled down |
| f1-race-weekend.png | the Yas Marina Circuit's map | [map](https://commons.wikimedia.org/wiki/File:Yas_Marina_Circuit.png) by Anthony Alessio Tralongo, CC BY-SA 4.0, scaled down |
| tennis-tournament.png | the arena at the 2021 ATP Finals | [photo](https://commons.wikimedia.org/wiki/File:ATP_Finals_2021,_Medvedev_vs_Zverev_%28Italy,_2021%29.png) by Bruce The Deus, CC BY-SA 4.0, scaled down |
| f1-circuit-map.png | the Yas Marina Circuit's map | [map](https://commons.wikimedia.org/wiki/File:Yas_Marina_Circuit.png) by Anthony Alessio Tralongo, CC BY-SA 4.0, scaled down and set on a light plate |
| f1-schedule-neon-wall.png | Lando Norris, Max Verstappen and Isack Hadjar; Brazil's flag | the photos © Formula One World Championship Limited, the flag from ESPN |
| nascar-schedule.png | the NASCAR Season Finale 400's logo; Ryan Blaney's headshot | the logo from English Wikipedia ([the race's](https://en.wikipedia.org/wiki/File:NASCAR_Season_Finale_400_logo.png)), not free: it belongs to its owner; the headshot © ESPN |
| f1-schedule-race-program.png | George Russell, Kimi Antonelli and Charles Leclerc; Australia's flag | the photos © Formula One World Championship Limited, the flag from ESPN |
| nascar-track-map.png | Darlington Raceway's outline | drawn by sportst from map data © OpenStreetMap contributors (Open Database Licence 1.0) |
| f1-driver-profile.png | Kimi Antonelli's photo and Mercedes' car | © Formula One World Championship Limited |
| race-victory-lane.png, race-lap-chart.png, race-finishing-order.png, standings-paddock.png | the drivers' pictures and the teams' cars | © Formula One World Championship Limited |
| race-trackside.png | the numbers off the cars' doors; the track's outline | © NASCAR; Ryan Blaney's headshot © ESPN; map data © OpenStreetMap contributors (Open Database Licence 1.0) |
| racing-results-photo-finish.png, racing-results-pylon.png, f1-results.png | the drivers' pictures and the teams' cars | © Formula One World Championship Limited |
| nascar-results.png, racing-results-big-board.png | the numbers off the cars' doors | © NASCAR; the Cup drivers' headshots © ESPN |
| golf-courses.png | the season's courses | drawn by sportst from map data © OpenStreetMap contributors (Open Database Licence 1.0) |
| tennis-match.png | the photos of Ben Shelton, Alejandro Tabilo, Alexander Blockx, Luciano Darderi and Quentin Halys | [Shelton's](https://commons.wikimedia.org/wiki/File:Ben_Shelton,_media_conference,_Swiss_Indoors_Basel_2025_%28cropped%29.jpg) by Peter Arnold, [Tabilo's](https://commons.wikimedia.org/wiki/File:Alejandro_Tabilo_-_Roland-Garros_2025_%28cropped%29.jpg) by Kuberzog and [Blockx's](https://commons.wikimedia.org/wiki/File:Alexander_Blockx_Cincinnati_Open_2026_%28cropped%29.jpg) by Navin75, cropped by Kacir, CC BY-SA 4.0; [Darderi's](https://commons.wikimedia.org/wiki/File:Darderi_RGQ23_%2852944097003%29.jpg) and [Halys's](https://commons.wikimedia.org/wiki/File:Halys_BOR22_%2852084206029%29.jpg) by si.robi, [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/); each cut out and scaled down |
| tennis-court.png | the photos of Arthur Fery and Flavio Cobolli | [Fery's](https://commons.wikimedia.org/wiki/File:Fery_WMQ22_%2813%29_%2852191184348%29.jpg) and [Cobolli's](https://commons.wikimedia.org/wiki/File:Cobolli_RGQ23_%2852944096963%29.jpg) by si.robi, CC BY-SA 2.0, cut out and scaled down |
| tennis-every-court.png | the photos of Arthur Fery, Flavio Cobolli, Jiří Lehečka and Ben Shelton | Fery's and Cobolli's as in tennis-court.png and [Lehečka's](https://commons.wikimedia.org/wiki/File:Lehecka_MCM23_%285%29_%2852883527310%29.jpg) by si.robi, CC BY-SA 2.0; Shelton's as in tennis-match.png by Peter Arnold, CC BY-SA 4.0; each cut out and scaled down; the flags from ESPN |
| olympics-medal-night.png, 14-olympics-event-center.png | the photos of Franjo von Allmen, Giovanni Franzoni and Dominik Paris | [von Allmen's](https://commons.wikimedia.org/wiki/File:Franjo_von_Allmen_%28SUI%29_-_Bormio_-_Alpine_skiing_at_the_2026_Winter_Olympics_%E2%80%93_Men%27s_downhill_-_13_%28cropped%29.jpg) by Dispe, cropped by Rhadamante, [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/); [Franzoni's](https://commons.wikimedia.org/wiki/File:Giovanni_Franzoni.jpg) by Vale93b, CC BY-SA 4.0; [Paris's](https://commons.wikimedia.org/wiki/File:Dominik_Paris_%28Milan_2014%29.JPG) by Vale93b, [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/); each cut to the head and shoulders and scaled down; the flags from ESPN |
| olympics-medals.png, golf-hole-by-hole.png | the nations' flags | from ESPN |
| golf-course-map.png | the course's map | drawn by sportst from map data © OpenStreetMap contributors (Open Database Licence 1.0) |
| favorites-rafters.png, favorites-driver.png | the photos of Kimi Antonelli, Kyle Larson, Scottie Scheffler and Coco Gauff; Norway's flag | Antonelli's © Formula One World Championship Limited, the others' © ESPN, the flag from ESPN |
| game-center-football.png | the ball beside the score | a photo of a Wilson football (The footballs, above); the headshots and logos © ESPN |
| wwe-match-card.png, wwe-match-report.png, wwe-the-road.png, wwe-ringside.png, wwe-pick-your-corner.png | the wrestlers' portraits, the shows' logos and the belts | © World Wrestling Entertainment, LLC; the belts' pictures from the [Pro Wrestling Wiki](https://prowrestling.fandom.com) |
| aew-face-to-face.png, aew-champions.png, aew-spotlight.png, aew-showtime.png | the wrestlers' portraits, the shows' logos and the belts | © All Elite Wrestling, LLC; the belts' and the logos' pictures from the Pro Wrestling Wiki |
| hockey-intermission.png | the two AHL teams' logos | from LeagueStat, © American Hockey League; the logos are their teams' trademarks |
| baseball-tonight.png, baseball-out-of-town-board.png, baseball-pitching-duel.png, baseball-lineup-card.png, baseball-five-tools.png, baseball-pitch-by-pitch.png, baseball-dugout.png, baseball-starting-nine.png, baseball-october.png | the ballparks' photos and the stills of the clips | © MLB Advanced Media, L.P. |
| minors-september.png | the Minor League clubs' logos | from MLB, © MLB Advanced Media, L.P.; the logos are their clubs' trademarks |
| basketball-rankings.png | the schools' old marks | from [SportsLogos.Net](https://www.sportslogos.net); the marks are the schools' trademarks; the headshot © ESPN |
| the others | team logos, and the headshots of players, golfers and tennis players | © ESPN; the logos are their teams', leagues' and conferences' trademarks |

The rest of every screenshot - the courts, rinks, diamonds and charts, Kim and the wordmark - sportst draws itself.

**With thanks.** Python (Python Software Foundation License) runs sportst, with its standard library and your system's curses; mpv, FFmpeg, VLC and yt-dlp play the clips where they are installed; Kovid Goyal's graphics protocol draws the pictures in Kitty, Ghostty and WezTerm. None of them comes inside sportst. The Windows download bundles WezTerm, Microsoft's ConPTY and Python's embeddable package with sportst; their licences are in its NOTICE.txt.

### Not affiliated with anyone

sportst is an independent hobby project, made for fun and given away free. It is not affiliated with, endorsed by or sponsored by ESPN, ABC, CBS, NBC, Disney, the NFL, the NCAA, the College Football Playoff, the NBA, the WNBA, the NHL, the AHL, Major League Baseball, Major League Soccer, the NWSL, the Premier League, Formula 1, NASCAR, the PGA Tour, the ATP, the WTA, WWE, All Elite Wrestling, the International Olympic Committee, Wilson, any team, conference or network, or any of the data sources in section 20 (Action Network, Kalshi, HockeyTech, NCAA.com, College Hockey News, Jolpica, OpenF1, MultiViewer, OpenStreetMap, YouTube, Wikipedia and the rest). Team, league, network and company names, logos and colours are trademarks of their owners and are used only to say which team, league or source something is. The ESPN, ABC, CBS and NBC colour schemes are tributes to the look of classic sports broadcasts, not those networks' own designs, and the team themes are colour palettes in a team's colours, not the team's own designs.

### The data is theirs

sportst does not host or resell anyone's data. It ships with no scores, stats, odds or clips: each copy asks the public sources itself, from your own computer, as you use it, and keeps only a small cache on that computer (section 2). Six things come inside it. The Game Center's footballs are photos of real Wilson balls bearing the NFL's, the NCAA's and the conferences' marks; the balls, the photos and the marks belong to their owners, none of whom is connected with sportst, and they are there only to show which ball is in play. The PGA Tour's courses, their maps from OpenStreetMap and their facts (names, places, pars and yards), come inside it so that a course's pop-up opens without a wait. The maps are © OpenStreetMap contributors and stay under the Open Database Licence (opendatacommons.org/licenses/odbl/1-0/), which lets anyone use them as long as they credit OpenStreetMap and keep any database made from them under the same licence. The race tracks' outlines come inside it too, so that a track is there at once: whose they are is under Credits, above. So do the maps of the world and the United States on racing's Schedule, which are in the public domain, and the Control Room's small pictures of sportst's own pages, with the logos and photos that were on them that day (Credits, above). The typeface of the painted words is under the SIL Open Font License, which lets anyone use it and pass it on, but not sell it by itself. Each source's own terms of use apply to that use; please respect them, and do not use sportst to republish their data or for anything commercial. Clips play or open from their own sites (ESPN, MLB, the NHL, YouTube) exactly as they are published there; sportst never downloads or redistributes them.

### No guarantees

Scores, stats, schedules, lines and odds come from third parties and can be late, incomplete or wrong. Do not rely on sportst for anything that matters.

### Betting

The value picks, projections and Ask Kim are statistical estimates for entertainment. They are not betting, financial or professional advice, and nobody involved with sportst is responsible for any bet you place or any money you lose. sportst cannot place bets and has no relationship with any sportsbook or market: no affiliate links, no sponsorships, nothing paid. Bet only where sports betting is legal for you and you are of legal age, and only what you can afford to lose. If gambling stops being fun, call or text 1-800-GAMBLER.

### Ask Kim

Kim is a parody character, played for laughs. He does not represent, and is not endorsed by, any real person, government or organisation, and his picks are sportst's model wearing a costume.

### Something of yours?

If you own something sportst shows or names and would like it changed or removed, open an issue on the GitHub repository and it will be looked at promptly.
