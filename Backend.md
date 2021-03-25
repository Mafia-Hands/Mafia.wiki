## Backend Overview

The Backend for this project uses Node.js and deploys on Heroku servers. 

### Folder Structure
```
Backend/
├─ Domain/
├─── DTO/
├─── Enum/
├─ Events/
├─── GameStateEvents/
├─ Test/
├─── integration/
├─── mocks/
├─── unit/

```
`./Domain/` contains the domain model objects, data transfer objects and the Enum types use thorughout the codebase.  
`./Events/` contains all events used to control the mafia game 
`./Test/` contains the unit and integration tests for the backend codebase

### Backend Events

The flow of the Mafia game is controlled by events that are stored in the `Backend/Events` folder. These events include: GameStartEvents, LobbyEvents, NightTimeVoteEvents, VoteEvents, and GameStateEvents.

`index.js` begins the connection and ensures that any events sent throughout the duration of the game are caught and handled.

To add additional events types, the event type and required logic must be created and added within the 'Events' folder.
The event must then be imported into the `index.js` file and the loaded into in the `io.on` method.

```
// Listen for a "connection" event for incoming sockets.
io.on('connection', (socket) => {
```

Events are caught and handled through the use of sockets which are further explained on the the [Socket.IO Internal API page](https://github.com/Mafia-Hands/Mafia/wiki/Socket.IO-Internal-API) and the [Socket.IO examples page](https://github.com/Mafia-Hands/Mafia/wiki/Socket.io-Examples)

### Backend testing 

Backend testing is split up into 2 main sections: 
1. unit testing involving mocks
2. integration testing

These tests are further detailed on the [Backend-Testing-Infrastructure page](https://github.com/Mafia-Hands/Mafia/wiki/Backend-Testing-Infrastructure)

## Backend server deployment
The Backend server is currently deployed on Heroku. 
Further details are on the [DevOps page](https://github.com/Mafia-Hands/Mafia/wiki/DevOps:-Continuous-Testing-and-Continuous-Deployment#continuous-deployment-with-heroku)
