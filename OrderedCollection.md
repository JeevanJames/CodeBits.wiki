[![NuGet](https://img.shields.io/nuget/v/CodeBits.EnumIterator)](https://www.nuget.org/packages/CodeBits.EnumIterator) 
[![NuGet](https://img.shields.io/nuget/dt/CodeBits.EnumIterator)](https://www.nuget.org/packages/CodeBits.EnumIterator) 
![.NET Support](https://img.shields.io/badge/.NET-Framework%203.5,%20NET%20Standard%202.0-orange) 
![C# Support](https://img.shields.io/badge/C%23-4.0%2B-orange)

An `OrderedCollection` is a collection whose items are always sorted.
Adding new items will always insert the item at the correct sort location, instead of simply adding it to the end of the collection.

Ordered collections have the following properties to determine their behavior:

Property | Type | Default | Description
---------|------|---------|------------
**`AllowDuplicates`** | `bool` | `false` | Specifies whether to allow duplicate values to be inserted.<br>Deciding whether two items are duplicates is governed by the comparison logic described below.
**`ReverseOrder`** | `bool` | `false` | Specifies whether to sort the collection in reverse order.

The following rules govern the sorting logic of the collection:
1. You can pass an `IComparer<T>` instance in a constructor, and this will used to compare items while sorting.
2. You can pass a `Comparer<T>` delegate in a constructor, and this will be used to compare items while sorting
3. If neither an `IComparer<T>` instance nor a `Comparison<T>` delegate is passed, the collection will attempt to use the type's `IComparable<T>` implementation, if available. If an `IComparable<T>` implementation is not found on the type, an exception is thrown.
4. If using a derived class, you can override the protected `Compare` method to define your own custom comparison logic that will override the above 3 behaviors.

Initializing an `OrderedCollection<T>` using it's constructors:
```cs
// Use a IComparer to do a case-insensitive string comparison
var items = new OrderedCollection<string>(StringComparer.OrdinalIgnoreCase);

// Use a Comparison delegate to compare based on string lengths
Comparison<string> logic = (x, y) => x.Length - y.Length;
var items = new OrderedCollection<string>(logic);

// Uses the string type's IComparable<> implementation to do comparisons
var items = new OrderedCollection<string>();
```

Overriding the `Compare` method to provide custom sorting logic in a derived class:
```cs
public class MyOrderedCollection : OrderedCollection<string>
{
    // Compares strings based on length and not value
    protected override int Compare(string x, string y)
    {
        return x.Length - y.Length;
    }
}
```
