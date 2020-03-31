**Class (1) Animation.h:**
The animation class was made specifically to cycle through the sprite sheets created for Sonic specifically for the assignment itself, since I wasn’t utilizing every single animation of sonic due to obvious time constraints I buckled it down to the running animation, the jumping animation, and the idle animation. These three animations were all being changed inside the player for different movement patterns I will cover later, but the important thing is that I, in this class defined the imageCount and the switchTime of the image, showing that the amount of images to cycle through along with the amount of time until the next image is shown (all of this is commented inside our solution document as well). This class also involves the FaceRight function that determines which direction the character is facing as well, switching it from positive to negative depending on the last key input of the user (left is left, right is right on the keyboard for inputs, obviously).

**Class(2) Coin.h**
The coin class was made for the rings in the game, in which the goal of the game is to collect all 8 put into a vector format inside the main function to make it easier to implement each ring individually. The coin class uses the collision class to get collisions with Sonic as referenced in the main function, along with a position setter that involves setting each ring separately (because I wanted each ring in a separate spot on the map) after I referenced them in the vector. This also helps later down the line so that after Sonic DOES collide with them, they are moved to a spot in the map the user cannot see, thereby technically “disappearing” as they do when collision takes place within the games. This also helped us implement the RingCount in the main function to be drawn to the screen and just added to whenever I collide with any part of the rings inside the ring vector, thereby making it extremely easy to implement a “You Won!” Screen after the user’s RingCount is 8 coins, winning the game (this also being used in the main function).
  
![](https://i.imgur.com/CpqfIXc.png)
_The Winning Screen that gets shown to the player if the RingCount is 8._


![](https://i.imgur.com/8D3i2hx.png)_The RingCount is shown at the beginning of the level, incremented by one every ring Sonic gets._

**Class(3) Enemy Class:**
The enemy class was made for the enemy in the game, this being the class lady bot enemy from Sonic 1, this enemy was programmed to decrease its speed until it’s in the other position when colliding with objects similar to the original games, this making it just move seamlessly back and forth, being a first level enemy, these are not the most scariest enemy, but still do damage to Sonic(player) if collided with, Using the collision class , if Sonic collides with an enemy it gets the global bounds of Sonic and sets his position back to the beginning of the level, also removing a live from Sonic. This as well as removing any score the player had up until that point as well. Although, just like the games, if Sonic is jumping (using the “CanJump” variable from the player class), and Sonic collides with the enemy, you will gain 100 score per enemy destroyed. Similar to the coin class if the enemies die they are transported far out of the map’s viewable reach. This class also uses the animation class for the enemies displaying moving animations as well! 
 
![](https://i.imgur.com/AVtHxor.png)
_Enemies wondering around the level, they will go in a different direction eventually if they collide with one of the walls (as shown in this screenshot)._


 ![](https://i.imgur.com/VBkE7qG.png)
_Score shown to increase if you kill an enemy, with increments of 100 each enemy killed._

![](https://i.imgur.com/78PBNfO.png)
_If you aren’t jumping (attacking) and collide with an enemy, you lose a life, and all your score!_
 

![](https://i.imgur.com/ns3Nt5C.png)
_If you are unlucky enough to lose all your lives, you will be taken to a game over screen, and if you press space on this screen you will play the record Sonic is shown spinning in this screenshot, and it will play a Game Over song from Sonic in the tune of “Gangsters Paradise” ala the latest Sonic movie’s trailer: https://www.youtube.com/watch?v=FvvZaBf9QQI_

**Class(4) GameManager.h**
In one of our assignments using allegro, there was a GameManager header used to store all of the random headers used for organization purposes. As I liked that idea, so I found it very useful to store a lot of the headers from third parties to use for references (such as any allegro file I felt I could’ve used, SFML library headers, and some Windows library headers for sound). As you can see in our solution file, it was utilized to a great extent.

**Class(5) Ground.h**
The ground class was utilized for the floor tiles used, along with walls and any other collide-worthy objects I saw were fitting of throwing a texture on. This utilizing the collision class and creating a Ground vector to add to in the main function. I also used this vector to store numerous graphical textures that was simpler to store in our ground class vector, since I aren’t colliding with any graphical GUI anyway, and due to time constraints, making it much easier to implement.




**Class(6) Player.h**
The player class was made to store all things sonic, regarding his textures, image count, switchtimes, speed, jumpHeight, all these variables stored in our player function I created in this class. I also created uses of a position setter (used for enemies, game overs, and game wins) for Sonic’s changing location in the game. I also used the collision class and the animation class for his animation/collisions in the game in this class as well. I was able to implement a GameOver variable that if true, if the player did press space on the game over screen, it would play the game over music referenced in the above enemy class description. The other obvious things I had to add were the keyboard inputs used such as if A is pressed, sonic moves left, if D is pressed, Sonic moves right, and if space is pressed he jumps. In all classes including the player I also had drawn functions that drew the player to the screen for viewing.

**Class(7) Collision.h**
The final class I are talking about in this report that I developed was one of the most important, the collision class took in count for all collisions involved with the game, this includes the enemies, rings, ground, walls you name it! Each class that utilized the collision class took in count of every direction possible that could happen with the collision, this being the collision of the left, collision of the right, collision of the ground (bottom) and the collision of for example, Sonic’s head hitting a roof or something (top), all being accounted for in this class! The CheckCollision function described in this class also included a push possibility for future implementation. The push functionality could be used for a crate if time permitted, and a 0 would be a wall for example, and 1 being a moveable object LIKE a crate. (All this is also commented on in the solution code!).

**The Main.cpp implementation:**
A big thing involved in side scrollers is the camera, so in the main function I had a camera that follows the user that is the size of half the screen size from both x and y axis. To do this I used what SFML could provide in terms of setting a camera health for both x and y as 600.0f (in SFML numeric terms) to make it go as smoothly as possible. Along with this, the int main() involved tons of creations of vectors for the coins, enemies, the player itself with its initialized variables. I used the Windows.h and MMSystem headers in our GameManager to make music play as seamlessly as possible. The initial sound being heard being the level 1 from Sonic “Green Hill Zone”.  Using SFML more, I designed a function that worked while the window was open certain events such as the timer running, player updating constantly happening every frame. This being so that after every collision I also can update the Score, RingCount, LiveCount, etc. To top off the code of the main function I used the Draw functions created to draw everything to the screen on the display as you can see at the bottom of the solution of our code in our main function.
