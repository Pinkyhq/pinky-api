# CFrame

## Constructors

| Signature | Notes |
| --- | --- |
| `CFrame CFrame.new()` |  |
| `CFrame CFrame.new(Vector3 position)` |  |
| `CFrame CFrame.new(Vector3 position, Vector3 lookAt)` |  |
| `CFrame CFrame.new(number x, number y, number z)` |  |
| `CFrame CFrame.new(number x, number y, number z, number qX, number qY, number qZ, number qW)` |  |
| `CFrame CFrame.new(number x, number y, number z, number R00, number R01, number R02, number R10, number R11, number R12, number R20, number R21, number R22)` |  |
| `CFrame CFrame.fromEulerAnglesXYZ(number rx, number ry, number rz)` |  |
| `CFrame CFrame.Angles(number rx, number ry, number rz)` |  |
| `CFrame CFrame.fromEulerAnglesYXZ(number rx, number ry, number rz)` |  |
| `CFrame CFrame.fromOrientation(number rx, number ry, number rz)` |  |
| `CFrame CFrame.fromAxisAngle(Vector3 v, number r)` |  |

## Properties

| Signature | Notes |
| --- | --- |
| `Vector3 CFrame.p` |  |
| `Number CFrame.X` | Also `x` |
| `Number CFrame.Y` | Also `y` |
| `Number CFrame.Z` | Also `z` |
| `Vector3 CFrame.lookVector` |  |
| `Vector3 CFrame.rightVector` |  |
| `Vector3 CFrame.upVector` |  |

## Functions

| Signature | Notes |
| --- | --- |
| `CFrame CFrame:inverse()` |  |
| `CFrame CFrame:lerp(CFrame goal, float alpha)` | Also `Lerp` |
| `CFrame CFrame:toWorldSpace(CFrame cf)` |  |
| `CFrame CFrame:toObjectSpace(CFrame cf)` |  |
| `Vector3 CFrame:pointToWorldSpace(Vector3 v3)` |  |
| `Vector3 CFrame:pointToObjectSpace(Vector3 v3)` |  |
| `Vector3 CFrame:vectorToWorldSpace(Vector3 v3)` |  |
| `Vector3 CFrame:vectorToObjectSpace(Vector3 v3)` |  |
| `Tuple CFrame:components()` |  |
| `Tuple CFrame:toEulerAnglesXYZ()` |  |
| `Tuple CFrame:toEulerAnglesYXZ()` |  |
| `Tuple CFrame:toOrientation()` |  |
| `Tuple CFrame:toAxisAngle()` |  |

## Operators

- `+`
- `-`
- `*`
- `==`
