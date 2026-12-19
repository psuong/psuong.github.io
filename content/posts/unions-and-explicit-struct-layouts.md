---
title: "C# Unions and Explicit Struct Layouts"
date: 2026-12-19
draft: false
---

# Background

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

```c
typedef struct Circle { 
    /* Have some properties for the circle*/ 
} Circle;
typedef struct Square { 
    /* Have some properties for the square*/ 
} Square;
typedef union ShapeUnion {
    Circle a;
    Square b;
} ShapeUnion;
typedef enum ShapeKind {
    CIRCLE,
    SQUARE
} ShapeKind;
typedef struct Shape {
    ShapeKind kind;
    ShapeUnion shape;
} Shape;
```

So the nice things about this kind of union is, Shape will be the size of `ShapeKind` + the largest size between `Circle` 
and `Shape`. So if the largest size between the 2 structs is 12 bytes, then `Shape` will be 16 bytes assuming the enum 
is 4 bytes.

Creating an array of this would mean a continuous set of 16 byte blocks making it predictable between whatever shape kind 
you want. It does mean whatever struct that is smaller between the `Circle` or `Square` does mean that it is not fully 
utilizing the full 16 bytes as the union represents a shared memory.

In C#, you can achieve the same behaviour like so:

```csharp
struct Circle {
}
struct Square {
}
enum ShapeKind {
    Circle,
    Square
}
[StructLayout(LayoutKind.Explicit)]
struct Shape {
    [FieldOffset(0)]
    public ShapeKind;
    [FieldOffset(4)]
    Circle circle;
    [FieldOffset(4)]
    Square square;
}
```

By using the `StructLayout` attribute with `LayoutKind.Explicit`, we tell the compiler to use the offsets we defined 
per field. In this example, we can see that `circle` and `square` occupy the same region.

# In Relation with C#

Okay, so it's possible to create the union in C#, but C# has a limitation with these kinds of unions. What if I wanted 
to use a generic type `T`. Now, I am strictly working with **blittable** types.

> Blittable types are types whose representation in managed and native memory are the same in C#. This means that C# 
does not have to marshal the types if you want to pass the memory from managed memory to native memory.

In theory, because `T` gets expanded in compilation time, the compiler _should_ know the exact size of `T` given this 
constraint:

```csharp
public struct Example<T> where T : unmanaged { }
```

But when writing something like:

```csharp
[StructLayout(LayoutKind.Explicit)]
public struct Shape<T> : where T : unmanaged {
    [FieldOffset(0)]
    ShapeKind kind;
    [FieldOffset(4)]
    T shape1;
    [FieldOffset(4)]
    Circle circle;
}
```

Your linter (whether an LSP or IDE) and the compilation will not complain! But, when it is evaluated on runtime, a 
`TypeLoadException` will be thrown! I dug around the dotnet repo on Github to see if anyone had a solution, but sadly 
I ran into open issues similar to this:

