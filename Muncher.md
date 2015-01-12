# Muncher
A game-tracker for the board/card-game Munchkin.

## Planning
How it is supposed to work:
1. When a user enters the site they are treated to a menu with two buttons. One says "Host" and the other says "Play".
2. The hosting player logs in on the tracker and presses "Host", he then receives a game ID(random hex-value or similar) that he tells the players. 
3. All the players(including the host, if he is playing) enter the site and press "Play". They are then prompted to enter the game ID they received from the host. They are now registered with the host as players. The Host computer has an option to "Lock down" players, this can be toggled on and off at any time, if it is enabled no players are allowed to join(or leave(?)).
4. The players are now treated to a new screen, which contains all stats they need in the Munchkin-game.
5. The host PC will also show a new screen, with an overview of all the entered players. Every player has different stats, which only they can edit on their phone. Every time a player updates a stat, the host PC also updates their stat on the overview.

### Features
Two separate web-applications(potentially also app for android), one for the host and one for the player. Both of these should be both phone- and computer- friendly. 

Potential features
Turning this into something anyone can use, by letting the host log in as an "organization"(for example our's would be Polarbirds).