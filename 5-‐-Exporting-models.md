**Swap Color** is important, the export will take into account the color displayed in Blender, enabling this option swaps the red and blue channels.

**Actor (skins)**:

<img width="286" height="215" alt="blender_faFXIZi4Ai" src="https://github.com/user-attachments/assets/fdeb4372-bf87-44da-9e15-cff41b53b2ef" />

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
