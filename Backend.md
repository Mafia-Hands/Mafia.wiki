## Backend Overview

The Backend for this project uses Node.js and deploys on Heroku servers. 

### Folder Structure
```
src/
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
`./Events/` contains files for each event type including: GameStartEvents, LobbyEvents, NightTimeVoteEvents, VoteEvents, and GameStateEvents.   
`./Test/` contains the unit and integration tests for the backend codebase

### Backend Events

`index.js begins the connection and ensures that any events sent throughout the duration of the game are caught and handled.`



### Backend testing 

Backend testing is split up into 2 main sections: 
1. unit testing
2. integration testing involving mocks

These tests are further detailed on the [Backend-Testing-Infrastructure page](https://github.com/Mafia-Hands/Mafia/wiki/Backend-Testing-Infrastructure)

## Backend server deployment
The Backend server is currently deployed on Heroku. 
Further details are on the [DevOps page](https://github.com/Mafia-Hands/Mafia/wiki/DevOps:-Continuous-Testing-and-Continuous-Deployment#continuous-deployment-with-heroku)
