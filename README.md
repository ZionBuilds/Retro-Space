# *RETRO SPACE*

# A 2D Arcade Shooter | Unity • C# • Input System
<img width="1200" height="600" alt="unity-logo-2023" src="https://github.com/user-attachments/assets/17447521-834d-4eb3-9c71-878c669e7e5f" />


---
## PROJECT OVERVIEW 

***Retro Space*** is a **2D arcade shooter** where players control a spaceship, dodge incoming alien invaders, and shoot lasers to destroy enemies while earning points and surviving in outer space. 

---
### Game Description

**Retro Space** is a 2D arcade game inspired by the classic Space Invaders, developed using **Unity** and C#. In the game, players take control of a spaceship and move it left and right using Unity's Input System. **Players can also shoot lasers to fight off incoming enemy invaders and protect their spaceship**. Shooting sound effects are included to make the gameplay feel more engaging and enjoyable. The goal is to survive by taking down the enemies before they reach the player's spaceship.

As the game progresses, enemy invaders move downward toward the player, creating a challenge that requires quick reactions and accurate shooting. Players must use their lasers to destroy the enemies before they get too close. The game uses collision detection to determine when lasers hit enemies and when objects should be destroyed. It also includes enemy management, laser movement, and a scoring system to keep track of the player's progress. Overall, Retro Space brings together programming, gameplay mechanics, and sound design to recreate the fun of a classic arcade experience

https://github.com/user-attachments/assets/436f2fd9-b676-4596-8504-0483f42e1528 
Additionally if you win the message on the screen will show I win with the required points. 
You need 25 points to win.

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
|PlayerShip.cs|Player movement, input handling, shooting, and projectile spawning|
|BulletMove.cs|Projectile movement, collision detection, enemy destruction, and scoring|
|enemy_movement.cs|Controls downward enemy movement|
|kill_Box_lazerscript.cs|Removes laser projectiles through collision detection|
|kil_box.cs|Handles enemy removal through designated collision areas|
|GameScript.cs|GameManager functionality and score management|
#### 1. Player Movement
The PlayerShip script uses Unity's Input System to read directional input through an InputAction.
The player's movement is calculated using a `Vector2` value, `movement speed`, and `Time.deltaTime`.
#### 2. Projectile Instantiation
The shooting mechanic uses Unity's Instantiate() function to create laser projectiles at the player's current position.
A Y axis offset positions the projectile above the spaceship before it begins traveling upward.
#### 3. Projectile Movement
The BulletMove script controls projectile movement using `Transform.Translate()` and `Time.deltaTime`.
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

In **Unity**, we attach **Tags** to GameObjects to give them identifiable roles so we can **reference them**. 

Example:

|Function|
|---|
|In the kill_Box_lazerscript.cs , the Lazer will collide with the Kill-Box causing the gameObject(Lazer to be deleted). Clarification don't use Specify your GameObject by `Collision.Lazer` and adding a `Public Game Object Lazer` because it will only reference that specific Lazer instead of The `GameObject` over all. This allows it to detect what Lazer Projectiles detects through collision and destroys it.
```csharp
void OnCollisionEnter2D(Collision2D collision)                                                                { 
  if (collision.gameObject.CompareTag("Lazer"))
  {
    Destroy(collision.gameObject);
  }
}

```



#### 6. Scoring System and UI
The projectile collision system communicates with the GameManager to update the player's score.
Successful enemy eliminations increment the score by one point.
The project also incorporates a Canvas-based UI that displays the current numerical score during gameplay.



#### 7. Audio Integration
Unity's `AudioSource` component provides shooting sound effects whenever the player fires a projectile.
****
---

## Development Challenges

<table>
<tr>
<td>

### 01 - PlayerShip Movement
>[**NOTE**]
>Development took place over a 12-Day period.

**Challenge**

Implementing Player movement system working through Unity Input System.
independently through the movement script.

**Implementation**
* Created the PlayerShip object and began implementing its movement script.
* Initially implemented movement through the Game Manager script.
* Later separated the movement functionality into its own player movement script.
</td>
</tr>
</table>
<table>
<tr>
<td>

### 02 - Lazer Movement

**Challenge**

Implementing Player movement system working through Unity Input System.
independently through the movement script.

**Implementation**
* Milestone 1: During the first few days of development, I successfully instantiated the laser object at the PlayerShip's position and programmed it to move upward.

Example:
##### Function

We need to have a good spawn point direction at the player-ship. No matter where the player is I implemented a fixed `yOffset` so its slightly above where the ship is and it can still be where the player is at. I did not have to Implement Hard-coded coordinates or separate spawn points. Additionally I use `Instantiate()` to create new objects. Also watch out to not have your Game-objects in your hierarchy if you want to use them later. Be Sure to add it to the inspector.`Quaternion.identity` allows me not to have rotation especially in a 2D Game. How to use `Quaternion.identity` correctly is can be used by in the context of `Instantiate(gameObject,position,quaternion.identity)`; This also interrupts the Z rotation access

