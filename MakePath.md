<sub>[Home](Home) › [Clipper](Clipper-Unit) › MakePath</sub>

# MakePath

*Delphi*

```pascal
function MakePath(const ints: TArrayOfInteger): TPath64;
function MakePath(const dbls: TArrayOfDouble): TPathD;
```

*C++*

```cpp
Path64 MakePath(const T(&list)[N]);
PathD MakePathD(const T(&list)[N]);
```

*C#*

```csharp
public static Path64 MakePath(long[] arr);
public static PathD MakePath(double[] arr);
```

**C++ Example:**

```cpp
Path64 path1 = Clipper2Lib::MakePath({10,10, 100,10, 100,100, 10,100});
```

**C# Example:**

```cpp
Path64 path = Clipper.MakePath(new int[] {10,10, 100,10, 100,100, 10,100}));
```

**Delphi Example:**

```cpp
var TPath64;
...
  path = MakePath([10,10, 100,10, 100,100, 10,100]);
```
