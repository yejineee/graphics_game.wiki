
Computer Graphics Term project
2020 Spring


Aron Lim
Yejin Yang

	
Topic that you have dealt with 
Old-fashioned Arcade

Idea on gamifying the topic
In these days, as many new entertainment facilities have been created, the arcade we used to enjoy all days with a few coins as children has been disappeared.
We felt very sad to this situation, so we developed this game so that anyone can enjoy the game in personal computer that we enjoyed in the arcade when we were young.
The old-fashioned games usually have a monotonous background or objects design. So we drew a background and planes that could remind us high tech facilities in modern times.




Overview of the application


This game is a strategic shooting game to destroy dangerous facilities on the sea.
A pilot was dispatched to destroy the facilities. He must avoid numerous missiles and enemies to approach and blow up the facilities.
When the game starts, the player can choose one plane to control between two fighter planes. Once the plane is determined by clicking the left mouse button, the game begins, and missiles and enemies fly toward the player.
At first, there are few missiles and enemies on the screen, but as time goes by, the number of missiles and enemies increases.
To clear the mission, you must avoid all missiles and enemies and reach the target point.
You can control the player's plane through the directional keys of the keyboard, and if you collide with missiles or enemies, you lose and the game ends.
In addition, heart-shaped supplies periodically come out from above and when the fighter touches them, the player's speed of movement increases.

Technical details of the application
Background
To draw the background image, a textured rectangle is drawn according to the size of the screen.
The rectangle has the plus value(0.5f) of z-axis to always be seen behind all other objects.


Picking User Model
When the game starts, the user will be able to choose between two planes. When the mouse clicks are detected, planes are rendered according to the Object Code in Picking Mode. At this point, the pixel value where the mouse was clicked can be read and that value is used to determine which plane is selected by user.

Switch between Phong and Gouraud Shading

When you click on the right mouse, a menu is displayed where a shading mode and projection mode can be selected.

Random position of Object
The horizontal position of missiles, helicopters and hearts and the order in which they fall shall be determined at random.
To implement this, first check the coordinates on the left and right side of the x-axis and the top and bottom of the z-axis on the screen.

In the process of initializing the object, random numbers are obtained using rand() and the x- and z-axes are determined using it.

The expression (leftmost position on the x-axis) + rand()%200*0.01 causes the object to be randomly positioned on the x-axis.
In order to randomly determine the order of drop, the z-axis must be randomly positioned. The z-axis has a negative value as it goes upward. Therefore, the order of objects descending along the z-axis is shown randomly on the screen when z-axes are set from (at the uppermost position of the z-axis) to (random value).
When the object comes down along the z-axis, and then completely goes down the screen, it randomly positions the z-axis and the x-axis again so that they appear on the screen again.
	
Checking the user model and other objects are in the same location
If the user model and other objects are in the same position, the corresponding action shall be taken.
If the range is set to 0.05, the z-position of the user is between +/- 0.05 on the z-axis of the object, and the x-position of the user is between +/- 0.05 on the x-axis of the object, then it is considered to be in the same position.

Increasing the number of missiles and enemies over the time.
At the first, there are few missiles and enemies, but the time goes by, the number of the missiles and enemies is increased.
In the render function, we repeated the draw function of missiles and enemies one time at the first, and increase the number of the repeat one by one every time the display function is repeated 150 times.
The maximum number of the missiles is 20 and enemies is 10.


Effects of the item
In this game, there are special item like heart shaped. When the player collide with this item, the speed of player’s plane increases.
The speed of the player’s plane is represented by the ‘d_move’.

If the distance between the positions of heart shaped item and player’s plane get closer to the certain level, d_move is increased and the position of the heart shaped items changes out of the screen to indicate that the item has been acquired.

Rendering Missile - Rotating parts of it
Missiles in the game was made from a combination of various primitives.
First, one sphere is fixed in the middle of the missile. The two toruses surround this sphere, intersecting each other and constantly rotating.

Each missiles of the game has different speeds to increase the difficulty of the game.

How to use the application
Picking User Model
When you start the game, you will see the first screen to select one of the two planes to control. You can pick the plane to play by clicking the plane.
Moving User Model 
The manipulation of the plane possible through the direction key of keyboard.
Avoiding missile and enemies
If you collide with helicopter shaped enemies and missiles, the game will be over.
Special item
Sometimes a heart-shaped item appears, which increases the speed of movement of the player’s plane when the item is acquired.
Mission success
After a certain period of time from the start, the target enemy facility appears. When the player’s plane crashes 	into the facility, the explosives are exploded, destroying the enemy facility and ending the game with mission complete.

Role of team members
Aron Lim
Textured background of the game
Rendering Missile (random speed drop & design)
Special effect Item(heart : speed up)
Increasing difficulty according to time
Final effects (mission complete)

Yejin Yang
Rendering, Picking, Moving User plane
Rendering Helicopter (random drop)
Phong & Gouraud Shading


References 
Lecture slides of Computer Graphics
