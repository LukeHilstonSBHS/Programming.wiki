Planning:
Variables
playerXpos, playerYpos, playersize, playerXspeed, playerYspeed, platformXpos, platformYpos, platformHeight, platformWidth, platformYspeed, player name and ai scores, player, and difficulty.

Arrays
Platforms(multiple platforms for ball to travel on X axis

gameOver
if player hits top of screen gameOver 

gameRun
 = true // this is for running game and game over 

mainloop
when game is ready to run

keyPressed
notifies computer to move player



 
Events 

Keyleft // runs keyPressed function  

Keyright // runs keyPressed function 

 

Functions  

Mainloop // runs 60 / gameSpeed);

//if gameRun == true then run all functions inside it 

 

// if gameRun is false then display endgame score and username 

 

playerMove 

// if keypressed == true (eg left_key) 

Then change playerXpos by playerXspeed

 

drawPlatforms 

//draws platform in the game

  

drawText 

//draws the gameover screen

 

platformMove 

//Platform to move up screen

collision
used to make contact between player and platform

makePlatform
to show what the platform will look like.

PlatformYpos 
to put the platform on the y axis

platform
to portray the aspects of what makes the platform



 

colorRect 

// draws rectangle for platforms, and draws player
  
keyReleased
// if player lets go of keys player stops moving.

collision
all the platforms 

colorRect
drawing the shapes

colorTExt
 drawing the text

 


How do you win? 
Getting to the bottom of the screen by going through the gaps in the platforms.
 

How do you lose? 
By failing to make it through the gaps in the platforms, which leads to the player reaching top of screen.
 

How do you play the game/ controls? 
move the player using left arrow key to move left and right arrow key to move right across the platforms which there is multiple layers of as u need to navigate your way through the gaps in the platforms to get to the bottom of the screen
 

What sprites are involved?  Just one which is controlled by the player

 

How does each sprite behave?  
Going from side to side and falling in between the columns where there is gaps. when the player is moving from side to side due to person controlling it only moves on the X axis but when it falls it goes on the Y axis due to the gravity in the game. 
 

What variables/ constants will you need?  
need the platform to move and the player to move.

  

 
