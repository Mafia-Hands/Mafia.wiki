# Architecture
The architecture of our Mafia game is relatively simple. The frontend is a React app, which uses Socket.IO (websocket served over Express) to communicate in real-time with the NodeJS backend. Both frontend and backend are hosted on Heroku servers.

![Architecture Diagram](https://drive.google.com/uc?export=view&id=18xx_W1lrB1FymvZhJHu_n_9QwS88xpkw)

![File Diagram](https://drive.google.com/uc?export=view&id=1ZhSljFm0yKAXvjb6poPZnW60f9Hblt0O)


### On Start-Up
When the end-user navigates to [the entry endpoint](https://mafia-hands-frontend-cd.herokuapp.com/), the frontend will display the `HomePage` component back to the user. When the user decides to enter a nickname and click either to join a lobby or create a new lobby, a new socket connection forms with the NodeJS backend server. The frontend will emit the appropriate lobby starting event, and the backend will handle the event by assigning the socket object a room (which is basically the lobby that the user has joined/created). The backend will also update the relevant domain model objects - we store our game state/information in these domain model objects for now.

### Frontend and Backend Communication
Each user will have a socket connection. That socket connection will belong to a room (see [Socket.IO rooms](https://socket.io/docs/v3/rooms/)). Using that socket connection, the frontend and the backend can communicate in real-time. We send messages via DTO Javascript objects. Socket.IO and express will do all the magic behind-the-scenes when marshalling/unmarshalling the objects into JSON formats.

Both the frontend and the backend can emit to rooms, to individual sockets. They will be handled appropriately by the event handlers.
See [Socket.IO Usage Examples](https://github.com/Mafia-Hands/Mafia/wiki/Socket.io-Examples) for socket emission & handling.