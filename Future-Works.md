Team 4 has implemented an MVP version of Mafia where the whole game is playable. However, we believe there are many possibilities to expand on what is currently offered. We have added these as Issues under the `future work` label but they are also listed on this page for ease of viewing.

# Possible Frontend Additions
1. Chatbox - So that players can chat while in the pre-game lobby as well as during the game
2. Personalisation - Players could select avatars/skins/colours instead of just all being the same coloured circle
3. Game Settings - There is currently a settings modal however the sliders don't have any functionality. Possible settings offered can be explored e.g. Sound, Dark/Light Mode etc.
4. Improve Styling - The game design could be MASSIVELY overhauled to look better. Team 4 just sucked at designing :) 
5. Make the game responsive - The game is not responsive at all and is only really playable on large screens.
6. Add lobby settings - Role Configs, Timer Configs etc.
7. Have a way for players to confirm their votes
8. Have a way of dealing with tie votes (like if two mafia vote for different people, what happens?)
9. Have some way to switch between pointing to localhost or heroku without having to comment out code (run in dev mode vs production mode)
10. More/Better animations


# Possible Backend Additions
1. Pull out user config values so it can be used as settings
2. Pull out things like divisor values into env variables/things you can set via Heroku or even integer feature flags
3. Get the timer to finish early if everyone has voted (this will also need a means on the frontend for players to confirm their votes)
4. Deal with client disconnection (assume that they are dead and recheck win condition)
5. The first element in the array is the host in the Lobby -- a better way to store this?
6. Logging/statistics of players
7. Linking to a database to store data and for authentication purposes

# Possible Overall Additions
1. 5-15 variable lobby size
2. Role counts settings 
3. Add more other roles into the game if possible
4. Add other modes (e.g. One-Night instead of Multi-Night)
5. Addition of background music and sound settings
6. Addition of a voice chat
7. Become the new Among Us 

