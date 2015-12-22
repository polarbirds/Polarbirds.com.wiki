# Cruncher
A stat-tracker for use with any game.

## Phase 1
Create a way to store stats and display them in fancy ways.
Game-definitions are stored as "formulas". These formulas consist of stats.
Stats are basically just numbers with a low and high cap, and a set increment-value.
Game-matches consist of one of these formulas. So when we create the web-app, we know what stats to show the players.

### Features
Display-pages(pages where the user views information regarding for example a profile or game):
+ playerprofile
+ game (match)
+ formula


## Phase 2
Create a (web)app where you can host and join games. When a game is finished the data from the match is automagically added to the database.

## App-Planning (old)
How it is supposed to work:
- When a user enters the site they are treated to a menu with two buttons. One says "Host" and the other says "Play".
- The hosting player logs in on the tracker and presses "Host", he then receives a game ID(random hex-value or number etc.) that he tells the players. 
- All the players(including the host, if he is playing) enter the site and press "Play". They are then prompted to enter the game ID they received from the host. They are now registered with the host as players. The Host computer has an option to "Lock players", this can be toggled on and off at any time, if it is enabled no players are allowed to join(or leave(?)).
- The players are now treated to a new screen, which contains all stats they need in the Munchkin-game.
- The host PC will also show a new screen, with an overview of all the entered players. Every player has different stats, which only they can edit on their phone. Every time a player updates a stat, the host PC also updates their stat on the overview.