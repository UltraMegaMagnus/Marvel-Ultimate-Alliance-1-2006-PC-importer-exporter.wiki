- The **Rest Pose** is what the exporter takes into account when exporting, not the Pose Mode.

- Any geometry with bone weights or sharing a material with weighted geometry will include skinning data upon export (Vertex Blend attribute). To export a model without bone weights, you must first remove its bones, and for extra precaution assign it a fresh new unique material that isn't shared with any rigged meshes. **Most of the time you won't need to care about this, it's just good to know.**

- **The 4-weight per vertex rule limits** each vertex to four influencing bones, meaning you cannot weight one vertex with more than 4 bones or in game that vertex will look very bad (usually pointing down to origin).

- Don't leave useless objects in your scene before exporting as it could affects negatively the rig, filesize.

- About filesize, do optimize your textures, polycount, the filesize is a good reference to know if the game can handle it, above 10mb, the .igb will affect negatively performance for PC version.
Note that XML1 Xbox and MUA2 Wii have limited filesize, polycount, texture size compared to PC version.

-About backface culling and outline, PSP, Wii version uses single weight instead or blend weight, for short I suspect this is the reason backface culling is not working for PSP, WII export currently or it's a bug from exporter.