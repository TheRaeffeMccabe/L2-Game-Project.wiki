# Vars
## Player Vars
Player = Displays player image (Space Ship) |
Player Xpos = X position on Canvas |
Player Ypos = Y position on Canvas |
Player XYSpeed = Players constant X and Y speed while moving |
PLAYER_SIZE = Size of the players image | All these Vars determine the positon, speed and display of the player.

## Enemy Vars
enemyPic = Displayers enemy image (Green Space Ship) |
enemies = Empty array for things to be pushed into |
totalEnimies = total amount of enemies that are to be on canvas 

## Life and Score vars
Life = max number of lifes |
userName = allows for a player to insert username |
deathscreen = death screen comes up when you die |

## KeyPress Vars
leftkeypress = left key press defaults to false until pressed |
right key press = right key press defaults to false until pressed |
LEFT_Key = left keyboard number assigned |
RIGHT_KEY = right keyboard number assigned |

## Background Vars
backgroundWidth = Canvas width of background image |
backgroundHeight = Canvas Height of background image |

# Constants
## Key Vars
const LEFT_KEY = 37; |
const RIGHT_KEY = 39; |
const UP_KEY = 38; |
const DOWN_KEY = 40; | All these Constants assign the keyboard key number to a example (LEFT_KEY) |
const ENEMY_SIZE = 40; Is the constant size the enemy will be |

# Functions
## Mainloop
This is the mainloop where the main content runs through
## makeEnemy
This will spawn the the enemys at the top of the canvas in random positions
## drawnEnemy
This would draw the enemy images as they spawn
## enemyMove
This dictates how the enemys would move as they shift down the canvas in a variety of speeds
## keyPressed
This is the event where the keys would be pressed
## colorText
Colours of the text
## difficulty
Dictates all different difficulties and what each one does
## keyReleased
Event where the key is released and what that would do
## playerMove 
Dictates the movement of the player
## colorRect
Fills the canvas
## drawImage
Draws all images like player and enemies as well as the background

 
