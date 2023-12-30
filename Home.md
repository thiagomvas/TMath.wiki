# TMath - Generics Math Library for C#
TMath is an open source C# Math library that has function implementations for any number or custom type that implements ``INumber<T>``. It was originally made with the intent of easily being able to create custom types and have access to very commonly used functions, besides being able to use most, if not all, built in types on them. 

The inspiration from the project came from seeing the generic math additions to C# 7, and wanting to do something with it.

TMath is licensed under the MIT License and targets .NET 8.

## Using TMath
TMath has a couple of classes containing functions in specific areas, such as TStatistics, TGeneration, TEasings, etc.

For example, say we want to get info such as the mean and standard deviation for a dataset, we can do it in 2 ways:

### Using the TStatistics functions
```cs
short[] data = {1, 3, 9, 5, 9, 2, 1, 10};       // Using short as an example, but can be any type
short mean = TStatistics.Mean(data);               // Because we used short, the mean will also be returned in a short, so it will be a bit innacurate.
short stddev = TStatistics.StandardDeviation(data); // Same as above

Console.WriteLine($"Mean: {mean}");
Console.WriteLine($"Standard Deviation: {stddev}");

// OUTPUT:
// Mean: 5
// Standard Deviation: 3
```


