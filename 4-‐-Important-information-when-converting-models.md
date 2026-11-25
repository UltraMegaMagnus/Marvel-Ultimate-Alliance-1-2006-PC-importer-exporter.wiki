- The **Rest Pose** is what the exporter takes into account when exporting, not the Pose Mode
- Any geometry with bone weights or sharing a material with weighted geometry will include skinning data upon export (Vertex Blend attribut). To export a model without bone weights, you must first remove its bones, and for extra precaution assign it a fresh new unique material that isn't shared with any rigged meshes. **Most of the time you won't need to care about this, it's just good to know.**
- The 4-weight per vertex rule limits each vertex to four influencing bones, meaning you cannot weight one vertex with more than 4 bones or in game that vertex will look very bad (usually pointing to origin).

Foot looks weird???
This is how they look in Blender, you just have to adjust to that.
<img width="504" height="744" alt="blender_jyvTiDkEBb" src="https://github.com/user-attachments/assets/06b631f5-994a-4c6b-a612-f657e4fd5375" />
