# Rules of Mafia
The Mafia game has different versions and we implemented two versions: **One-night version** and **Multi-night version**.

## Multi-night version
**Number of players:** 6 players

**Roles:** 1 Mafia, 1 Detective, 1 Medic, 1 Jester, and 2 Civilians

**Game flow:**
1. At Night, Mafia will choose someone to kill, Detective will choose someone to check if the player is a Mafia or not,
Medic will decide who life to save that night.
2. Jester and Civilians do not wake up at night
3. Jester try to commit suicide and all players need to stop that
4. Civilians are powerless and need to fight for their life during the Day time - convince everyone else that they are not Mafia.

**Win conditions:**
1. Mafia wins if a non-mafia gets killed in the voting phase
2. Civilians wins if a mafia gets killed in the voting phase
3. Jester wins if themselves gets killed in the voting phase
4. Mafia wins if Mafia has an equal number of non-mafia
5. Civilians wins if all Mafias are killed

### Determining the number of players
The idealized final version of the game would accommodate for a flexible 5-15 players. To calculate the roles for the players:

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