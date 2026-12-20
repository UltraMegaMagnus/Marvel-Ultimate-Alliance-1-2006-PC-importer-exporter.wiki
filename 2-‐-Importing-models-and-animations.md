**Importing Model**

Press "N" in your keyboard to open the N-Panel which is the sidebar with addon labed in sideway text, look for the "Alchemy" one:

https://github.com/user-attachments/assets/de2cfe8a-6979-4e50-b0a7-f12a70c3c788

Pick a skin file, model or mannequin .igb:

https://github.com/user-attachments/assets/0514c07c-e759-4229-bbc0-b66dff4e9ef6

**Swap Color** is important, due to many difference on how model were converted amongs modders and games the default setting is not bulletproof, so you need to test and trial to know if you need to use that feature to get color right in Blender, if the colors come up wrong, close Blender, then import the model again but this time enable "Swap Color".

**Importing Animations**

To import animation, you must have imported first a model, then select its armature (usually "ActorRoot" or "Bip01"), then import animation:
https://www.youtube.com/watch?v=2diE1NXCNJ0

**Explanation of settings**
MUA don't have forward and back movement (travel movement) build into the root bone (Bip01), instead it is put into the "Motion" bone.
As such Bip01 is static and Motion bone gets the travel movement.
By default the import are like that, that is the expected game behavior, if you want to load vanilla animation, you shoud import a vanilla model, then a vanilla animation with "support vanilla skeleton to have 1:1 animation":

<img width="525" height="67" alt="blender_CcLdJ9VJDW" src="https://github.com/user-attachments/assets/2a5ebed4-eea9-4c96-94af-8b4f57a4b6ca" />

If you want to have Bip01 animated like how normal game do, tick "Transfer Motion to Bip01".
The other settings are made to import animation to converted model with different skeleton, this is useful to test deformation and posing mannequin:

<img width="518" height="87" alt="blender_WnSqi6bf9w" src="https://github.com/user-attachments/assets/fec59386-bbc9-4445-abd4-f1479e95d7a2" />
