## RoomMesh (.rmesh)
### Data Structure
1. Header ("RoomMesh")
2. Lightmap Texture ("xxx_lm", or if there are multiple: "xxx_lmX" or "xxx_lm_X")
2. * Recurring mesh definitions
   1. Texture of mesh (ie. "concretefloor.jpg")
   2. Mesh data
3. * Recurring entity definitions
   1. Name of entity (ie. "light")
   2. Any data that entity may hold (Float, Integer, Boolean, Vector3, Color255, String)
4. Optional Footer ("EOF" can be seen in some, but not actually read by the game)
### HexEd.it View of Simple Example
![image](https://github.com/KaliDitzy/scpcb/assets/132636591/4ffb1db0-ce74-4965-a47f-aad55a4ee8ea)
This is a file named *cube.rmesh*, in it is a simple mesh of a *128x128x128 unit* cube, with a light entity placed at *(0, 192, 0)*.
The light entity only has 4 *KeyValue*s, so its data is pretty simple, containing only its position, its range, its color as a Color255 (which appears to be represented via a String), and its intensity (in that order).
### Unknowns
It's currently unknown (to me, [KaliDitzy](https://github.com/KaliDitzy), at least) as to how the game is able to get the names of the *KeyValue*s, but this is something we'll learn later on.
#### ???
![image](https://github.com/KaliDitzy/scpcb/assets/132636591/c37f0def-6a2b-43d8-92a5-fc8aac521186)