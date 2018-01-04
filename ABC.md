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
| Name   | Type         | Notes |
|--------|--------------|-|
| Version | `UINT32` | Always `0x12`?
| Unknown | `UINT32`
| Animation Count | `UINT32`
| Node Count | `UINT32`
| Piece Count | `UINT32`
| Unknown | `UINT32`
| Face Count |  `UINT32`
| Vertex Count | `UINT32`
| Weight Count | `UINT32`
| Unknown | `UINT32`
| Socket Count | `UINT32`
| Unknown | `UINT32`
| Unknown | `UINT32`
| Unknown | `UINT32`

## Pieces
| Name   | Type         | Offset | Notes |
|--------|--------------|--------|-|
| Weight Count | `UINT32` | `0x00`
| Piece Count | `UINT32` | `0x04`
| Pieces | `PIECE[PIECE_COUNT]` | `0x08`

## Nodes
The nodes block is a flat list of the nodes in [depth-first traversal order](https://en.wikipedia.org/wiki/Depth-first_search).

| Name   | Type         | Notes |
|--------|--------------|-|
| Nodes  | `NODE[NODE_COUNT]` | 

## ChildModels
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

## `STRING`
Strings are [length-prefixed](https://en.wikipedia.org/wiki/String_(computer_science)#Length-prefixed).

| Name | Type | Notes |
|-|-|-|
| Length | `UINT16`
| Bytes  | `BYTE[LENGTH]` | [ASCII-encoded](https://en.wikipedia.org/wiki/ASCII) bytes.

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
| unknown | `BYTE[16]` | This could be extents `VECTOR` squished between two `INT16`s of an unknown purpose.
| name| `STRING`
| face_count| `UINT32`
| faces | `Face[FaceCount]`
| vertex_count | `UINT32`
| vertices | `VERTEX[VERTEX_COUNT]`

## `FACE`
| Name   | Type         | Notes |
|--------|--------------|-|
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
| Unknown | `INT32` | Always `-1`
| Framerate | `UINT32`
| Keyframe Count | `UINT32`
| Keyframes | `KEYFRAME[KEYFRAME_COUNT]`
| Keyframe Transforms | `KEYFRAME_TRANSFORM[NODE_COUNT][KEYFRAME_COUNT]`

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