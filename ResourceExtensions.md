[![NuGet](https://img.shields.io/nuget/v/CodeBits.ResourceExtensions)](https://www.nuget.org/packages/CodeBits.ResourceExtensions)
[![NuGet](https://img.shields.io/nuget/dt/CodeBits.ResourceExtensions)](https://www.nuget.org/packages/CodeBits.ResourceExtensions)
![.NET Support](https://img.shields.io/badge/.NET-NET%20Standard%202.1-orange?style=flat-square)
![C# Support](https://img.shields.io/badge/C%23-8.0%2B-orange?style=flat-square)

Extension methods on the `Assembly` class to load embedded resources as strings and byte arrays. Other CodeBits packages will provide support for additional formats such as JSON.

For methods that return collections, you can enable `IAsyncEnumerable<>` returns by defining the compiler symbol `CODEBITS_ASYNC_ENUMERABLE`. If not defined, the methods return `Task<IEnumerable<>>`.

## Load resource as string
```cs
// Get an assembly to load resource from.
Assembly assembly = Assembly.GetEntryAssembly();

// Load from resource name.
string str = await assembly.LoadResourceAsStringAsync("My.Resource.Name.txt");

// Load from namespace-scoped type and resource name.
string str = await assembly.LoadResourceAsStringAsync(typeof(MyType),
    "My.Relative.Resource.Name.txt");
```

## Load resource as lines (string array)
```cs
// Get an assembly to load resource from.
Assembly assembly = Assembly.GetEntryAssembly();

// Load from resource name (Task).
IEnumerable<string> lines = await assembly.LoadResourceAsLinesAsync("My.Resource.Name.txt");

// Load from namespace-scoped type and resource name (Task).
IEnumerable<string> lines = await assembly.LoadResourceAsLinesAsync(typeof(MyType),
    "My.Relative.Resource.Name.txt");

// Load from resource name (IAsyncEnumerable)
IAsyncEnumerable<string> lines = assembly.LoadResourceAsLinesAsync("My.Resource.Name.txt");
await foreach (string line in lines) {}

// Load from namespace-scoped type and resource name (IAsyncEnumerable).
IAsyncEnumerable<string> lines = assembly.LoadResourceAsLinesAsync(typeof(MyType),
    "My.Resource.Name.txt");
await foreach (string line in lines) {}
```

## Load resource as byte array
```cs
// Get an assembly to load resource from.
Assembly assembly = Assembly.GetEntryAssembly();

// Load from resource name.
byte[] bytes = await assembly.LoadResourceAsBinaryAsync("My.Resource.Name.bin");

// Load from namespace-scoped type and resource name.
byte[] bytes = await assembly.LoadResourceAsBinaryAsync(typeof(MyType),
    "My.Relative.Resource.Name.bin");
```

## Load resource as custom format
The `LoadResourceAsync` extension method overloads allows you to specify a custom delegate to convert the resource stream, string or byte array to a custom type.

```cs
// Get an assembly to load resource from.
Assembly assembly = Assembly.GetEntryAssembly();

// Load from resource name.
Customer customer = await assembly.LoadResourceAsync<Customer>("My.Resource.Name.bin",
    async stream => await JsonSerializer.DeserializeAsync<Customer>(stream));

// Load from namespace-scoped type and resource name.
Customer customer = await assembly.LoadResourceAsBinaryAsync(typeof(MyType),
    "My.Relative.Resource.Name.bin",
    async stream => await JsonSerializer.Deserializer<Customer>(stream));
```

## Load multiple resources at a time
The `LoadResourcesAsync` extension method overloads allow you to load multiple resources from a single call. These methods return an `IEnumerable<EmbeddedResource<T>>` or `IAsyncEnumerable<EmbeddedResource<T>>` depending on whether the `CODEBITS_ASYNC_ENUMERABLE` compiler symbol is defined or not. The returned key/value pairs represent the name of the resource and its contents (converted to type `T` using the `converter` delegate parameter).

For strings and byte arrays, there are two shortcut methods `LoadResourcesAsStrings` and `LoadResourcesAsBinary`.

```cs
// Get an assembly to load resource from.
Assembly assembly = Assembly.GetEntryAssembly();

// Load all text resources and convert to uppercase (Task)
IEnumerable<EmbeddedResource<string>> resources = await assembly.LoadResourcesAsync(
    resource => resource.EndsWith(".txt"),
    (str, _) => Task.FromResult(str.ToUppercase()));
```
