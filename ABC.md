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
| WeightCount | `UINT32`
| PieceCount | `UINT32`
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
| Count | `uint32`
| Animations | `Animation[Count]`

## Sockets
| Name | Type | Notes |
|-|-|-|
| Count | `UINT32`
| Sockets | `Socket[Count]`

## AnimBindings
This section appears to be redundantly listing the `Extents` of each `Animation` in the file.

| Name | Type | Notes |
|-|-|-|
| Count | `uint32`
| AnimBindings | `AnimBinding[Count]`

# Data Types

## `String`
Strings are [length-prefixed](https://en.wikipedia.org/wiki/String_(computer_science)#Length-prefixed).

| Name | Type | Notes |
|-|-|-|
| Length | `uint16`
| Bytes | `uint8[length]` | [ASCII-encoded](https://en.wikipedia.org/wiki/ASCII) bytes.

## `Vector`
| Name | Type | Notes |
|-|-|-|
| X | `float32`
| Y | `float32`
| Z | `float32`

## `TexCoord`
| Name | Type | Notes |
|-|-|-|
| U | `float32`
| V | `float32`


## `Quaternion`
| Name | Type | Notes |
|-|-|-|
| W | `float32`
| X | `float32`
| Y | `float32`
| Z | `float32`

## `Piece`
| Name | Type | Notes |
|-|--|-|
| Unknown | `uint16`
| User Dimensions | `Vector`
| Unknown | `uint16`
| Name | `String`
| LODs | `LOD[LODCount]`

## `LOD`
| Name | Type | Notes |
|-|--|-|
| FaceCount | `uint32`
| Faces | `Face[FaceCount]`
| VertexCount | `uint32`
| Vertices | `Vertex[VertexCount]`

## `Face`
| Name | Type | Notes |
|-|-|-|
| Vertices | `FaceVertex[3]`

## `FaceVertex`
| Name | Type | Notes |
|-|-|-|
| Texcoord | `TexCoord`
| Vertex Index | `uint16`

## `Vertex`
| Name | Type | Notes |
|-|-|-|
| WeightCount | `uint32`
| Weights | `Weight[WeightCount]`
| Location | `Vector`
| Normal | `Vector`

## `Weight`
| Name   | Type         | Notes |
|--------|--------------|-|
| NodeIndex | `uint32`
| Location | `Vector`
| Bias | `float32`

## `Node`
| Name | Type | Notes |
|-|-|-|
| Name | `String`
| Index | `uint16`
| Unknown | `uint8`
| Matrix | `float32[16]`
| ChildCount | `uint32`

## `Animation`
| Name | Type | Notes |
|-|-|-|
| Extents | `Vector`
| Name | `String`
| Unknown | `int32` | Value is `-1` the vast majority of the time, though there are some exceptions (see `PLAYERBASE.ABC` and `DOG_ACTION.ABC`).
| Interpolation Time | `uint32` | The time, in milliseconds, it takes to interpolate playing this this animation.
| KeyframeCount | `uint32`
| Keyframes | `Keyframe[KeyframeCount]`
| Keyframe Transforms | `KeyframeTransform[NodeCount][KeyframeCount]`

## `Keyframe`
| Name | Type | Notes |
|-|-|-|
| Time | `uint32` | The time, in milliseconds, that this key-frame appears at in the animation.
| String | `String` | This string provides animation-based cues to the game code.

## `KeyframeTransform`
| Name | Type | Notes |
|-|-|-|
| Location | `Vector` |
| Rotation | `Quaternion` |

## `AnimBinding`

| Name | Type | Notes |
|-|-|-|
| Name | `String`
| Extents | `Vector`
| Origin | `Vector`

## `Socket`
| Name | Type | Notes |
|-|-|-|
| Node Index | `uint32`
| Name | `String`
| Rotation | `Quaternion`
| Location | `Vector`