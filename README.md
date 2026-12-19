# RETRO SPACE

# A 2D Arcade Shooter | Unity • C# • Input System
---
## PROJECT OVERVIEW 
Retro Space is a 2D arcade shooter where players control a spaceship, dodge incoming alien invaders, and shoot lasers to destroy enemies while earning points and surviving in outer space. 
---
### Game Description

**Retro Space** is a 2D arcade game inspired by the classic Space Invaders, developed using **Unity** and C#. In the game, players take control of a spaceship and move it left and right using Unity's Input System. **Players can also shoot lasers to fight off incoming enemy invaders and protect their spaceship**. Shooting sound effects are included to make the gameplay feel more engaging and enjoyable. The goal is to survive by taking down the enemies before they reach the player's spaceship.

As the game progresses, enemy invaders move downward toward the player, creating a challenge that requires quick reactions and accurate shooting. Players must use their lasers to destroy the enemies before they get too close. The game uses collision detection to determine when lasers hit enemies and when objects should be destroyed. It also includes enemy management, laser movement, and a scoring system to keep track of the player's progress. Overall, Retro Space brings together programming, gameplay mechanics, and sound design to recreate the fun of a classic arcade experience

---
### Development Goals

Retro Space provided an opportunity to explore and apply:
* Object-oriented programming with C#.
* Unity's component-based architecture.
* Input handling and action configuration.
* Prefab instantiation and object management.
* Vector mathematics and movement.
* Collision detection and event handling.
* UI implementation and score management.
* Audio integration.
* Debugging and iterative game development.


---

## GAMEPLAY FEATURES
|Feature|Implementation|Status|
|---|---|---|
|SpaceShip Movement|Unity Input System| Completed ✅|
|Player Controls|C# Input Actions|Completed✅|
|Laser Shooting|Instantiate()|Completed✅|
|Bullet Movement|Transform.Translate()|Completed✅|
|Enemy Movement|Vector-based movement|Completed✅|
|Enemy Spawning|Vector positioning and timed spawning|Completed✅|
|Collision Detection|Unity 2D Physics|Completed✅|
|Enemy Elimination|Destroy()|Completed✅|
|Score Management|GameManager integration|Completed✅|
|Score Display|Canvas UI and numerical text|Completed✅|
|Shooting Audio|AudioSource|Completed✅|
|Kill-Box Systems|Collision-based object cleanup|Completed✅|
|Retro Visual Design|8-bit / pixel-art assets|Completed✅|
|Player Destruction|Enemy-player collision|Completed✅|
|Custom Bomb| Mechanic/Nuke/Bomb implementation|Completed✅|
|Boss Encounter|Not implemented|Planned⬜|

****
### Project Architexture
The project uses separate scripts to manage individual gameplay systems.

|Scripts|Responsibility|
|---|---|
|playership.cs|Player movement, input handling, shooting, and projectile spawning|
|BulletMove.cs|Projectile movement, collision detection, enemy destruction, and scoring|
|enemy_movement.cs|Controls downward enemy movement|
|kill_Box_lazerscript.cs|Removes laser projectiles through collision detection|
|kil_box.cs|Handles enemy removal through designated collision areas|
|GameScript.cs|GameManager functionality and score management|
#### 1. Player Movement
The playership script uses Unity's Input System to read directional input through an InputAction.
The player's movement is calculated using a Vector2 value, movement speed, and Time.deltaTime.
#### 2. Projectile Instantiation
The shooting mechanic uses Unity's Instantiate() function to create laser projectiles at the player's current position.
A Y-axis offset positions the projectile above the spaceship before it begins traveling upward.
#### 3. Projectile Movement
The BulletMove script controls projectile movement using Transform.Translate() and Time.deltaTime.
Projectiles also receive a five-second lifetime through Destroy(gameObject, 5) to prevent unnecessary objects from remaining in the scene.
#### 4. Enemy Movement and Spawning
Enemy invaders move downward toward the player using their own movement script.
The development process also incorporated vector-based enemy positioning and timed spawning, allowing enemies to appear at different locations.
#### 5. Collision Detection
Unity's 2D collision system manages interactions between:
Player and enemy objects.
Laser projectiles and enemies.
Projectiles and designated kill boxes.
Enemies and designated cleanup areas.

In **Unity** , we attach "Tags" towards the **GameObjects** giving it their own reason to exist so we can reference them. 

Example:

|Function|Script|
|---|---|
|In the kill_Box_lazerscript.cs , the Lazer will collide with the Kill-Box causing the gameObject(Lazer to be deleted). Clarification don't use Specify your GameObject by "Collision.Lazer" and adding a Public Lazer GameObject because it will only reference that specific Lazer instead of The GameObjects over all. This allows it to detect what Lazer Projectiles detects through collision and destroys it.| void OnCollisionEnter2D(Collision2D collision)                                                                                     { if (collision.gameObject.CompareTag("Lazer")) Destroy(collision.gameObject);}|


#### 6. Scoring System and UI
The projectile collision system communicates with the GameManager to update the player's score.
Successful enemy eliminations increment the score by one point.
The project also incorporates a Canvas-based UI that displays the current numerical score during gameplay.
#### 7. Audio Integration
Unity's AudioSource component provides shooting sound effects whenever the player fires a projectile.
****













































### Player Movement

Your explanation goes here.

### Projectile System

Your explanation goes here.

---

## TECHNOLOGIES & TOOLS

|Technology|Purpose|
|---|---|
|Unity|Game Software engine allowing different properties environment|
|Language: C#|Gameplay programming and referencing other scripts|
|Unity InputSystem|Player input and action handling|
|GameObject|Player, enemies, and projectile management|
|Perfabs|Reusable gameplay objects|
|AudioSource|Shooting sound effects|
|Unity Canvas UI|On-screen score display|
|Vector2 / Vector3|Movement and object positioning|
|Time.deltaTime|Frame-independent movement|

--- 
# Developer
### Developed by Zion Tucker

Unity Game Development|C# Programming| 2D GamePlay Systems|
|**PROJECT:** RetroSpace|
|**Engine:** Unity|
|**Language:** C#|
|**Genre:**: 2D Arcade Shooter|

---
Retro Space — Recreating a classic arcade experience through programming, experimentation, and game development.









