This class contains the main which runs the game. We call gamobjects to this one as; ball, bricks, walls. They are called as lists (array lists) since more than one is needed.also levelgenerator, startscreen and gamover are called as normal objects. The powerup class is called several times as lists since we need a list for each different powerup (PowerUpExtendBar).

In the update method all other methods which are updated every frame is called. Some are only called if lives are more than 0. this makes sure they are not called before the game starts and after it ends. When game starts lives is set to 4. 

the brickCollision method detects collision between the ball and bricks. both for the normal bricks and the unbreakables. the builtin method intersect is used to detect collision. when collision occurs the collide method is called (explained in Ball class) and brick is removed by the builtin remove functions for arrays.
The normals bricks then by random sometimes spawn a powerup. It then saves the x and y of the destroyed brick in the variables brickX and brickY. A new random fucntion is then called to find out which powerup should be spawned. this random function is 0-4 but is plussed with currentLevel * 2. where 1,2,3 makes beneficial powerups. and else statenemt that spawns one of the two debuffs. As level increases the chance to get a debuff therefore increases (as the chance to get 1,2 or 3 is decreased).

the method powerup collision simply removes powerups if they collide with the playerbar. They then set the variable downT to a number.

the method updateballposition does several things ( not only update ball position). It checks for when the ball falls out of the screen bottom. it then removes ball and have an if statement for when it is the only ball alive. then it should also minus one life and and restore the velocity to original. It also checks for collision on balls and playerbar. it then changes the direction of the ball(explained in ball class). It also checks for collision on walls and does the same. Since there was an error on collision where it kept bouncing in place while loops has been implemented for all collisions/intersects, when the ball intersect the ball is moved until it does not intersect anymore and then the collide fnction is called. this is done with following code:
while(TopWall.intersects(ba)){
ba.setCenterY(ba.getCenterY()+(TopWall.getCenterY()+TopWall.getCenterY()));
}

The downT variables is also used here to define which powerup the powerup that collieds with playerbar gives.

Finally the position of balls and powerups are called in the method by calling the method in balls and powerups that is updatePosition.

The method applyPlayerInput is related to playerinput = using keyboard.
when left or right key is pressed methods from the playerbar is called which updates the position of the paddle.
It also makes the player able to hit space to spawn balls when the ball dies. 
Also when the player is in startscreen or gameover screen the player can hot space to start the game.

Render funcion draws all the objects on the screen so the player can see them.





