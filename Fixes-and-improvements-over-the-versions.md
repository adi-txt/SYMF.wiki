**What we needed in this game was to:**

• Create a 2D game with a minimum of one level.
• The playable character should have some form of attribute (health, energy, magic, strength, etc.)
level which can increase or decrease.
• The playable character should be able to collect and store items and then use items.
• There should be some form of ‘opposition’ (e.g. enemies, time limit, reduction in energy as player
moves around the level, etc.) that makes the objective of the game more challenging to achieve

In V1 all we had was just the basic framework of the game
-A player model
-Healthbar + healing items
-Pipes

**In V2 we added:**
- A scrolling background
- Coins to implement a score system into the game
- Made the healing entity appear more frequently
- Added a power up entity

What we needed to add 
- Pipe sprite
- Player sprite

Problems
- The pipes don't regenerate after passing through unless player comes into collision with them
- No collision detection added for when the player touches the border of the screen causing the player to fall endlessly

**For V3:**
Fixed
- Collision with the edge of the screen causes the game to end
- Made pipes spawn normally and now will keep spawning when player passes through 

Added
- End screen that allows player to restart the game

