Links to all the architecture and design artifacts. Initial design and iterations on the designs should be 

present

Game1：Use ‘xml’ and ‘Activity’ basic framework.Through click event to judge the current game state for the 

game to start or over.

Game2：Use ‘Surfaceview’ framework. Through the Switch (state) to judge the current state game for the game to 

begin, or game, or game over. Add a thread, every run, refresh once the draw () to draw the current view, refresh 

a logic () changed monster current location and animation frames. Through the canvas of the implement interface 

jump, refresh the current state of the protagonist and the monster. When a collision occurs in character and 

monsters, the game ends, can choose to try again or press return key to return to the interface of the game.