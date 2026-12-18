Press N to show the N-Panel (the right sidebar with many addon label)
https://www.youtube.com/watch?v=brMVcALriEE

**Material settings**
What should be always default for skins:

<img width="289" height="806" alt="blender_kiE11raazW" src="https://github.com/user-attachments/assets/bc61f59a-b1ce-4a9c-b0a7-6640c1201e33" />

**Global Color State is a big one, it must be enabled to all material so model don't stay black while being affected by status effect.**

**Blend** for Lightsaber

**Alpha** for transparency
Your texture must have alpha or it won't work, try the two setting to see difference:
No Alpha:

<img width="750" height="630" alt="blender_Bswr2kY34w" src="https://github.com/user-attachments/assets/95bf5031-f694-4ae4-bf51-b8a435767456" />

Alpha 6:

<img width="685" height="696" alt="blender_hPBW2Npbdf" src="https://github.com/user-attachments/assets/db7fe135-3643-4f17-a946-32553564453d" />

Alpha 4:

<img width="640" height="662" alt="blender_Ccwkhhcvdw" src="https://github.com/user-attachments/assets/13a5293e-86f4-4e09-880e-d25eca60e87d" />

Normal:
Important note, MUA1 2006 PC version don't have usual standard normal texture (the PURPLE looking one that is very common), they instead pack them into a GREEN normal looking, the addon when IMPORTING any .igb already converts the GREEN looking texture into the PURPLE one in Blender, but when you EXPORT a model, it will be converted to GREEN normal.
For short, when you want to edit, add a custom normal, you must have PURPLE looking one, since the export will then convert it to GREEN.


The following are cubemap settings (Reflective armor like Iron Man, Silver Surfer):

<img width="300" height="463" alt="blender_2ZuO3ArS9h" src="https://github.com/user-attachments/assets/87dfdcff-e7e6-405e-b3c8-2f5446d6f6be" />

Material reflectance seems to be the intensity of the env

**Material Mode** is usually for UI model, you can ignore most of the time.

**TextureMatrixState** is to enable UV animation (if any), you can ignore most of the time.

**Collidable**, if you want to export collision, you must enable this.

**Others settings** 
They are rare so not tested thoroughly by modders.