## Frontend Overview

The frontend for this project uses React to build its User Interface. 

### Folder Structure
```
src/
├─ Components/
├─ Pages/
├─ Styles/
├─ Hooks/
```
`./Pages/` primarily contains wrappers that act as 'Pages' for the components themselves. Pages are built using multiple components at once that are grouped together to act as a single page.  
`./Components/` contains files with modular components that are re-used throughout the frontend.   
`./Styles/` contains `____.module.css` CSS files for any Component and Page that needs to be styled.  
`./Hooks/` contains files that maintain the Game's Local state for each Client.  


### UI Toolkit and Styling
The Frontend utilises the Material UI React Toolkit. Material UI was utilised for the simple and customizable nature of its components. Additionally, we have also created a Colour Scheme. This scheme has been followed throughout the application ensuring a consistent look and feel.

You can find this colour scheme in [`./Styles/colourScheme.css`](https://github.com/Mafia-Hands/Mafia/blob/a2-main/frontend/src/Styles/colourScheme.css) and you can look at the CSS files to see how we have used them.

![Colour Scheme](https://i.imgur.com/LmWIZeB.png)

### Using Game State Context 

The Game State context stores all the information needed by the Client in order for the game to function completely and the frontend to render correctly. 
Information stored includes, but is not limited to: Player Nickname, Player Role, Current Game Phase, Current Day/Night etc.

All of this information gets passed to and from the server by each Client (Socket) and while Clients might share some public information (e.g. Current Game Phase), no Client will have access to private information and all private information is unique to the current Client.

These files are stored in `./Hooks` and the file `useGameState.js` is the one that is most frequently used as it contains all of the game-specific information. `useLobbyState.js` is primarily used to render information in the Lobby Screen.

To use the information stored, you can do as follows:

**1. Import the relevant context at the top of your file (`Context.jsx` exists at the top level of the `./src/` folder)**
```
//GameContext = useGameState, GeneralContext = useLobbyState
import { GameContext, GeneralContext } from '../Context'; 
```
  
**2. Declare the states inside your React Function**
```
//You don't have to call them generalState and gameState
//dispatch is used to update the state if required
const { state: generalState } = useContext(GeneralContext);
const { state: gameState, dispatch } = useContext(GameContext); 
```
  
**3. Use state information as you would with Javascript Objects**
```
const isDead = !gameState.alivePlayers.includes(playerName);
```
  
**4. OPTIONAL: Update state information from within your component**  
For most cases, the hook files will do all the state updating after getting information from the Server. However, in some cases you might want to manually change information for your Client.

To do this, you need to make sure that there is a reducer case for your action type. In the example below, the type is `show-selected`. You then need to specify the fields as dictated in the reducer to update the state information.

```
dispatch({
    type: 'show-selected',
    status: `Selected ${playerName} for ability`,
    votedPlayer: playerName,
});
```

## Semi-automated testing with puppeteer
> Puppeteer is a Node library which provides a high-level API to control Chrome or Chromium over the DevTools Protocol. 

***19/04/2021 This does not currently work due to changes in the workflow, but can be adapted easily in the future.***

Puppeteer is used in this project to quickly create six clients to start up the game. You can find the instruction for building and running here: https://github.com/Mafia-Hands/Mafia/tree/main/frontend/puppeteer