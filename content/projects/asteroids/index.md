# Asteroids

![WASD controls the ship and the spacebar fires. My Pygame loop moves objects, checks collisions and draws the next frame at up to 60 FPS.](/images/asteroids/asteroids-overview.svg)
[View the game loop overview at full size](/images/asteroids/asteroids-overview.svg)

I made my own version of Asteroids in Python using Pygame. I programmed the ship’s movement, shooting, collision detection and the rather inconvenient tendency of large asteroids to split into smaller, faster ones when you shoot them.

I’d like to remake the game in 3D using Godot and learn GDScript and C++ along the way.

![A triangular ship firing between circular asteroids of different sizes on a black background.](/images/asteroids/asteroids-ship-firing.png)
[View the game screenshot at full size](/images/asteroids/asteroids-ship-firing.png)

[View Asteroids on GitHub](https://github.com/Yukrappenschitz/Asteroids)

## Collision detection

Gave the ship, the bullets and the asteroids circular hitboxes so I could use the same bit of code to check for collisions. If the distance between the centers of two circles is less than or equal to the sum of their radii, they’ve collided.

The ship is drawn as a triangle, though, so for once it’s actually a skill issue on my part. But as we all know, every other time it’s lag, the servers are bad, the character is broken or my internet is going down, bro.

![In this example, the ship looks clear of the asteroid, but their centers are 140 units apart and their hitbox radii add up to 160. That counts as a hit.](/images/asteroids/circular-hitboxes.svg)
[View the collision diagram at full size](/images/asteroids/circular-hitboxes.svg)

## Splitting the asteroids

When you shoot a large asteroid, it is replaced it with two smaller ones. To figure out which way they’ll go, a random angle between 20 and 50 degrees is picked. Say I get 30 degrees. The original asteroid’s velocity vector is rotated 30 degrees clockwise for one piece and 30 degrees counterclockwise for the other.

Both pieces move 20% faster than the original and can split again. Once the asteroids are down to their smallest size, shooting them gets rid of them for good.

![Two smaller asteroids travel 30 degrees to either side of the original direction, each moving 20% faster.](/images/asteroids/asteroid-split.svg)
[View the asteroid split at full size](/images/asteroids/asteroid-split.svg)

## What can be configured

Most of the game settings are kept in a central constants file. That’s where I can change the resolution, tweak the hitboxes and adjust how fast the ship moves and turns. The speed of the bullets, the delay between shots and how much faster the asteroids get when they split can also be changed.

That’s also where I set how often new asteroids spawn. Right now it’s roughly every 0.8 seconds. If I want them coming at me about twice as often to increase difficulty, I can drop that to 0.4 seconds.

I can change the keybindings and the frame rate cap directly in the game code. I use WASD to move and turn and the spacebar to shoot. The game is capped at 60 frames per second.

## What I’d like to work on next

You can tweak the ship’s hitbox all you want, but you're still trying to fit a circle to a triangle. So I want to work on triangle to circle collisions and omptimize their implementation in the game, improving the sprites with maybe implementing a customizeable ship and upgrade paths, different levels with different asteroid behaviors, gravity, splitting behavior and so forth.

As I mentioned earlier, I’d like to give Asteroids another go, this time in 3D using Godot, a free and open source game engine. I’d also like to learn GDScript and C++ along the way. So I will probably make those improvements mentioned earlier in the new version as I learn the engine and scripting tools. 

[All projects →](/projects/)
