# Core Attributes

## Character Movement

Character movement is based on modifying the values of the Unity Character Controller, allowing smooth and more directional movement. Rather than using a Rigidbody.Addforce, we call the movement based on the character controller then multiply it by a speed value. For smooth realtime movement, instead of calling our functions using the Update() method which calls every frame, we use FixedUpdate() so eveything is called by a fixed framerate in the editor. This prevents lag spikes and jittering in player movement.

## Enemy System

The enemy system works and relies on a NavMeshAgent, which is a core component for making various AI move. Enemies will need a specific Target (in this case the player) to find and chase. When an enemy is within a certain range, The Animator Component will switch between idle to an attack animation whilst close to the player.

### Enemy Types

Enemies Types are defined using a Scriptable Object that acts as a 'Data Script' which contains information such as 
* Health
* Movement Speed
* Type (Tank, Grunt, Boss, Ranged)
* Etc 