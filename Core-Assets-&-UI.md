# General UI Layout

## Composition Design

When designing the UI layout, we had to figure out how the players were going to play the game and what we needed to provide to help them. In particular, we had to consider what the player always needed to have information on and how intense/fast-paced the game was going to be. Without considering these things, the UI wouldn't be as effective and may even hinder the player.

The components we chose to display to the player were the health and mana bars, the currently equipped combat spells, the current weapon, the current Utility spell, the current potion and the dash cooldown visualiser. The most important of these being the health and mana bars, they display how much health and mana the player has remaining and use extremely bright and contrasting colours so they pop and can be read at a glance. The other UI components are shown because in semester two, you will be constantly swapping items and it may be important to know what you have equipped so you don't forget. Additionally, all of these other components have cooldowns (except for the combat spells), to show this, we have a visual cooldown that appears on each icon to show how much cooldown is remaining; in the second semester, we plan on adding a 'flash' so the player can easily see when something comes off cooldown, even in their peripherals.

Because the game is designed to be very fast-paced, we needed to make sure that the UI and all its details can be read at a glance. To achieve this, the UI is concentrated in one area so the player doesn't need to look all around the screen to find information. A game called Dead By Daylight went through a phase where they made this mistake. They spread out all the UI, which reduced the clutter but also frustrated players and increased eye strain because your eyes were always darting all over the screen. To reduce the impact of clutter, we have kept everything organised in simple groups and used bright colours where necessary. Finally, we placed the UI in the bottom corner of the screen, this reduces the chance of covering the screen because it is a lesser-used area.

## UI Components

### UI Frames

![MiniFrame_CanScale](https://user-images.githubusercontent.com/74033318/236614364-f05a7017-e0f8-43e8-82c8-6f53dad6320e.png)
![SmallerFrame_CanScale](https://user-images.githubusercontent.com/74033318/236614369-7e2bba00-8f6b-4731-8db0-585868b268c4.png)
![ShortFrame_CanScale](https://user-images.githubusercontent.com/74033318/236614391-5dd669bb-6f12-4be6-ad2a-5f87ba8b68e0.png)

The frames have been designed to be flexible in their use, from UI dialogue boxes to button prompts and GUI element frames. Additionally, for flexibility, we have started working on a custom font that can be used across the entire game.

### Character Emblems

![FireMage_Emblem](https://user-images.githubusercontent.com/74033318/236614586-ce2a3673-1f26-4db1-bd6c-393048e52cbd.png)
![SunSummoner_Emblem](https://user-images.githubusercontent.com/74033318/236614593-6bb59ff2-bcba-479d-a8f7-15062f7902ad.png)
![ShadowWiz_Emblem](https://user-images.githubusercontent.com/74033318/236614589-3f0e7468-52df-46da-9edb-217cd3282b80.png)

The characters are represented by their own emblems, and they reflect their kits as well. The fire spellcaster has a fire-focused emblem, shadow spellcaster has a thorny shadow aesthetic, and the next character concept we have in the works surrounds a utility focus, light-based spellcaster that doesn't focus on combat spells.

### Health & Mana Bars

![HealthBar_FULL_sample](https://user-images.githubusercontent.com/74033318/236613997-0d9a9ed7-b7b5-420d-ab28-0c687d53f93c.png)
![ManaBar_FULL](https://user-images.githubusercontent.com/74033318/236614000-a79af9c6-4eb0-428a-bd09-04a3ad8e16df.png)


The general art style it grungey and gritty, which is shown in a painterly style with ridged lineart. This makes it seem dirty and less pristine, relating back to the art style. There is also a dash icon so that players can see that they have that available, and adds another element to what their capabilities are outside of health, mana, and basic WASD + jump movements.

### Spells

![DarkSlash_Ready](https://user-images.githubusercontent.com/74033318/236616874-c3e97c43-bc5a-4767-803d-11a54700cd06.png)
![Fireball_Ready](https://user-images.githubusercontent.com/74033318/236616890-34e48e1e-5058-4a86-a169-0313696637a3.png)
![Sunlight_Ready](https://user-images.githubusercontent.com/74033318/236616897-82be2714-f575-4ee6-8d5f-f00a9c057bda.png)

The spells had to clearly reflect the purpose/nature of their mechanics, with the easiest to understanding being fireball. The other two spells, dark slash and sunlight, are represented as a shadowy claw slash shape, and a glowing orb shaped like a sun. They have separate modes, with a dulled effect to show that they're on a cooldown and can't be used again until they've recharged. This means that players can visibly see and understand what they are doing, when they are doing it, and how long until they can do it again. It also reflects our style guide with a more painterly, noisy aesthetic.

### Inventory Items

![Bow_UI](https://user-images.githubusercontent.com/74033318/236617157-184c5de5-07f8-4a5f-ab58-882f058f9f65.png)
![Sword_UI](https://user-images.githubusercontent.com/74033318/236617165-6011eda9-98eb-42c0-b3f2-0d8d760e9450.png)
![HealthPotion_UI](https://user-images.githubusercontent.com/74033318/236617168-1420cdf2-fdf7-44d1-8fe9-1b6fd1523149.png)
![ManaPotion_UI](https://user-images.githubusercontent.com/74033318/236617172-68d2fd6a-dc55-4bfe-8cd3-95e1d7f004e7.png)

The health and mana potions, as shown with corresponding colours to the HP and Mana bars shown above, as a classic red and blue. These are recognisable as in-game objects as well as in the inventory/UI system. 

With the same reasoning and practice for the spells, the other inventory items are clear on what they function as. These are classic, basic images of a simplistic sword and bow, so that players know they are basic, default weapons and can look for others that are cooler and are upgraded (beyond the VSlice). 