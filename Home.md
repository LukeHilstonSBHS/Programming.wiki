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



 Describe 2 relevant implications 
Functionality = ensuring that the program functions consistently in all cases without bugs or ambiguity.   
Difficulty = ensuring that the player is able to play to their gaming experience without interference.
 

explaining 2 relevant implications 
Functionality = This is to ensure the users can all consistently get the most out of the experience when using a game or program.
Difficulty = This is to ensure that the users can consistently get a realistic experience based on their abilities. 

  
Addressing 2 relevant implications 
Functionality = I provided and written instructions alongside the gameCanvas so users know the keys and the goal of the game. I also testing every stage of the game to ensure all bugs were fixed by the time the game was completed.
Difficulty = I provided and written the availabilty for players to chose what difficulty they want. 


 

When building the program the initial planning helped set the larger targets / needs of the program. When using the projects area of GitHub where I created the tickets for the smaller parts steps of the program it was very helpful for the efficiency that the game was made. I was constantly evaluating what are the next small steps that help me stay on track and productive as it stopped me trying to take on a big problem all at once but do smaller steps and this helped me pick up problems and solve them while they were easier to manage.  
   

 
