This page describes the format for the ABC models found in No One Lives Forever.

# Sections
The file lists various sections consecutively. Each section begins with it's type, followed by an absolute offset to the next section. The data that follows in the section is dependent on the section's type (see Section Data).

## Section

| Name | Type | Notes |
|-|-|-|
| Type | `STRING`
| Next Section Offset | `UINT32` | Offset is relative to the beginning of the file.
| Data | Variable (see below)

## Section Data

## Header
| Name | Type | Notes |
|-|-|-|
| Version | `UINT32` |
| Keyframe Count | `UINT32` | 
| Animation Count | `UINT32`
| Node Count | `UINT32`
| Piece Count | `UINT32`
| Child Model Count | `UINT32`
| Face Count |  `UINT32`
| Vertex Count | `UINT32`
| Weight Count | `UINT32`
| LOD Count | `UINT32`
| Socket Count | `UINT32`
| Weight Set Count | `UINT32`
| String Count | `UINT32`
| String Length Total | `UINT32`
| Command String | `STRING`
| Internal Radius | `FLOAT32`
| LOD Distance Count | `UINT32`
| Padding | `BYTE[60]` | This is a bitfield of zeroes in every file in the game.
| LOD Distances | `FLOAT32[LOD Distance Count]`

## Pieces
| Name | Type | Notes |
|-|-|-|
| Weight Count | `UINT32`
| Piece Count | `UINT32`
| Pieces | `PIECE[PIECE_COUNT]`

## Nodes
The nodes block is a flat list of the nodes in [depth-first traversal order](https://en.wikipedia.org/wiki/Depth-first_search).

| Name | Type | Notes |
|-|-|-|
| Nodes  | `NODE[NODE_COUNT]` | 

## ChildModels
The term "Child Models" actually seems like a bit of a misnomer, since this is used to inherit the animations of *other* models. A more appropriate name might be "Base Models". It's interesting to note that the number of base models appears to be one more than it actually is. The first entry appears to be a `ChildModel` with an empty name.

| Name | Type | Notes |
|-|-|-|
| Count | `UINT16` | 
| ChildModels | `ChildModel[ChildModelCount]`

## Animation
| Name | Type | Notes |
|-|-|-|
| Count | `UINT32`
| Animations | `ANIMATION[COUNT]`

## Sockets
| Name | Type | Notes |
|-|-|-|
| Count | `UINT32`
| Sockets | `Socket[Count]`

## AnimBindings
This section appears to be redundantly listing the `Extents` of each `Animation` in the file.

| Name | Type | Notes |
|-|-|-|
| Count | `UINT32`
| AnimBindings | `AnimBinding[Count]`

# Data Types

## `String`
Strings are [length-prefixed](https://en.wikipedia.org/wiki/String_(computer_science)#Length-prefixed).

| Name | Type | Notes |
|-|-|-|
| length | `uint16`
| bytes | `uint8[length]` | [ASCII-encoded](https://en.wikipedia.org/wiki/ASCII) bytes.

## `VECTOR`
| Name | Type | Notes |
|-|-|-|
| X | `FLOAT32`
| Y | `FLOAT32`
| Z | `FLOAT32`

## `TEXCOORD`
| Name | Type | Notes |
|-|-|-|
| U | `FLOAT32`
| V | `FLOAT32`


## `QUATERNION`
| Name | Type | Notes |
|-|-|-|
| W | `FLOAT32`
| X | `FLOAT32`
| Y | `FLOAT32`
| Z | `FLOAT32`

## `PIECE`
| Name | Type | Notes |
|-|--|-|
| Unknown | `UINT16`
| User Dimensions | `VECTOR`
| Unknown | `UINT16`
| Name | `STRING`
| LODs | `LOD[LOD_COUNT]`

## `LOD`
| Name | Type | Notes |
|-|--|-|
| FaceCount | `UINT32`
| Faces | `Face[FaceCount]`
| VertexCount | `UINT32`
| Vertices | `Vertex[VertexCount]`

## `FACE`
| Name | Type | Notes |
|-|-|-|
| Vertices | `FACE_VERTEX[3]`

## `FACE_VERTEX`
| Name | Type | Notes |
|-|-|-|
| Texcoord | `TEXCOORD`
| Vertex Index | `UINT16`

## `VERTEX`
| Name | Type | Notes |
|-|-|-|
| Weight Count | `UINT32`
| Weights | `WEIGHT[WEIGHT_COUNT]`
| Location | `VECTOR`
| Normal | `VECTOR`

## `WEIGHT`
| Name   | Type         | Notes |
|--------|--------------|-|
| Node Index | `UINT32`
| Location | `VECTOR`
| Bias | `FLOAT32`

## `NODE`
| Name   | Type         | Notes |
|--------|--------------|-|
| Name | `STRING`
| Index | `UINT16`
| Unknown | `UINT8`
| Matrix | `FLOAT32[16]`
| Child Count | `UINT32`

## `ANIMATION`

| Name | Type | Notes |
|-|-|-|
| Extents | `VECTOR`
| Name | `STRING`
| Unknown | `INT32` | 
| Framerate | `UINT32`
| Keyframe Count | `UINT32`
| Keyframes | `KEYFRAME[KEYFRAME_COUNT]`
| Keyframe Transforms | `KEYFRAME_TRANSFORM[NODE_COUNT][KEYFRAME_COUNT]`

> `Unknown` value is -1 the vast majority of the time. The only exceptions are in `CHARS\MODELS\BASEMODEL.ABC` and `CHARS\MODELS\DOG_ACTION.ABC`, where `0` and `18` can be found.

## `KEYFRAME`
| Name | Type | Notes |
|-|-|-|
| Time | `UINT32` | The time, in milliseconds, that this key-frame appears at in the animation.
| Name | `STRING` | Most of the time, this is empty, though it appears this string is used to trigger certain actions such as playing sounds.

## `KEYFRAME_TRANSFORM`
| Name | Type | Notes |
|-|-|-|
| Location | `VECTOR` |
| Rotation | `QUATERNION` |

## `ANIM_BINDING`

| Name | Type | Notes |
|-|-|-|
| Name | `STRING`
| Extents | `VECTOR`
| Origin | `VECTOR`

## `SOCKET`

| Name | Type | Notes |
|-|-|-|
| Node Index | `UINT32`
| Name | `STRING`
| Unknown | `BYTE[8]`
| Unknown | `FLOAT32`
| Unknown | `BYTE[8]`
| Location | `VECTOR`