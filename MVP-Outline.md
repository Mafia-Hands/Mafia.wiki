Modifications made for the MVP
* Fixed number of players (6): 1 Mafia, 1 Jester, 1 Detective, 1 Medic, 2 Civilians
    * This meant that there were no need to implement logic for dealing with who to kill if we had multiple mafia, etc.
* Voting does not end until the timer runs out.
* If there is a tie vote for Mafia, Detective, and during the discussion and trial time, then the first player in the array will be killed.
* No in-game chat

Assumptions made
* No client disconnects during the game