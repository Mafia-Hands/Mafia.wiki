# Socket.io "reset-lobby" Example

## Client	
Message to reset lobby emitted from the browser (client) to the server
```javascript
const returnToLobby = () => {
    socket.emit('reset-lobby');
};
```

## Server
Upon connecting the client to the server, The handler function for “reset-lobby” is attached. In this case it resets the game through calling the MafiaGame domain object. It then emits the “reset-lobby-update” message  to each socket in the same room as the player.
```javascript
io.on('connection', (socket) => {
    socket.on('reset-lobby', () => {
        mafiaGame.resetGame(socket.player.roomID);

        // Emit "reset-lobby-update" to all players in room
        io.in(socket.player.roomID).emit('reset-lobby-update');
    });
});
```

## All Clients In Room
All clients that are listening on the “reset-lobby-update” message in the same room will trigger the callback function to switch screens to the lobby.
```javascript
socket.on('reset-lobby-update', onResetLobby);
```

# Socket.io "create-lobby" Example
## Client
Message to create a lobby emitted from the browser (client) to the server with a body payload
```javascript
const createLobby = () => {
        dispatch({ type: 'create-lobby', nickname });
        socket.emit('create-lobby', { nickname });
};
```

## Server
When the client is connected, the “create-lobby” handler is attached. This creates the lobby in the domain model using MafiaGame, Room and Player. The socket is subscribed to room events using        `socket.join(roomID);`. A Data Transfer Object (DTO) containing the lobby code is sent to the host using `io.in(roomID).emit('lobby-code', new LobbyCodeDTO(roomID));` as he is the only socket in the room.
```javascript
io.on('connection', (socket) => {
    socket.on('create-lobby', (createLobbyDTO) => {
        // Create room and assign host player to the room
        const roomID = mafiaGame.newGame();
        const host = new Player(socket.id, roomID, createLobbyDTO.nickname, null, true);
        mafiaGame.gameRoomsDict[roomID].host = host;
        mafiaGame.gameRoomsDict[roomID].addPlayer(host);

        // Subscribe to the room events
        socket.join(roomID);

        // Add player information to the host socket
        socket.player = host;
        socket.player.isHost = true;

        // Send room ID back to host.
        io.in(roomID).emit('lobby-code', new LobbyCodeDTO(roomID));
    });
});
```

## Client who requested a lobby to be created
The client who requested a lobby to be created will be sent a “lobby-code” event which will trigger the onLobbyCode callback function to handle the body of the event.
```javascript
socket.on('lobby-code', onLobbyCode);
```


# Further Information and Examples
For further documentation please refer to socket.io documentation here ([client docs](https://socket.io/docs/v3/client-api/index.html), [server docs](https://socket.io/docs/v3/server-api/index.html)) or reference the [socket.io cheatsheet](https://socket.io/docs/v3/emit-cheatsheet/) . Also take a look at a [sample chat implementation with socket.io](https://github.com/socketio/socket.io/tree/master/examples/chat).
