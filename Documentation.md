## RoomMesh (.rmesh)
### Data Structure
1. Header ("RoomMesh")
2. Lightmap Texture ("xxx_lm", or if there are multiple: "xxx_lmX" or "xxx_lm_X")
2. * Recurring mesh definitions
   1. Texture of mesh (ie. "concretefloor.jpg")
   2. Mesh data
3. * Recurring entity definitions
   1. Name of entity (ie. "light")
   2. Any data that entity may hold (float, integer, vector3, color255, etc)
4. Optional Footer ("EOF" can be seen, but not actually read by the game)
### HexEd.it View of Simple Example
![image](https://github.com/KaliDitzy/scpcb/assets/132636591/4ffb1db0-ce74-4965-a47f-aad55a4ee8ea)
