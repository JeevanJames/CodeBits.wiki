[![NuGet](https://img.shields.io/nuget/v/CodeBits.PasswordGenerator)](https://www.nuget.org/packages/CodeBits.PasswordGenerator) 
[![NuGet](https://img.shields.io/nuget/dt/CodeBits.PasswordGenerator)](https://www.nuget.org/packages/CodeBits.PasswordGenerator)

`PasswordGenerator` is a class that contains multiple overloads of a static method called `Generate` that takes up to 3 parameters:
1. **length**: The length of the password to generate
2. **characters**: Set of allowed characters in the password. This is an enum type. You cannot specify individual characters.
3. **excludeCharacters**: Collection of characters that should not be allowed in the password.

The class also has a corresponding set of overloads (`GenerateSecure`) for generating a `SecureString` instance.

## Examples
```cs
// Create a 12 characters long password, containing letters, numbers, punctuations and spaces
string password = PasswordGenerator.Generate(12);
// or
string password = PasswordGenerator.Generate(12, PasswordCharacters.All);

// Create a 8 character long password, containing lower-case letters and numbers only
string password = PasswordGenerator.Generate(8,
    PasswordCharacters.LowercaseLetters | PasswordCharacters.Numbers);

// Create a 10 character long password, containing letters and numbers, but excluding
// letters 'O', 'l', 'I', 'S' and numbers 0, 1, 5
string password = PasswordGenerator.Generate(10, PasswordCharacters.AlphaNumeric, "OlIS015");

// Create a 10 character long secure password containing alpha-numeric characters
SecureString password = PasswordGenerator.GenerateSecure(10,
    PasswordCharacters.AlphaNumeric);
```

## `PasswordCharacters` enum:
```cs
[Flags]
public enum PasswordCharacters
{
    LowercaseLetters = 0x01,
    UppercaseLetters = 0x02,
    Numbers = 0x04,
    Punctuations = 0x08,
    Space = 0x10,
    AllLetters = LowercaseLetters | UppercaseLetters,
    AlphaNumeric = AllLetters | Numbers,
    All = AllLetters | Numbers | Punctuations | Space,
}
```
