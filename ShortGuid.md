[![NuGet](https://img.shields.io/nuget/v/CodeBits.ShortGuid)](https://www.nuget.org/packages/CodeBits.ShortGuid)
[![NuGet](https://img.shields.io/nuget/dt/CodeBits.ShortGuid)](https://www.nuget.org/packages/CodeBits.ShortGuid)
![.NET Support](https://img.shields.io/badge/.NET-NET%20Standard%202.1-orange?style=flat-square)
![C# Support](https://img.shields.io/badge/C%23-8.0%2B-orange?style=flat-square)

Provides a shorter, URL-friendly and more readable globally unique identifier (GUID). Short GUIDs are based on GUIDs, but are base-64 encoded and stripped of URL-unsafe characters. They are always 22 character in length. They can contain upper-case and lower-case characters, underscores and hyphens.

Some examples of short GUIDs:
```
OSt75kKga0KPsHXNG0zVOw
STVUhVGZ8k-LEKO8AHRQtg
Nik5UuodyUawej_BUENQNw
4xcB0na1oE6h5xYhF5mr-A
```

Short GUIDs are created from a GUID, either through implicit conversion or through their constructor:
```cs
// Implicit conversion. Cannot use `var` to declare the variable.
ShortGuid sguid = Guid.NewGuid();

// Using constructor. Can use `var` here.
var sguid = new ShortGuid(Guid.NewGuid());
```

If you don't want to pass in a GUID, you can create a short GUID using the `NewValue` static method, which is equivalent to passing in a `Guid.NewGuid()`.
```cs
ShortGuid sguid = ShortGuid.NewValue();
```

`ShortGuid` has implicit conversions to and from `GUID` and `string`.
```cs
// Implicit conversion from GUID
ShortGuid sguid = Guid.NewGuid();

// Implicit conversion to GUID
Guid guid = sguid;

// Implicit conversion from string
string sguidStr = "<a short guid string value>";
ShortGuid sguid = sguidStr;

// Implicit conversion to string
string sguidStr = sguid;

// This can also be done with ToString()
string sguidStr = sguid.ToString();
```

`ShortGuid` has static `Parse` and `TryParse` methods.
```cs
// Parse method
// This can throw ArgumentNullException or ArgumentException, if the string is invalid.
ShortGuid sguid = ShortGuid.Parse("<string to parse>");

// TryParse method
if (!ShortGuid.TryParse("<string to parse>", out ShortGuid sguid))
    Console.WriteLine("Not a valid short GUID");
```

`ShortGuid` provides a type converter to convert to and from strings.
```cs
TypeConverter converter = TypeDescriptor.GetConverter(typeof(ShortGuid));

// Outputs 'true'
Console.WriteLine(converter.CanConvertTo(typeof(string)));

// Converts ShortGuid to string
ShortGuid sguid = ShortGuid.NewValue();
string str = (string)converter.ConvertTo(sguid, typeof(string));

// Outputs 'true'
Console.WriteLine(converter.CanConvertFrom(typeof(string)));

// Converts string to ShortGuid
ShortGuid anotherSguid = (ShortGuid)converter.ConvertFrom(str);
```
