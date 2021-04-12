# Rules of Mafia
There are many versions of Mafia but we have chosen to implement the classic Multi-Night version.

## Multi-night version
**Number of players:** 6-15 players

**Roles:** 

There are a number of possible roles that a player can be. Players are randomly assigned one of these roles at the start of each game. The number of players with each role is [calculated](https://github.com/Mafia-Hands/Mafia/wiki/Game-Rules/#determining-roles-based-on-the-number-of-players) based on the total number of players in the game session.
- Mafia - work together with other Mafia to kill other Town Members without being caught
- Detective - investigate other Town Members to determine whether or not they are Mafia
- Medic - save Town Members from being killed by Mafia during the night
- Jester - convince the other Town Members to kill you in a Trial during the day
- Civilians - work together with other Town Members to vote all Mafia out in Trials during the day

**Game flow:**
1. At Night, Mafia will choose someone to kill, Detective will choose someone to check if the player is a Mafia or not,
Medic will decide who life to save that night.
2. The Jester and Civilians do not wake up at night
3. During the day, Town Members can nominate someone to kill during the Trial phase.
4. The Jester must convince Town Members to kill them during the Trial.
5. When a player is on Trial, players can either vote to kill them, abstain, or choose not to vote at all.
5. Once the Trial is complete, day turns to night and the cycle continues.

**Win conditions:**
1. Jesters wins if they get killed in a Trial.
2. Mafia win if the number of Mafia remaining is greater than or equal to the number of good Town Members remaining.
3. Civilians win if all Mafia members are killed.

The win condition is checked at the end of night time and at the end of trial time as well. Code that checks for this resides in `Room.js`, in `getWinningRole`

### Determining roles based on the number of players
The game accommodates for a flexible 6-15 players. To calculate the roles for the players:

**Mafia**
The calculation for the number of mafia differs depending on the number of players. Below a certain threshold `11`, that being the number of players, the number of mafia can be determined by: `numOfPlayers / 6`. Above the threshold would be `numOfPlayers / 10`.

**Detective**
`numOfPlayers / 10`

**Medics**
`numOfPlayers / 10`

**Jester**
`numOfPlayers / 14`

**Civilians**
This would be the `numOfPlayers` minus all the other allocated roles.

These calculations are rounded up, and can have different thresholds and divisors. These can be adjusted in the project `config.json` file.