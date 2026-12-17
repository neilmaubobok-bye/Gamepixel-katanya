STRAWBERRY CAFE — A LITTLE STORY
Build: 17 December 2026

FILES
- index.html : game layout and interface
- style.css : pixel-game UI, landscape layout, dialogs and panels
- game.js   : map, movement, interactions, café systems, story, audio and saving

HOW TO RUN
1. Extract Strawberry_Cafe_Full.zip.
2. Open the Strawberry-Cafe folder in Visual Studio Code.
3. Run index.html with the Live Server extension.
4. Play in LANDSCAPE orientation. On a phone, rotate the device horizontally.

CONTROLS
PHONE
- Virtual joystick: move Lily
- INTERACT: talk, enter buildings and use nearby objects
- TAS: open inventory
- ☰: game menu

PC
- WASD or arrow keys: move
- E or Enter: interact
- I: inventory
- Escape: close a panel or open the game menu

GAME FEATURES
- The original 32 x 22 town map and prototype building coordinates are retained.
- Enterable Strawberry Café, Grandma's Shop, Town Market and Rumah Lily.
- NPC and animal interactions.
- Inventory, coins, ingredient shopping and recipes.
- Café customers and serving orders.
- Day/time cycle, autosave and continue.
- Prologue objectives: visit the market, receive the strawberry mug set, make a strawberry milkshake, decorate the café at 23:40, and meet Sin at midnight with the little rabbit and letter.
- Settings for music, sound effects and dialogue speed.

CONFIGURATION
At the top of game.js:
- MUSIC_URL is set to the music link previously discussed. If the link is not a direct playable audio source, replace it with a direct .mp3/.ogg URL.
- EXTERNAL_LETTER_URL is intentionally empty because the final external website URL was not present in the recovered project files. Paste the final website URL there when it is ready. Until then, the game shows its built-in ending screen.

SAVING
The game uses browser localStorage. Use Live Server or a normal website host so saving and continuing work consistently. Clearing browser site data may erase the saved game.

NOTE
The game uses lightweight canvas-drawn pixel characters and scenery so the project runs without external sprite downloads. The exact recovered prototype map and its building coordinates are kept intact.
