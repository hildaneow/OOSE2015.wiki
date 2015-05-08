This class extends circle to create gameobjects resembling balls. It has two variables one is a vector which is the direction of the ball the other is velocity which sets the speed of the ball.  In the constructor the direction is set to the direction the ball takes when the ball is launched.  It contains the method for creating a ball  and the update position method and a get direction method which returns the direction vector of the ball.

when the collide method is called it takes the ball colliding with w (another gamobject which could be a brick) it then changes the direction according to the getBounceDirection of the given object.

the updateposition method changes the position of the ball every frame. it uses the velocity to see how fast the ball should move and the direction to where it should move.
