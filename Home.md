Welcome to the rocket-snake wiki!

## Game model usage
* on first connection  
`const game = new Game()`
* on player connection  
`game.addSnake(id)`
* on starting the game  
`Game.placeSnakes()`    
`Game.placeFoodRandom()`  
`Game.start()`
* on player input  
`Game.writeAction(id, direction)`
* on step  
`Game.makeSnakeMove()`  
`Game.eatFood()`  
`Game.findCrashedSnakesId()`  
`Game.removeCrashedSnakes()`
* on ending the game  
`Game.end()`

