**Exporting Model**

Press "N" in your keyboard to open the N-Panel which is the sidebar with addon labed in sideway text, look for the "Alchemy" one, then go to the "Export" tab.

**Swap Color** is important, the export will take into account the color displayed in Blender, enabling this option swaps the red and blue channels.

**Actor (skins)**:

<img width="286" height="215" alt="blender_faFXIZi4Ai" src="https://github.com/user-attachments/assets/fdeb4372-bf87-44da-9e15-cff41b53b2ef" />

Here you can export and choose the targeted game and the model type, Actor is for skin, model for anything without skeleton and mannequin is self-explanatory.

https://github.com/user-attachments/assets/8cc794ce-7370-4a3e-9329-de1cf0c96c53

Skin ID:

<img width="289" height="479" alt="blender_JCVPGa5ydj" src="https://github.com/user-attachments/assets/37baee8f-d28b-4712-80ec-8ce80835a437" />

This is the internal number of Actor (skins), this is checked in game by characters having a skin swapping powers, such as Human Torch, Emma Frost or Arcade Bot, if you don't input any internal number, it will put a default value 0000, you can then edit this with Alchemy or just edit the number directly before exporting.

"Bounding Box"
It's likely an invisible 3D box wrapped around the model that tells the game where the character is and how much space it takes up, leave default setting for that, the exact usage in game is unclear.
MUA1 skins doesn't use it, XML2 skins do, all models uses it, no matter the game.

**Generate mipmap**
Mipmap generation creates smaller, softer copies of a texture so distant objects look smooth and load faster without flickering, it's up to you, this helps greatly if the texture look jagged in game.

**Export Animation** 
Use this if you have animated UV.
For setting, the relevant parts is the animation type, use "Repeat" if your animation is repeating, looping, "Bounce" for repeating the animation but backwards, "Clamp" to play the animation once and stop, "Loop" is useless AFAIK, prefer "Repeat".
Make sure your frame range in Blender is matching your animation lenght.

**Model and mannequin:**
igCollideHull is to generate collision object, such as Captain America's shield, Silver Surfer's surboard and especially props, objects from maps you can interact with.

The flag "collidable" must be enabled if you want to export collision inAlchemy Object Property:

<img width="282" height="137" alt="blender_UPP9K8Ac5S" src="https://github.com/user-attachments/assets/9b9b6b9e-1fc2-446a-b182-385bd433784a" />
