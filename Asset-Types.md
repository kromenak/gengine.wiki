G-Engine (both the original and the recreation hosted in this repo) is a data-driven engine that supports a variety of asset types. This page summarizes the different types of assets supported and how they relate to one another. This info can be useful for modding GK3 or developing entirely new content.

## Core Assets
These are low-level assets that act as building-blocks for other types of assets. These asset types are not unique to GK3 or G-Engine, and the OS probably supports opening these files with existing tools.

### Images (.BMP Files)
An image/texture file. Three types of BMP files are supported:

1. Uncompressed RGB 24 or 32 bits-per-pixel BMP images with a single color plane.
2. Uncompressed palettized 8 bits-per-pixel BMP images with a single color plane.
3. A proprietary(?) compressed image format.

Usually, uncompressed 24-bit RGB BMPs are used for UI elements. Uncompressed palettized 8-bit BMPs are used for some esoteric cases, such as walkable areas for different scenes. The compressed image format is used for 3D model and scene textures.

### Audio (.WAV Files)
An audio file. The engine only recognizes files with the ".WAV" extension as audio files, but two types of audio data are supported:

1. Uncompressed PCM data.
2. Compressed MP3 data.

Uncompressed PCM data is typically used for short sound effects and voice audio. Compressed MP3 data is used for longer music files, to save space.

## 3D Assets
These assets are used to define and render the 3D content in the game.

### 3D Models (.MOD Files)
A 3D model used to render characters and dynamic props in-game. These are usually used for 3D objects that need to move around or animate, or that need to be dynamically lit, but they can also be used for static 3D objects.

A 3D model consists of meshes and sub-meshes. Each sub-mesh can have a unique texture (BMP) asset assigned to it, to specify texture mapping for that part of the model.

Unfortunately, GK3 was released shortly before games started using skeletal animations for 3D models. As a result, GK3 models do not contain any skeletal data - only 3D vertex data. This means animations are achieved by moving each vertex individually. Overall, this is less efficient and a lot more difficult to author and maintain for the developers. For example, it means that if a 3D model is modified (vertices are added or removed), all animations for the 3D model also need to be modified to match. That is VERY inconvenient for 3D models with hundreds of animations.

### Scene Geometry (.BSP Files)
Similar to other 3D games from the 90s like Quake or Half-Life, GK3 uses BSP (binary space partition) files to represent the 3D geometry of the scenes/maps/levels that are used throughout the game.

The file format used in GK3 isn't exactly the same as other BSP formats (every game had slightly different needs), but the general idea is the same: a tree of nodes that is traversed to determine what is in front of the camera and should be rendered.

BSP ultimately consists of 3D polygons that are textured by referencing image files (similar to 3D models). However, BSP meshes are static (they cannot animate or move). Lighting is also applied when the scene loads and is static after that point.

### Scene Lightmaps (.MUL Files)
Lighting is applied to BSP by taking textures that may represent shadows or light colors and multiplying those textures with the scene textures (hence, the "MUL" extension). The effect of multiplying one texture with another is to tint the resulting texture. For example, if a gray lightmap texture is multiplied with a scene texture, that scene texture will look like it is in a shadow. Or, if a yellow/orange lightmap texture is multiplied with a scene texture, that scene texture will look like it is being illuminated by a yellow/orange light source.

Having scene lightmaps be separate from the scene geometry is a nice/clever optimization that allows the same BSP scene geometry to be used for locations at different times of day. For example, the "R25" BSP is used for the "Room 25" location in all timeblocks. However, there are different lightmaps applied for morning, afternoon, evening, and night.

This asset is really just a series of BMP texture assets that are stored within a single binary file. At runtime, it's expected that the surface count in the BSP asset matches the texture count in the lightmap asset. Each surface in the BSP then uses the corresponding texture in the MUL asset (e.g. surface index 0 in the BSP uses lightmap texture 0 in the MUL asset).



