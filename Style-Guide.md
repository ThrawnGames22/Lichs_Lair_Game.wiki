# Style Guide

## Overall Style

Game assets are all developed in a simple cartoon style. The main point is to produce basic shapes that are still readable to have the best results when the pixel shader is applied. All game assets will be low poly with no texturing – simply flat colours.

We want to have a simple yet memorable style, meaning that key details have to be amplified through basic techniques like contrast and symbolism through colours and recognisable signs or symbols. Key inspirations include Hyper Light Drifter, Hollow Knight, The Binding of Isaac, among a few other similar games and styles.  A lot of our UI design is inspired by the Souls-Borne franchise; given its simple layouts and easy usability. Using smoother shapes and flats rather than high detail means nothing is lost in our pixel shader, but still means that there is a consistency across characters and assets within the game. It also means that images translate easily and are still able to be understood by players.

![image](https://user-images.githubusercontent.com/74033318/236659259-b4642950-29d5-4a5c-b905-169915fb7c46.png)
![image](https://user-images.githubusercontent.com/74033318/236659285-33cc8ace-0416-4707-b5d2-a3b80e4fa983.png)
![image](https://user-images.githubusercontent.com/74033318/236659302-8ddcf370-a292-423f-a06e-5f560f4ee6f7.png)
![image](https://user-images.githubusercontent.com/74033318/236659309-570c46e0-4c25-4b10-a083-fa6735c4f625.png)
![image](https://user-images.githubusercontent.com/74033318/236659326-fd412541-46d2-4855-9c4d-a17128f4db4a.png)

## Size and Consistency

### Characters

The characters are designed with simplicity and easy idea translation in mind. The designs focus on simple shapes to make modelling easier, with the knowledge that the pixel shader will obscure any design with too much detail. The basic shape of the hands and feet are designed with this simplicity in mind, the feet; referred to as *pudding feet* in discussions about character design were a specific point of this. The character is an explorer and fighter in a magical fantasy world and is designed to be both visually interesting and functional.

The basic shape of the hands and feet are designed with this simplicity in mind, the feet; referred to as *pudding feet* in discussions about character design were a specific point of this.

Concept art and thumbnailing are done on either a 1080p canvas or A4 Photoshop default size, however, straying from this is fine as none of those finals will be used in game.

![shitty thumnailing FIX ME PLEASE 2](https://user-images.githubusercontent.com/127725811/236618090-a9473ac2-63d1-44f0-866c-e1d5796899f6.jpg)
![Hero1_Concept](https://user-images.githubusercontent.com/127725811/236618063-adeae2aa-395d-48e9-9474-7d10334e36f1.jpg)
![concept 2](https://user-images.githubusercontent.com/127725811/236618070-c374a01c-5e6f-460a-8f93-88a4cc332209.jpg)
> _Hero concepts by Lee_
 

Turnarounds for character models all use the same base file at 4200p x 2480p. Except for deliberate alterations characters all have the same head and body shape.

![Picture1](https://user-images.githubusercontent.com/127725811/230406310-b5ceb94d-58eb-49de-8fd0-3166aac9f6a4.png)
> _Turnaround base by Lee_
 
### Turnarounds in Action
![IMG_5539](https://user-images.githubusercontent.com/127725811/230405803-57a6e3eb-e45b-4ef2-adb0-f7967ec1f277.png)
> _Zombie enemy by Tahlia_

![IMG_5607](https://user-images.githubusercontent.com/127725811/230405888-095ea3de-8985-4622-84ee-99a0009c0601.png)
> _Imp enemy by Tahlia_

![image](https://user-images.githubusercontent.com/74033318/233968497-6c12d162-8c96-43ac-9bfe-a6fe79ee2dd5.png)
> _Death Knight/Tank enemy by Tahlia_

![Character1_Turnaround_1](https://user-images.githubusercontent.com/127725811/236615982-4d691687-3c7c-4acf-ba71-5d125e82283d.jpg)
> _Main Hero by Lee_

Enemies will follow the same base design turnaround, except for in the case of beefy boi whose body shape is designed over the top of the turnaround to make the character bigger and more muscular.

## Modelling

Character models are built individually off of turnarounds, with the poly-count for the different character models sitting between 2000-4000. Props can vary depending on size and complexity but should try to keep between 100-1250 polys
*Build sizes for the character and enemy models to be updated when used within Unity.*

### Environment

The dungeon rooms are made up of 2mx2m tileable pieces (default versions without rendering shown below) that will be used to create several levels worth of rooms easily by using different combinations of the pre-set builds.
![image](https://user-images.githubusercontent.com/74033318/233969159-de207496-be13-4f16-b130-cc036365e05c.png)
> _Base tiles made by Flynn_

Environment pieces are built to be tiled together in order to create rooms with 4x4 tiles for different floor designs, and L-bend shapes for walls and corners. Any additional models or room accents are to be added to a 4x4 tile, in order to make them work easily with the room layouts.

**Inspiration of textures for the environment, must be able to tile:**
![floor](https://user-images.githubusercontent.com/127725811/230417173-03a5814d-0b40-4733-9352-438b0db15bbf.jpg)
![wall](https://user-images.githubusercontent.com/127725811/230417201-863a7e8a-6f74-4ae2-93b7-51a7f7fd838f.jpg)

**Various options for tiling textures**
![Tiles_Pixelated](https://user-images.githubusercontent.com/74033318/233969435-dead14da-37a2-4d4a-9ca1-3057634cd86f.jpg)
![Tiles_Paintd](https://user-images.githubusercontent.com/74033318/233969463-2af853fe-9d05-4929-a236-361b7d9274b1.jpg)

> _Tile examples/concepts by Tahlia_

![Untitled_Artwork 5](https://user-images.githubusercontent.com/74033318/233969530-34f35968-8a94-4052-9304-9460df8c5ade.jpg)
![Untitled_Artwork 27](https://user-images.githubusercontent.com/74033318/233969631-0ddf1887-16bb-48f6-b1fa-2eec5529be73.jpg)
![Untitled_Artwork](https://user-images.githubusercontent.com/74033318/233969639-f3ddea3a-cb2f-4e6a-b219-78a7290a7834.jpg)

> _Tile examples/concepts by Chet_

### UI, Weapons & Attacks

The UI elements for our weapons and attacks were originally concepted in pixel art, as shown here:

![UI_PixelArtTemp_V1](https://user-images.githubusercontent.com/74033318/233969729-7a79eac6-43e2-4388-90a6-0c996fa4cb32.png)

> _Concepted by Tahlia_

Now, we're leaning into a more grungey, dirtier looking set of art pieces to sit over the top of the pixelation, adding a deeper level of stylisation to our universe. We will follow this through with a hand drawn, simple style with obvious brushstrokes. UI art elements and icons will be painted digitally with a purposefully ‘sketchy’ style, examples shown below. 

![HealthPotion_UI](https://user-images.githubusercontent.com/74033318/233970023-bf3f29d2-fe21-4c7c-a7dc-152037392fa1.png)
![ManaPotion_UI](https://user-images.githubusercontent.com/74033318/233970037-1c6e18a9-44ca-4833-b336-3dd17c8a9878.png)
![Sword_UI](https://user-images.githubusercontent.com/74033318/233970051-52cd4f1d-4f7a-43b2-8d60-2c87476c47e3.png)
![HealthBar_FULL_sample](https://user-images.githubusercontent.com/74033318/233970092-693defbc-9b65-4f55-ad33-f2c28577ff21.png)

> _Concepted by Tahlia_

The ‘Character’s Journal’ element will be fully designed to appear as book filled with hand-drawn sketches and notes on game mechanics to aid the player in gameplay.
Unlikely UI palette option

## Colours and Motifs

The whole game uses a deep dungeon themed colour palette, with blues, reds and greens applied to different areas.

### Heroes

Hero character designs use the colour palette below. With the array of skin tones to be chosen from *to be edited*

![Hero Pallette Updated](https://user-images.githubusercontent.com/127725811/230831901-aea07e91-34e9-4c59-9cea-ddc555fc6aad.png)
![skin tones](https://user-images.githubusercontent.com/127725811/230417616-4568f49c-3572-4a39-9e18-539b5c23fc48.png)
 
### Enemies

Enemy characters use the colour palette below, except for minor artistic accents. The ‘starred’ bright green colour is used for power elements on an enemy design, near the head; to represent mind control from the lich within the game’s lore.

![Enemy Pallette Updated](https://user-images.githubusercontent.com/127725811/230831879-83b4f90e-dbf3-4ba4-b379-43e3914ca581.png)
 
### Environment

Environment Designs will use the colour palette below. Any lanterns or sources of firelight within the environment will use the orange swatch. Any environment features that are controlled by the lich will use the green in the enemy palette.  

![Environment Pallette](https://user-images.githubusercontent.com/127725811/230417735-127eaf5c-8019-4f73-9f37-08afa7248d62.png)

### The Bright Green

The main enemy - The Lich - creates and controls all other enemies with mind control. The previously mentioned 'starred' bright green is a stylistic choice used to signify the control The Lich has over the world and the dungeon in particular. The green is used on enemies in exhibitions of their dark magic and around their heads.

It's been conceived that different environment additions could use this colour to tie into the hold that the lich has on the dungeon, making it visibly his lair.
 ![Basic Concept Art](https://user-images.githubusercontent.com/127725811/236617815-2b9ce22f-3064-4550-b390-ca27454ca207.jpg)
> _by Lee_
