# **What we needed in this game was to:**

• Create a 2D game with a minimum of one level.

• The playable character should have some form of attribute (health, energy, magic, strength, etc.)
level which can increase or decrease.

• The playable character should be able to collect and store items and then use items.

• There should be some form of ‘opposition’ (e.g. enemies, time limit, reduction in energy as player
moves around the level, etc.) that makes the objective of the game more challenging to achieve

## In Version 1:
**all we had was just the basic framework of the game**
- A player model
- Healthbar + healing items
- Pipes

## **In V2 we added:**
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

## **For Version 3:**
Fixed
- Collision with the edge of the screen causes the game to end
- Made pipes spawn normally and now will keep spawning when player passes through 

Added
- End screen that allows player to restart the game

## **Version 4:**
- in the V3: The game over screen simply pauses the game and waits for the player to press "SPACE" to restart. However in V4, the score resets to 0 after displaying the game over screen.

- In V3 : The power-up spawning was controlled by a probabilistic condition `(if len(powerups) < 1` and `random.random() < 100)` without a time-based interval however now it introduces `last_powerup_spawn` to make sure power-ups are spawned at timed intervals using `pygame.time.get_ticks()`.
 - Added more notes "#" to help communicate the changes or point out important features with other team members.

## **Version 5**

- In V4 it used a 900x720 pixels and in V5 it has a larger screen width of 1080x720 pixels since we thought the previous dimensions weren't big enough and since the background image was also 1080x720 and endless scrolling, we wouldn't need to worry about extra unnecessary coding in order to make the background compatible with the aspect ratio of the game.

- The gravity was set at 0.5 and the flap strength at -10, implying stronger gravity and a higher jump however it meant that it would be more difficult to avoid the pipes hence we slightly reduced it to 0.4, with a flap strength of -7, making jumps softer and navigation through the pipes easier.

- We finally added a player sprite, a start screen and an ending screen that now gave the option to exit the game instead of only restarting the game.
In conclusion we now had incorporates additional images, a larger play area, and a more structured user interactions, offering a visually richer and more immersive gameplay experience.

## Version 6 **Final Version**

In this version we finally added
- images for the health item, pipes and also power ups. I used the `pygame.image.load` function to load the respective image files from their file paths

 
In the Heal class, I replaced the previous circle representation with `screen.blit`, using the `HEAL_IMAGE` to render the health image centered on its position. Similarly, for the power-up, I loaded an image (shield2.png) and assigned it to the PowerUp class as self.image. 

Finally, for the pipes, I loaded two images for the top and bottom pipes (topipe1.png and bopipe1.png) and scaled them to match the game's pipe dimensions using `pygame.transform.scale`.
This approach finally provided a more immersive experience by replacing the off putting rectangular pipes with detailed graphics.

## CHANGED THE FILES FROM LOCAL DIR PNG TO ONLINE URL PNGS
