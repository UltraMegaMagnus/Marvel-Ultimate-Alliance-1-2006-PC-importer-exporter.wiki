Materials are in the "Appearance" tab from the N-panel:

https://github.com/user-attachments/assets/c09e8bff-89ff-409a-9063-34d4ffc10ddf

Then you will see "Alchemy Object Property" and "Alchemy Shader" sections, the first one of for object properties such as collision, culling, the second one is materials settings which will be covered in this page.
You'll see a list of available materials to choose from. Be sure to convert your material to an Alchemy Shader so you can edit it properly, you'll see a conversion option for any import that are not vanilla. (Note: Any new materials you create in the Shading tab will automatically appear in this list.)

https://github.com/user-attachments/assets/4bd1ec66-6d65-4aee-ad33-a29d61c67aee

**Material settings**
What should be always default for skins:

<img width="289" height="806" alt="blender_kiE11raazW" src="https://github.com/user-attachments/assets/bc61f59a-b1ce-4a9c-b0a7-6640c1201e33" />

**Global Color State is a big one, it must be enabled to all materials so model don't stay black while being affected by status effect, note that you must not "Vertex color enabled at same time" or it won't work.**

**Blend** 
Mess around with it, you probably need transparency, it's used for Psylocke's Blade, Lightsabers and object simulating light rays.

https://github.com/user-attachments/assets/595f2bee-fd55-42af-bc8e-16ea7674797f

**Alpha** for transparency
Your texture must have alpha or it won't work, try the two setting to see difference:
No Alpha:

<img width="750" height="630" alt="blender_Bswr2kY34w" src="https://github.com/user-attachments/assets/95bf5031-f694-4ae4-bf51-b8a435767456" />

Alpha 6:

<img width="685" height="696" alt="blender_hPBW2Npbdf" src="https://github.com/user-attachments/assets/db7fe135-3643-4f17-a946-32553564453d" />

Alpha 4:

<img width="640" height="662" alt="blender_Ccwkhhcvdw" src="https://github.com/user-attachments/assets/13a5293e-86f4-4e09-880e-d25eca60e87d" />

**Normal:**
Important note, MUA1 2006 PC version don't have usual standard normal texture (the PURPLE looking one that is very common), they instead pack them into a GREEN normal looking, the addon when IMPORTING any .igb already converts the GREEN looking texture into PURPLE in Blender, but when you EXPORT a model, it will be converted to GREEN normal.
For short, when you want to edit, add a custom normal, you must have a PURPLE one, since the export will then convert it to GREEN.

**Cubemaps:**

It's used for environnement textures (Reflective armor like Iron Man, Silver Surfer, if you are unsure import one skin from Iron Man to understand it):

<img width="300" height="463" alt="blender_2ZuO3ArS9h" src="https://github.com/user-attachments/assets/87dfdcff-e7e6-405e-b3c8-2f5446d6f6be" />

**Material reflectance** seems to be the intensity of the env

**Material Mode** is usually for UI model, you can ignore most of the time.

**TextureMatrixState** is to enable UV animation (if any), it's rarely used, you can ignore this most of the time.

https://github.com/user-attachments/assets/cc86d5ef-6f67-4e75-a923-1700e9d21856

**Collidable**, if you want to export collision, you must enable this, this is not used for Actor (skin), mannequin, it's mostly used for models, props in map, such as object you can hold, break, collide into in game.

**Other settings** 
They are rare so not tested thoroughly by modders.