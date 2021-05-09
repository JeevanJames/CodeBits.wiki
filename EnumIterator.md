[![NuGet](https://img.shields.io/nuget/v/CodeBits.EnumIterator)](https://www.nuget.org/packages/CodeBits.EnumIterator) 
[![NuGet](https://img.shields.io/nuget/dt/CodeBits.EnumIterator)](https://www.nuget.org/packages/CodeBits.EnumIterator)

Provides an iterator that can be used to traverse through the values of an enum type.

```cs
IEnumerable<DayOfWeek> days = EnumIterator.For<DayOfWeek>();
foreach (DayOfWeek day in days)
    Console.WriteLine(day);
```

The iterators can also be used in a LINQ expression. For example, to get only the weekdays from the `DayOfWeek` enum, you could do something like this:
```cs
IEnumerable<DayOfWeek> weekdays = EnumIterator.For<DayOfWeek>().
    Skip(1).Take(5);
foreach (DayOfWeek weekday in weekdays)
    Console.WriteLine(weekday);
```
```cs
var weekdays = from day in EnumIterator.For<DayOfWeek>()
               where day != DayOfWeek.Saturday && day != DayOfWeek.Sunday
               select day;
foreach (DayOfWeek weekday in weekdays)
    Console.WriteLine(weekday);
```