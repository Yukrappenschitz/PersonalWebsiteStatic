# Asteroids

![W and S move the ship forward and backward, A and D turn it and Space fires. My game loop handles events, updates and draws the objects, checks for collisions and displays the frame at up to 60 FPS.](/images/asteroids/asteroids-overview.svg)
[View the game loop overview at full size](/images/asteroids/asteroids-overview.svg)

I made my own version of Asteroids in Python using Pygame. I programmed the ship’s movement, shooting, collision detection and the rather inconvenient tendency of large asteroids to split into smaller, faster ones when you shoot them.

I’d like to remake the game in 3D using Godot and learn GDScript and C++ along the way.

[View Asteroids on GitHub](https://github.com/Yukrappenschitz/Asteroids)

## The game loop

![A triangular ship firing between circular asteroids of different sizes on a black background.](/images/asteroids/asteroids-ship-firing.png)
[View the game screenshot at full size](/images/asteroids/asteroids-ship-firing.png)

Each time around the game loop, I check for events like closing the window. The game then checks which keys you’re holding down and updates the positions of the ship, bullets and asteroids.

Once I’ve drawn everything in its new position, I check whether you’ve hit an asteroid with a bullet or, somewhat less conveniently, with your ship. If you’re still alive, Pygame displays the frame and the loop starts all over again.

So how far does the ship move each time around the loop?

I’ve set its speed to 200 pixels per second. Delta time, or `dt`, is the time elapsed between two consecutive calls to Pygame’s `Clock.tick()` method, measured in seconds after conversion. Multiply the two and you get the distance the ship should move.

At 60 frames per second, the ship moves about 3.3 pixels per frame. Drop that to 30 and it moves twice as far each frame. Either way, if I hold down W for a second, the ship travels roughly 200 pixels.

## Game Objects

![Player, Asteroid and Shot all inherit position, velocity, radius and collision detection from CircleShape, which in turn inherits from Pygame’s Sprite class.](/images/asteroids/game-objects.svg)
[View the game object diagram at full size](/images/asteroids/game-objects.svg)

What do a spaceship, a bullet and an asteroid have in common?

As far as my collision detection code is concerned, they’re all circles.

The game has a central Python class called `CircleShape` that inherits from Pygame’s `Sprite` class. That’s where I keep track of each object’s position, velocity and radius. The `Player`, `Shot` and `Asteroid` classes all inherit from `CircleShape` and each has its own `update` and `draw` methods.

I also use Pygame’s sprite groups. A bullet, for example, belongs to three groups at once. It’s one of the objects I need to update, one I need to draw and one of the shots I check against the asteroids.

## Collision detection

![The ship and asteroid look clear of each other, but their centers are 56 pixels apart and their hitbox radii add up to 60 pixels. That counts as a hit.](/images/asteroids/circular-hitboxes.svg)
[View the collision diagram at full size](/images/asteroids/circular-hitboxes.svg)

Gave the ship, the bullets and the asteroids circular hitboxes so I could use the same bit of code to check for collisions. If the distance between the centers of two circles is less than or equal to the sum of their radii, they’ve collided.

The ship is drawn as a triangle, though, so for once it’s actually a skill issue on my part. But as we all know, every other time it’s lag, the servers are bad, the character is broken or my internet is going down, bro.

## Splitting the asteroids

![Two fragments travel 30 degrees to either side of the original direction. After two rounds of splitting, one large asteroid becomes four small ones moving 44% faster.](/images/asteroids/asteroid-split.svg)
[View the asteroid split at full size](/images/asteroids/asteroid-split.svg)

When you shoot a large asteroid, it’s replaced with two smaller ones. To figure out which way they’ll go, a random angle between 20 and 50 degrees is picked. Say I get 30 degrees. The original asteroid’s velocity vector is rotated 30 degrees clockwise for one piece and 30 degrees counterclockwise for the other.

Both pieces move 20% faster than the original and can split again. Once the asteroids are down to their smallest size, shooting them gets rid of them for good.

So if I shoot both pieces, I’ve successfully turned one problem into four, each moving 44% faster than the original.

## What can be configured

Most of the game settings are kept in a central constants file. That’s where I can change the resolution, tweak the hitboxes and adjust how fast the ship moves and turns. The speed of the bullets, the delay between shots and how much faster the asteroids get when they split can also be changed.

That’s also where I set how often new asteroids spawn. Right now it’s roughly every 0.8 seconds. If I want them coming at me about twice as often to increase difficulty, I can drop that to 0.4 seconds.

I can change the keybindings and the frame rate cap directly in the game code. I use WASD to move and turn and the spacebar to shoot. The game is capped at 60 frames per second.

## What I’d like to work on next

You can tweak the ship’s hitbox all you want, but you’re still trying to fit a circle to a triangle. So I want to work on detecting collisions between triangles and circles and optimize that bit of code.

I’d also like to improve the sprites and maybe add a customizable ship with different upgrade paths. Could also have different levels where I play around with gravity and change how the asteroids move and split.

As I mentioned earlier, I’d like to give Asteroids another go, this time in 3D using Godot, a free and open source game engine. I’d also like to learn GDScript and C++ along the way. So I’ll probably make those improvements in the new version as I learn the engine and scripting tools.

[All projects →](/projects/)
