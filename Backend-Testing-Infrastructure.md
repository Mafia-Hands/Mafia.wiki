Backend testing is split up into 2 sections: integration tests and unit tests.

Tests can be executed using `npm test` in the backend directory. They are also automatically run on every pull request, to ensure that the game still functions correctly before any code is merged.

# Unit Tests

The unit tests aim to test functionalities of the program in isolation. This includes tests for voting events, lobby admin events (i.e. joining, creating lobbies), and events related to game state changes.



For unit tests, a mock component is included to allow for the creation and modification of a mock mafia game, to set up an optimal pre-test state for each test case.

## Mafia Game Mock

The mock game component can be found at `backend/test/mocks/MafiaGameMock.js`. This has several functions that can be called to create and modify the mock game's state.
- `createMafiaGameWithOnePlayerMock`: initialises the mock game, and adds a single player to the game. Returns a JSON object showing the various room elements, such as `roomID`, `mafiaGame`, `hostPlayer` and `socketIOServer`.
- `addPlayer`: adds a single new player to a game. The game's room ID needs to be passed to this function.
- `addPlayers`: same as addPlayer, but takes a list of players to add as input, instead of a single player.
- `addMafiaVote`: adds a vote from a mafia player to another player in the specified game.
- `addTrialVote`: adds votes for killing off players during a trial.
- `addDayVote`: adds a vote from a player to another player, when voting to put people on trial.
- `switchHostPlayer`: switches the player from the test client socket to another player. Allows a single socket to take the role of multiple different players.

## Other notes
* When mocking players for a mock Mafia Game, if you want a particular game over outcome, be sure to create enough players and specific roles to satisfy the logic in `Room.js`'s `getWinningRole`.
* 🐛🐛 **BUG**: When using the mock `MafiaGameMock`, and first creating the `MafiaGame` mock with `createMafiaGameWithOnePlayerMock`, we create a `hostPlayer` and assign that to the current socket. However, we do not actually add the player to the room's `players` array. This means that for the unit tests, we don't actually take into account this `hostPlayer` when, for instance, we are calculating votes. See [Issue #275](https://github.com/Mafia-Hands/Mafia/issues/275) for more details.

# Integration Tests

Integration tests aim to run through a combination of events in continuation. This is to ensure that the game flows correctly, and that the order of events and updates is correct.

`IntegrationTestHelpers` contains very helpful functions that can help you set up various functionality for your integration test.