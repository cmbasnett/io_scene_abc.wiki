This page describes the format for the ABC models found in No One Lives Forever.

# Data Types

## `STRING`
| Name   | Type         | Notes |
|--------|--------------|-|
| Length | `UINT16`
| Data   | `UINT8[Length]` | [ASCII-encoded](https://en.wikipedia.org/wiki/ASCII)

## `VECTOR`
| Name   | Type         | Offset | Notes |
|--------|--------------|--------|-|
| X      | `FLOAT32` | `0x00` 
| Y      | `FLOAT32` | `0x04` 
| Z      | `FLOAT32` | `0x08` 

## `QUATERNION`
| Name   | Type         | Notes |
|--------|--------------|-|
| W      | `FLOAT32`
| X      | `FLOAT32`
| Y      | `FLOAT32`
| Z      | `FLOAT32`

# Sections

## Header
| Name   | Type         | Notes |
|--------|--------------|-|
| Version | `UINT32 | Always `0x12`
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
| Pieces | `Piece[PieceCount]` | `0x08`

# Structures

## `PIECE`
| Name   | Type         | Notes |
|--------|--------------|-|
| Unknown Block | `BYTE[16]` | This could be extents `VECTOR` squished between two `INT16`s of unknown purpose.
| Name | `STRING`
| Face Count | `UINT32`
| Faces | `FACE[FACE_COUNT]`
| Vertex Count | `UINT32`
| Vertices | `VERTEX[VERTEX_COUNT]`

## `FACE`
| Name   | Type         | Notes |
|--------|--------------|-|
| Vertices | `VERTEX[3]`

## `VERTEX`
| Name   | Type         | Notes |
|--------|--------------|-|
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