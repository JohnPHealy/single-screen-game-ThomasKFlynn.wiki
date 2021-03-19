**Welcome to my Single Screen Game Wiki!**

Single screen games are most commonly found in arcades. Players usually understand the entire map very quickly in these single screen games and the enjoyment then comes from mastering the controls. With my single screen game I wanted to see how much of an adventure I could fit on one screen! This would hopefully keep the player engaged for longer periods of time. To do this, I first made the camera zoom far out. Then I implemented a magnifying glass type effect on the mouse position which the player would have to use to inspect what was coming up next. The player would use this magnifying glass to keep track of the player, and explore what is coming up next. There are even some teleportation spots the character must go through which forces the player to use the magnifying glass to relocate their character in-game to continue. Having to take control of the character with button presses on the keyboard, and follow along with the mouse is also reminiscent of button plus joystick controls of the arcade games which inspired this design.

## **Story and Level Design**

The story is a simple one. It follows a young King on his adventure to recapture his lost treasure, but first he must conquer the infested dungeons below his land to get there. This is all portrayed through the level design. Beginning in the bright forest, the player is introduced to all of the difficulties they will face; physical obstacles (jumping tutorial), lava (environmental hazards tutorial, and patrolling enemies (enemy tutorial). After making it past each of these individually, the player is teleported to the depths of the underground dungeons where to must conquer all of these dangers to reach their treasure. The player is temporarily teleported back to the forest level to unlock a door to the next portal. This is to reinforce the player is progressing.

### **Level Design Sketches**
https://imgur.com/a/JAU87fR

## **Play-testing**

A play-testing session was held by myself with some of my peers to see how I could improve the game. Important notes which came from this were;
* Bug fixes - A bug where the player would fall through the ground on respawn. A bug where some platforms would kill the player when they shouldn't (fixed by moving bugged platforms to the intended platform tile layer). A bug where the player wouldn't die when colliding with an enemy (fixed by ensuring all enemies had the Enemy tag and ensuring Enemy was spelled correctly in code). 
* Add more sound effects
* It was difficult to know if I was progressing in the right directions. (Addressed by adding additional forest level door to indicate progression)
* The music stops after a while. (addressed by ensuring the music was looping)

## **Controls**
* Player Movement controlled with - WASD
* Player Jump - Space

## **References**
1. All game assets were collected from Open Game Art - https://opengameart.org/
2. All Sound effects were collected from Envato Elements - https://elements.envato.com/
3. Magnifying Glass code was heavily taken from sample code found here - https://www.theappguruz.com/blog/magnify-glass-effect-in-unity