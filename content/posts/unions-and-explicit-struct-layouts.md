---
title: "C# Unions and Explicit Struct Layouts"
date: 2026-11-02T15:29:06-05:00
draft: false
---

So, I often hear from many programmers nowadays, unions in C and C++ are a pretty archaic feature and not as useful. I 
always wondered why since I find them incredibly useful to create structs of a deterministic size to represent multiple types.

Most modern languages use some form of polymorphism where you can inherit a base type and then cast the base type its 
inherited type as a generic form of a complex type. For example,

```csharp
abstract class Shape { }
class Circle : Shape { }
class Square : Shape { }

Shape shape = new Circle();

if (shape is Circle c) {
    // Do something
}

if (shape is Square s) {
    // Well we know shape is not a square
}
```

While it is convenient to do type matching like so the problem is that `Circle` and `Square` are now managed objects. You do 
not get this kind of behavior with complex types with structs in C#. While interfaces exists, it does require a bit of 
boilerplate to deal with. 

So what exactly is the problem?

The problem I want to highlight is when you have _many_ instances of a complex type. You can store them into an array, but 
it ends up being an array of managed objects. Now in modern dotnet, objects are moved by its generational garbage collector 
to try and keep memory compact and to avoid memory leaks.

Now that sounds all nice, but you are still fetching references when iterating an array of `Shape`, _especially_ when the 
class itself may not be that large at all.

So what's the alternative?

Well, we can use **classic** unions. I say **classic** unions, because .NET has released its own 
[`union` type](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/union). However, these kinds 
of unions fall into the same issue that I have with many instances of shapes in an array. A modern union is a reference type 
and it stores a value with a type `object`, so ultimately you do a type a cast on the union type to get the actual value you 
need.

A **classic union** is more akin to what a C union is.
