[![NuGet](https://img.shields.io/nuget/v/CodeBits.ByteArrayHelper)](https://www.nuget.org/packages/CodeBits.ByteArrayHelper) 
[![NuGet](https://img.shields.io/nuget/dt/CodeBits.ByteArrayHelper)](https://www.nuget.org/packages/CodeBits.ByteArrayHelper)

## General methods
| Method | Description |
|--------|-------------|
| `ZeroOut` | Zeroes out all the elements in a byte array |
| `Fill` | Sets the elements in a byte array to a specific value |
| `IsEqualTo` | Checks whether two byte arrays are equal based on their content. |
| `IsNullOrEmpty` | Checks whether a byte array is `null` or has no elements. |
| `IsNullOrZeroes` | Checks whether a byte array is `null`, empty or all it's values are zero. |
| `ToString` | Creates a string from a byte array that concatenates each item in the array, separated by the specified delimiter. |

## Byte sequence methods
| Method | Description |
|--------|-------------|
| `GetBytesUptoSequence` | Get all the bytes in a byte array up to a specific sequence of bytes. |
| `IndexOfSequence` | Returns the index of a byte sequence within a byte array. |
| `IndexOfSequences` | Returns all the indices of a byte sequence within a byte array. |
| `SplitBySequence` | Splits a byte array by a specific byte sequence. |
