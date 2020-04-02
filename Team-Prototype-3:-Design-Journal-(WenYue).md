## Game Description:

In this last prototype, we did an inwards escape maze game. The player has to escape from the monsters that hurt their health points and look for the treasure which is placed in the center of the maze. There are interactive crates placed around the maze, and each crate contains different special items. For this prototype, we have one contains a monster and one contains daikon that slows the enemy down. We are thinking further develop this game by adding multiple mazes and having more variations of the special items in the crates.

<br>

## Implementations and Changes from the previous prototype:

### WenYue:
-I transferred my previous escape room idea into an inwards escape maze game. 

-The skybox shader free assets from my second prototype. To match the color of the shader, I used the textures from the shader package for the maze and the ground. And even the light on the player follows the same color palette.
 
-The health system was also from my second prototype. I have changed the maximum health point to 100 to make it more valid. 

-Because we had so many problems with player and camera clipping from the two previous prototypes, we decided to use a custom model and navigation mesh agent this time. I modeled the maze model in Blender and Tiffany worked on the navigation mesh agent. 

-Besides what we already have from our previous individual prototypes, we also implemented something new.
I created some simple illustrations for the gamestart UI and minimap. And worked on the minimap and the gamestart UI. On the other hand, Tiffany worked on the special items in the crates and game over conditions.

<br>

### Tiffany:
-She used her idea of having an enemy character follows the player from her prototype 3.

<br>

## Free Assets used for the environment:

-2D maze generator

http://www.mazegenerator.net

<br>

-Minimap

https://www.youtube.com/watch?v=a6GquxRUHD0

<br>

-TextMesh Pro by Unity Technologies

https://assetstore.unity.com/packages/essentials/beta-projects/textmesh-pro-84126

<br>

-Generic Low Poly Pack by Mella Via

https://assetstore.unity.com/packages/3d/environments/generic-low-poly-pack-141077

<br>

-FREE Skybox Extended Shader by BOXOPHOBIC

https://assetstore.unity.com/packages/vfx/shaders/free-skybox-extended-shader-107400

<br>

-Health System

https://www.youtube.com/watch?v=9W0xLonwbLo

<br>

## Design questions:

**1. What makes a successful game user interface?**

**2. Does the player really spend time to read the controls manual (on the start screen)?**

**3. Would the player follow the designed route to find the treasure or they prefer to explore the space and try other ways?**

<br>


## Survey questions for playtesters:

1. How do you find the instructions and manual guide on the start screen?

2. Do you think the health system should give some warning when the health is below a certain amount (eg. 30%)? 

3. What are the things you would like to see in this prototype that we did not implement?

4. How do you find the maze and environment?

5. How do you find the light on the player? Is it helping or disturbing?

6. How do feel about the player’s speed and camera movements?

7. How do you find the crate interactions? Should we use different interactions/keypresses for breaking the crate and collecting the daikon?

8. Do you think we should have the control guide at the bottom of the screen when the game starts?

9. Do you think we should implement icons for special items in the game (icons at the side showing what special items we have in the crates in the current maze, and it will also display different states of these special items, waiting to be found; collected; used, etc)?

<br>


## Notes from playtesting:

**Lighting**

-Most of the playtesters mentioned that the maze is not dark enough and some of them did not notice the light we put on the player.

<br>

**Enemy AI**

-Playtesters prefer to have a way to attack the enemy as the slowing down was not actually helping them from escaping from the enemy.

<br>

**Special items/skills**

-Most playtesters did not see the connections between the daikon and the enemy.

-Almost all of the playtesters prefer to have an item that increases player health.

-One playtester suggests having an ability to look through the maze wall.

<br>

**Minimap**

-Most playtesters prefer to have the player icons to not be in round shape, as it does not tell which direction the player is currently facing.

-Some of the playtesters mentioned that they are not able to see the maze from the minimap, but it is done on purpose as we want the players to explore the maze. It would be too easy for them to find the treasure if they can see everything in the top view.

<br>

**UI**

-We had problems with the canvas scales, we will be fixing it in the next iterative prototype.

-Most playtesters mentioned the overlapped text elements on the game start screen.

-Most playtesters agreed that the health bar turning red helps them with noticing the current health status, and one of the playtesters mentioned that maybe a red screen flash may do a better job. 

-Most playtesters agreed that we should have a control guide (E and F) display even after the game starts.

-Most of the playtesters agreed that the special items’ icons will be good to include to give them an overview of the special items in the game.

<br>

**Maze**

-The maze is a bit narrow, but some playtester believes the narrowness successfully created tension for the game.

-Almost all playtesters prefer to have more levels for the maze and to have more stuff inside the maze to make it less plain.

-One playtester also suggested to add a door, so the players have to find the key to open the door.

-Some of them also suggested adding some trap in the maze.

<br>

**Controls and camera**

-Most playtesters find the controls and camera are working well. However, some of them think the camera movement is too fast and feels unpleasant while playing.

-Some of the playtesters also think the keypresses for picking up and dropping is not very intuitive. And they suggest us to try mouseclick.


<br>

## Reflection on the result of playtesting:

After discussing with Tiffany, we decided to choose this escape maze prototype for our final game prototype. We will be taking all the suggestions and feedback from our classmates into consideration when we are doing the first iterative prototype.

For iterative prototype 1, I will be mainly working on the environment design and UI design, and Tiffany will be mainly working on the special items/skills (IceCube that freezes the enemy AI for 5 seconds [already done], a portion that adds health, and a shield that protect players for 3 seconds), sound effects and quit button. The following are the details of what I will be working on.

<br>

**Maze Model:**

-Wider (2 person width)

-Maybe lower the wall or scale down the player

-Maybe put more assets/texture inside (need to find the balance as we still want to have the simplicity in the design)

-Close the outer maze wall and start the player somewhere inside the maze

-Replace a current treasure with a staircase to the next level

-Maybe have a top cover for level 1, so we can make the level 1 maze darker and we will have a chance to add some lights (candle and fire) inside the maze

-Have a harder level 2 (bigger maze, hexagon shape?)

-Level 2 will not have any cover (able to see the skybox)

-Level 2 has a door, maybe opens to a treasure room, the key will be hidden somewhere at level 1

-Trap in the maze 

-Mirror in the maze to teleport (maybe connected to trap room)

<br>

**Minimap**

-Change player icon (player know which direction he/she is facing)

-Redesign the minimap (maybe make it round to fix the overall art style)

<br>

**UI**

-UI redesign (Game start and game over)

-Control guide for E and F

-Control guide for special items/skills (press the icon to trigger the special ability? Use the ability once they receive it)

-Health bar turns red when health point is low / Game Screen have red flash when health point is low

<br>

We are still refining our ideas, we will be testing all the ideas we have in the iterative prototype 1, and decide how should the final game looks like.

<br>