```csharp
>Vector3 spawnPosition = new Vector3( playerShip.transform.position.x, playerShip.transform.position.y + yOffset,playerShip.transform.position.z);

>GameObject spawnedLazer = Instantiate(lazer, spawnPosition, Quaternion.identity);
```


* Milestone 2: I resolved an issue that caused duplicate lasers to spawn at random positions. The root cause was a duplicated player script attached to the PlayerShip GameObject Variant Prefab. Identifying this duplication allowed me to address the unintended laser spawning behavior.

</td>
</tr>
</table>

### 03 - Enemies Spawning and Duration

**Challenge**

Milestone 1: Establishing enemy spawn positions

* I created a `List<Vector3>` to store five predetermined enemy spawn positions near the top of the screen.


**Implementation**

Milestone 1: Establishing enemy spawn positions

* I created a `List<Vector3>` to store five predetermined enemy spawn positions near the top of the screen.

```csharp
enemyPosList = new List<Vector3>
{
    new Vector3(4, 7, 0),
    new Vector3(1, 7, 0),
    new Vector3(-1, 7, 0),
    new Vector3(-3, 7, 0),
    new Vector3(-6, 7, 0)
};
```
Milestone 2: Implementing the spawning timer

* I used `Time.deltaTime` to increment a spawning timer. Once the timer exceeded three seconds, the GameManager called `SpawnEnemies()` and reset the timer.

```csharp
spawnTimer += Time.deltaTime;

if (spawnTimer > 3.0f)
{
    spawnTimer = 0.0f;
    SpawnEnemies();
}
```
### Enemy Creation and Movement
Milestone 3: Instantiating five enemies

* I used `Instantiate()` to spawn each enemy at its corresponding position in the vector list.
```csharp
void SpawnEnemies()
{
    Instantiate(invaderOne, enemyPosList[0], Quaternion.identity);
    Instantiate(invaderTwo, enemyPosList[1], Quaternion.identity);
    Instantiate(invaderThree, enemyPosList[2], Quaternion.identity);
    Instantiate(invaderFour, enemyPosList[3], Quaternion.identity);
    Instantiate(invaderFive, enemyPosList[4], Quaternion.identity);
}
```
Milestone 4: Implementing independent enemy movement

* I created a separate `enemy_movement` script to control the enemies' downward movement.
```csharp
invaderOne.transform.Translate(
    Vector3.down * enemySpeed * Time.deltaTime
);
```
I also temporarily experimented with Rigidbody2D. However, the enemy movement script independently controlled downward movement rather than relying solely on Rigidbody2D gravity.
</td>
</tr>
</table>

### 5\. Kill Box Implementation

Development focus: Removing objects when they reach designated boundaries.

Milestone 1: Laser cleanup

* I used collision detection to identify when a laser reached the designated Finish boundary.

```csharp
if (collision.gameObject.tag == "Finish")
{
    Destroy(gameObject);
}
```

Milestone 2: Enemy cleanup

* I also implemented collision detection to destroy enemies when they collided with the enemy Kill Box.

```csharp
if (collision.gameObject.tag == "Enemy")
{
    Destroy(collision.gameObject);
}
```
<table>
<tr>
<td>



### Development Challenges



The Following Features were not fully completed in the demonstrated development version:
Implement a boss encounter.

This was due to Time limits and Debugging. 
Additionally Some of the challenges addressed during development included:

* Debugging laser projectiles that were not moving as intended.
* Resolving incorrect projectile spawning and duplicate instances.
* Investigating null-reference errors.
* Troubleshooting GameManager references and object behavior.
* Implementing enemy movement independently of Rigidbody-based movement.
* Connecting collision events to enemy destruction and score updates.
* Refining enemy positioning and spawning behavior.
  
A Kanban board was used to organize development tasks, monitor completed work, and track remaining features. 

</div>
---

### Projectile System

The projectile system uses Unity's `Transform.Translate()` method allows to move laser projectiles vertically along the Y-axis. Movement is scaled by a configurable `laserSpeed` variable and `Time.deltaTime`, providing frame-rate-independent projectile movement.

The `laserSpeed` is a float used to control the laser Speed.

```csharp

transform.Translate(Vector3.up * laserSpeed * Time.deltaTime);
```


---

## TECHNOLOGIES & TOOLS

|Technology|Purpose|
|---|---|
|Unity|Game Software engine allowing different properties environment|
|Language: C#|Gameplay programming and referencing other scripts|
|Unity InputSystem|Player input and action handling|
|GameObject|Player, enemies, and projectile management|
|Prefabs|Reusable gameplay objects|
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
|**Genre:** 2D Arcade Shooter|

---
Retro Space — Recreating a classic arcade experience through programming, experimentation, and game development.









