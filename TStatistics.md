# TStatistics
A mathematical utility class providing statistical functions for data analysis. It supports generic calculations on any ``IEnumerable<T>`` where ``T`` is an ``INumber<T>``

## Functions
### Mean
Calculates the mean of a set of data.
```cs
public static T Mean<T>(IEnumerable<T> data) where T : INumber<T>
```

Calculates the mean of a set of data and returns it as a different type.
```cs
public static TTarget Mean<TTarget, TSource>(IEnumerable<TSource> data) 
    where TTarget : INumber<TTarget>
    where TSource : INumber<TSource>
```


