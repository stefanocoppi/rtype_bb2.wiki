# 15/04/2021 - Collisions between player ships and enemies

Today I will implement collisions between player ship and enemies. Both player ship and enemies are Blobs (Blitter Objects). Blitz Basic 2 (BB2) provides the following function: `ShapesHit(shape#,x,y,shape#,x,y)`
This function will calculate whether the rectangular areas occupied by 2 shapes overlap.
ShapesHit will automatically take the shape handles into account. If the 2 shapes overlap,
ShapesHit will return true (-1),otherwise ShapesHit will return false (0).


This pseudo code snippet shows the logic for the collision check:


```
CheckCollisionsShipAliens:

loops through all the aliens
    if alien is active AND player ship collides with the current alien
        if ship state is not "hit"
            change player ship state to "hit"
            decrease lives number
```

## Player ship states ##

In the following picture is shown a diagram of the player ship states:


![Ship state diagram.png](https://bitbucket.org/repo/x9x6rqK/images/1001223288-Ship%20state%20diagram.png)

In **"Active"** state the player can control the ship using the joystick, moving around the screen and firing. When there is a collision between the ship and an enemy or a bullet, the ship switches to the **"Hit"** state. In this state, the player can not control the ship and the ship explodes. When the explosion animation ends, the ship goes into **"Invulnerable"** state, in which the player can control the ship, but the ship can not collide with enemies and bullets and the ship is flashing. After a given amount of time (i.e. 5 seconds), the ship returns in the Active state.


## Player ship explosion ##

The player ship explosion animation uses the following 7 frames:

![expl03.png](https://bitbucket.org/repo/x9x6rqK/images/1940485811-expl03.png)

Each frame size is 32x30 pixels, 4 bitplanes.

Here is a preview of the animation:

![expl03.gif](https://bitbucket.org/repo/x9x6rqK/images/2719990444-expl03.gif)

In the following video you can see the ship explosion:

[Youtube video](https://www.youtube.com/watch?v=unZHGnRiImg)