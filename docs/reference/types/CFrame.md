# CFrame

A data type that represents both a 3D position and orientation.

## Constructors

| Signature | Description | Notes |
| --- | --- | --- |
| `CFrame CFrame.new()` | Constructs a coordinate frame from a position and optional orientation, or the identity frame with no arguments. |  |
| `CFrame CFrame.new(Vector3 position)` | Constructs a coordinate frame from a position and optional orientation, or the identity frame with no arguments. |  |
| `CFrame CFrame.new(Vector3 position, Vector3 lookAt)` | Constructs a coordinate frame from a position and optional orientation, or the identity frame with no arguments. |  |
| `CFrame CFrame.new(number x, number y, number z)` | Constructs a coordinate frame from a position and optional orientation, or the identity frame with no arguments. |  |
| `CFrame CFrame.new(number x, number y, number z, number qX, number qY, number qZ, number qW)` | Constructs a coordinate frame from a position and optional orientation, or the identity frame with no arguments. |  |
| `CFrame CFrame.new(number x, number y, number z, number R00, number R01, number R02, number R10, number R11, number R12, number R20, number R21, number R22)` | Constructs a coordinate frame from a position and optional orientation, or the identity frame with no arguments. |  |
| `CFrame CFrame.fromEulerAnglesXYZ(number rx, number ry, number rz)` | Builds a rotation from angles in radians in X, Y, Z order. |  |
| `CFrame CFrame.Angles(number rx, number ry, number rz)` | Equivalent to `CFrame.fromEulerAnglesXYZ`. |  |
| `CFrame CFrame.fromEulerAnglesYXZ(number rx, number ry, number rz)` | Builds a rotation from angles in radians in Y, X, Z order. |  |
| `CFrame CFrame.fromOrientation(number rx, number ry, number rz)` | Equivalent to `CFrame.fromEulerAnglesYXZ`. |  |
| `CFrame CFrame.fromAxisAngle(Vector3 v, number r)` | Returns a rotated `CFrame` from a unit `Vector3` and a rotation in radians. |  |

## Properties

| Signature | Description | Notes |
| --- | --- | --- |
| `Vector3 CFrame.p` | The 3D position of the `CFrame`. |  |
| `Number CFrame.X` | The X coordinate of the position. | Also `x` |
| `Number CFrame.Y` | The Y coordinate of the position. | Also `y` |
| `Number CFrame.Z` | The Z coordinate of the position. | Also `z` |
| `Vector3 CFrame.lookVector` | The forward direction, opposite the local Z axis. |  |
| `Vector3 CFrame.rightVector` | The right-direction component of the `CFrame` object's orientation. |  |
| `Vector3 CFrame.upVector` | The up-direction component of the `CFrame` object's orientation. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `CFrame CFrame:inverse()` | Returns the inverse of the `CFrame`. |  |
| `CFrame CFrame:lerp(CFrame goal, float alpha)` | Returns a `CFrame` interpolated between itself and `goal` by the fraction `alpha`. | Also `Lerp` |
| `CFrame CFrame:toWorldSpace(CFrame cf)` | Receives one or more `CFrame` objects and returns them transformed from object to world space. |  |
| `CFrame CFrame:toObjectSpace(CFrame cf)` | Receives one or more `CFrame` objects and returns them transformed from world to object space. |  |
| `Vector3 CFrame:pointToWorldSpace(Vector3 v3)` | Receives one or more `Vector3` objects and returns them transformed from object to world space. |  |
| `Vector3 CFrame:pointToObjectSpace(Vector3 v3)` | Receives one or more `Vector3` objects and returns them transformed from world to object space. |  |
| `Vector3 CFrame:vectorToWorldSpace(Vector3 v3)` | Receives one or more `Vector3` objects and returns them rotated from object to world space. |  |
| `Vector3 CFrame:vectorToObjectSpace(Vector3 v3)` | Receives one or more `Vector3` objects and returns them rotated from world to object space. |  |
| `Tuple CFrame:components()` | Returns the position followed by the nine entries of the rotation matrix. |  |
| `Tuple CFrame:toEulerAnglesXYZ()` | Returns rotation angles in radians for the X, Y, Z rotation order. |  |
| `Tuple CFrame:toEulerAnglesYXZ()` | Returns rotation angles in radians for the Y, X, Z rotation order. |  |
| `Tuple CFrame:toOrientation()` | Returns the approximate angles (in radians) that could be used to generate the `CFrame` using the YXZ rotation order. |  |
| `Tuple CFrame:toAxisAngle()` | Returns a tuple containing a unit `Vector3` axis and a rotation angle in radians. |  |

## Operators

- `+`
- `-`
- `*`
- `==`
