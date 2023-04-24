# Core Attributes

## Keywords
* Scriptable Object
* Method
* Variables
* Animator
* DataFile
* RigidBody
* Custom Editor

## Player System

### Player Movement

Character movement is based on modifying the values of the Unity Character Controller, allowing smooth and more directional movement. Rather than using a Rigidbody.Addforce, we call the movement based on the character controller then multiply it by a speed value. For smooth realtime movement (instead of calling our functions using the Update() method which calls every frame), we use FixedUpdate() so everything is called by a fixed framerate in the editor. This prevents lag spikes and jittering in player movement.

### Player Type (Mage Type)

A majority of the game itself implements types of scripts called 'Scriptable Objects', which can be used to store various attributes and variables that can be loaded in to a specific GameObject via another script. The Game allows you to pick one out of three different starter Mages. We could just edit each of the player variables via its script based on it prefab, but we found it easier to let a datafile fill out the information on startup, then values can be changed in the script when the player progresses.

### Player Health

Like with the Player Controller, Health values rely on the player scriptable object file. Health can be decreased by enemy given by a void method called TakeDamage(int value). the reason for adding the value int inside the method brackets is so any other script can use that value variable easily rather than changing it originally.

## Enemy System

### Enemy Movement and Animation

The enemy system works and relies on a NavMeshAgent, which is a core component for making various AI move. Enemies will need a specific Target (in this case the player) to find and chase. When an enemy is within a certain range, The Animator Component will switch between idle to an attack animation whilst close to the player.

### Enemy Types

Enemies Types are defined using a Scriptable Object that acts as a 'Data Script' which contains information such as 
* Health
* Movement Speed
* Type (Tank, Grunt, Boss, Ranged)
* Etc 

## UI

### HUD Overlay
![Hud explained](https://user-images.githubusercontent.com/113761369/233891912-6adb36bd-53df-4530-82ef-c064776fe431.jpg)
_Lich's Lair UI Overlay_

### HUD Mechanics

HUD variables such as the weapon/spell slots are controlled by current spells and weapons the player has equipped, as well as its cooldown sliders that are controlled by the cooldown timers. 

Health, Mana bars and coins are based on max and current values that are updated throughout gameplay.

The inventory panel is controlled by a toggle using the TAB button.


## Inventory System

The most complex and crucial aspect about Lich's Lair is the Inventory System. 

The Inventory system code is broken up into different parts

* Items
* Inventory Panel
* Picking Up items
* Storing Items
* Using Items
* Destroying Items
* Equipping Items

### Items

Items are created using a scriptable Object which contains various Enum types based on its item type. examples of item types would be:
* Gold
* Weapon
* EXP Book(Not Added)

The item script will then be called by a ItemController Script, that s attached to a prefab object which then holds the variables for when the player picks the item up.

### Inventory Panel and Storing Items

The Inventory panel is controlled by a InventoryManager, which controls the equipping, using and removing of objects. Whenever the player picks up an item, that item is stored as a prefab that is filled with values like 'ItemSprite, amount or name. This prefab is then added to a neat grid layout on the inventory panel. When opening the inventory, a method is called to list and show the current items in the inventory, in any event the inventory duplicates objects on opening due to the list items method, the inventory calls a method called ListItems, which removes any duplicated objects and keeps the original.



### Picking Up Items

As said above, when a player picks up and item, the prefab of the item is destroyed where as the item file that was contained is turned into its own prefab which will be shown in the inventory panel.

### Using Items

Depending on whether the item is usable, that item will have some sort of value or attribute that can change the player's values or variables for a certain time. for example a piece of magical food that increases damage negation for a certain time. 

### Destroying Items

To remove any items, a toggle is the bottom left hand corner of the panel. Activating this toggle will show a delete button beside the item. This mechanic is placed here to allow the player to either lock or unlock items to prevent deletion by accident.

### Equipping Items: To Be Implemented

## Events

### Animation Events

Most animations have a type of event action called 'Animation Events'. These events can call public methods in the scripts on these objects. 
![Animation Events](https://user-images.githubusercontent.com/113761369/233895828-a4322bf2-1bc5-4802-92d6-97f6c624a00e.PNG)
_Animation Event marker indicated by the white line at the top of the timeline_

Having Animation events on objects like the enemy or player weapons can be used to prevent accidental collision objects from apllying damage values at undesirable times or otherwise making it timed damage windows. 

## Environment

There are many interactable objects in the the world of Lich's Lair, from chests, doors, illicit glowy mushrooms or creepy coffins that contain the dead. Each of these objects will have its own unique script that contains variables and animator controllers that allow the player to interact with. 

### Breakable Objects

Some objects like Vases, large braziers, hanging skeletons and wooden barrels can be broken by either using magic or weapons. each breakable object will have a script on it that contains two GameObjects: 
* Original Object(Static or intact)
* Broken Object(Different Mesh parts and Rigidbody)

When either a weapon or magic spell hits these objects, the script will swap out the intact object with the broken object with the GameObject.SetActive() method. 

## Custom Editors

Custom Editors is a very useful coding technique that is used to show or add in custom variables in the inspector. The EnemyController script and Item script uses this to show and hide variables based on the chosen Enum Type.

For example if I created an item and wanted it to be 'Gold' but only show attributes based on that type, I could write a custom editor section below the item script that can show the variables for that type and hide others for other types. 


# Useful Links

https://blog.logrocket.com/update-vs-fixedupdate-vs-lateupdate-in-unity/#:~:text=There%20are%20two%20main%20concepts,Update%20functions%20have%20been%20called.

https://docs.unity3d.com/Manual/class-ScriptableObject.html

