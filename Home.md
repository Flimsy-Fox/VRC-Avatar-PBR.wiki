Welcome to the VRC-Avatar-PBR wiki!

Here you will find all of the properties of my shader defined.
-------------------------------------

**Number of Samples**: Sample count for reducing noise. 200 results in roughly a 10% performance drop.

**Lighting Multiplier**: May appear unrealisticly bright or dark in worlds with poor lighting. Adjust this value to compensate.

**Reflections Toggle**: Enables or disables reflection.

Albedo:

>**Color**: The tint of the main texture.

>**Albedo (RGB/RGBA)**: The main texture.

Specular:

>**Specular (BW)**: The specular map. Black is no reflection, white is total reflection.

>**Add Specular**: The amount of specular to add to the entire material.

Roughness:

>**Roughness (BW)**: The roughness map. Black is total smoothness, white is total roughness. _A smoothness map is the inverse of this._

>**Multiplier**: Multiplies the roughness by this value.

Normals:

>**Normal 1**: Normal map 1.

>**Normal 2**: Normal map 2.

>**Displacement map**: Toggle. If checked, treat the normal map as displacement.

>**Distance (mm)**: How much the displacement map affects the mesh, in distance.

Emission:

>**Emission Color**: The tint of the emission texture.

>**Emission (RGB)**: The emission texture.

>**Emission Mask (BW)**: Alpha channel of emission texture.

>**Emission Strength**: Brightness of emission.

>Glow in the Dark:

>>**Glow in the dark**: Enables or disables glow in the dark emissions.

>>**Glow in the dark max**: The maximum lighting level that glow in the dark will activate.

AudioLink:

>**Height (Meters)**: The Z height of the mesh used to normalize the AudioLink map. _Note that this is the height of the mesh (or UV), not the height of the object._

>**AudioLink Color Key**: Color key for AudioLink use.

>**AudioLink Key Range**: How much each color channel can deviate from the respective color key channel for use in the key.