[https://github.com/dotnet/runtime/issues/97526](https://github.com/dotnet/runtime/issues/97526)

So that had me thinking about how I can create a generic `LinkedListPool<T> where T : unmanaged` that I could use for 
my game engine. Since my pool will only accept blittable types, I can use a Source Generator to generate fixed sized 
representations of type `T`.

# The Source Generator
If you've worked with source generators before you know how cumbersome it can be. The idea is to walk the abstract syntax tree 
of any `LinkedListPool` that implements a type `T` and scan `T`'s properties. If the property happened to be a primitive type 
for x64 then I can quickly get the size of the primitive and sum them up. If type `T` happened to contain a struct as a field, 
then I would have to recurse into that struct and compute its total size too.

Since Source Generators do not provide the actual abi analysis, I am really doing a "guesstimate" of the exact sizes using an 
align up strategy.

```csharp
private static StructLayoutInfo GetFieldLayout(
    ITypeSymbol type,
    Compilation compilation) {
    // Pointer-sized types
    if (type.SpecialType == SpecialType.System_IntPtr || type.SpecialType == SpecialType.System_UIntPtr) {
        var pointerSize = compilation.Options.Platform == Platform.X86 ? 4 : 8;
        return new StructLayoutInfo(pointerSize, pointerSize);
    }

    // Enums
    if (type.TypeKind == TypeKind.Enum) {
        var enumType = (INamedTypeSymbol)type;
        return GetFieldLayout(enumType.EnumUnderlyingType!, compilation);
    }

    // Primitive types
    switch (type.SpecialType) {
        case SpecialType.System_Byte:
        case SpecialType.System_SByte:
            return new StructLayoutInfo(1, 1);
        case SpecialType.System_Int16:
        case SpecialType.System_UInt16:
            return new StructLayoutInfo(2, 2);
        case SpecialType.System_Int32:
        case SpecialType.System_UInt32:
        case SpecialType.System_Single:
            return new StructLayoutInfo(4, 4);
        case SpecialType.System_Int64:
        case SpecialType.System_UInt64:
        case SpecialType.System_Double:
            return new StructLayoutInfo(8, 8);
    }

    // Guid
    if (type.ToDisplayString() == "System.Guid") {
        return new StructLayoutInfo(16, 4);
    }

    // Nested structs
    if (type is INamedTypeSymbol namedType && namedType.TypeKind == TypeKind.Struct) {
        return GetLayout(namedType, compilation);
    }

    // For pointer types on x64 architecture
    if (type.TypeKind == TypeKind.Pointer) {
        return new StructLayoutInfo(8, 8);
    }
    throw new NotSupportedException($"Unsupported field type: {type} {type.Name}");
}

private static int AlignUp(int value, int alignment) {
    return (value + alignment - 1) & ~(alignment - 1);
}
```

The problem is of course, what if I need to support a different architecture? The only answer I can think of is update the 
generator to support different architectures (arm64 will be the next one).

Once I build up a db of these sizes I can actually get to the code generation. I use [Scriban](https://scriban.github.io/) as my 
go to templating system as it's very lightweight to use and provides an easy API to pass data to the templates.

The template itself is pretty simple:

```csharp
struct FixedBuffer {
    private fixed byte values[{{Size}}];
}

[StructLayout(LayoutKind.Explicit)]
public unsafe struct Slot {
    public static Slot Null => new Slot(-1, 0);

    public {{ TypeArg }} TypeData {
        get {
            fixed (FixedBuffer* ptr = &Data) {
                return *({{ TypeArg }}*)ptr;
            }
        }
        set {
            var temp = new FixedBuffer();
            NativeMemory.Copy(&value, &temp, Native.SizeOf<{{ TypeArg }}>());
            Data = temp;
        }
    }

    [FieldOffset(0)]
    public SlotState State;

    [FieldOffset(1)]
    public byte Generation;
    
    [FieldOffset(2)]
    public int Next;

    [FieldOffset(2)]
    private FixedBuffer Data;

    public Slot(int next, byte generation) {
        State = SlotState.Free;
        Next = next;
        Generation = generation;
    }

    public Slot({{ TypeArg }} data, byte generation) {
        State = SlotState.Occupied;
        var dst = new FixedBuffer();
        NativeMemory.Copy(&data, &dst, Native.SizeOf<{{ TypeArg }}>());
        Data = dst;
        Generation = generation;
    }
}
```

The first part is declaring a fixed size struct, `FixedBuffer`, based on the size of type `T`. Now `Slot` is my actual union type, 
where it contains the `FixedBuffer` at field offset 2. For convenience, I have a public property that converts my `FixedBuffer` 
to my actual type `T` using pointer casting and memcpy when setting the value.

# Conclusion
So this was an interesting side quest when building out my game engine. Overall, I am happy with this solution I created, 
but I am hoping dotnet reconsiders the TypeLoadException when using explicit struct layouts on blittable types.

# Unrelated, but going forward
2026 has been a tough and wild year. With tons of job layoffs in the game industry and economical uncertainty, I am hoping 
to continue being able to write these technical blog posts of things I found interesting. 
