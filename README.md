# Dodging Enemies Game

This lab is going to have you working with `ArrayLists` and all their supporting fundamentals.

All your necessary graphics are located in the `img` folder.

## Part 1: The Person

In the constructor of `Person.java`, load all the images into a list of images (`dude.gif`, `dudeU.gif`, `dudeR.gif`, and `dudeL.gif`).

Ex:
``` Java
Image front = ImageIO.read(new File("img/dude.gif"));
list.add(front);
```
In the `drawPerson()` method, draw the correct image on the window.

In the `move` methods, move the correct direction and set the int `current` to the index of the image that looks in that direction.

![img.png](img.png)![img_1.png](img_1.png)![img_2.png](img_2.png)![img_3.png](img_3.png)

## Part 2: The Ground

In the `drawGround()` method of `Ground.java`, load all images into a list (`grass.gif`, `road.gif`, `gtoroad.gif`, `rtograss.gif`).

Use nested loops and ifs to draw the different images.  The tiles need to be drawn every 50 pixels since they are 50x50 px images.

Use the y position to determine which tile to draw:
- The top two tiles are grass (when y is 0 and 50)
- The third tile is grass to road
- The middle tiles are road
- The second to last tile is road to grass
- The bottom tile is grass

![img_4.png](img_4.png) ![img_5.png](img_5.png)

## Part 3:  The Enemy and The Game

### Part A
In the `drawAndCollision()` method of `Enemies.java`, go through the list of enemies.  For each enemy, call its `move()` and `draw(Graphics2D g)` methods.
### Part B
In the `drawAndCollision()` method, use the guy's `collide()` method to determine if any o fhte enemies collide with guy.  Return `true` if any enemies do.
### Part C
In the `drawAndCollision()` method, if an enemy has gove off the screen, remove it from the list of enemies.

![img_6.png](img_6.png)
### Part D
In the `addEnemy()` method, create a new enemy and add it to the lst of enemies.  The enemy constuctor is `Enemy(x,y,speed)`

In the `numEnemies()` method, return the length of the list of enemies.

### Part E
If the player reaches the bottom half of the grass, call the `victory()` method.  If they collide with an enemy, call the `gameover()` method.

![img_7.png](img_7.png) ![img_8.png](img_8.png)
