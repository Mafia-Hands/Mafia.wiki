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


# Further Information and Examples
For further documentation please refer to socket.io documentation here ([client docs](https://socket.io/docs/v3/client-api/index.html), [server docs](https://socket.io/docs/v3/server-api/index.html)) or reference the [socket.io cheatsheet](https://socket.io/docs/v3/emit-cheatsheet/) . Also take a look at a [sample chat implementation with socket.io](https://github.com/socketio/socket.io/tree/master/examples/chat).
