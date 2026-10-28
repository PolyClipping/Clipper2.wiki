<sub>[Home](Home) › [Clipper](Clipper-Unit) › MinkowskiDiff</sub>

# MinkowskiDiff

*Delphi*

```pascal
function MinkowskiDiff(const pattern, path: TPath64; pathIsClosed: Boolean): TPaths64;
```

*C++*

```cpp
Paths64 MinkowskiDiff(const Path64& pattern, const Path64& path, const isClosed);
```

*C#*

```csharp
Paths64 MinkowskiDiff(const Path64& pattern, const Path64& path, const isClosed);
```

**C++ Example:**

```cpp
Path64 pattern = Ellipse(Point64(100,100), 30, 30);
Path64 path = MakePath({0,0, 200,0, 200,200, 0,200, 0,0});
Paths64 solution = MinkowskiDiff(pattern, path, true);

//draw solution
```

**C# Example:**

```csharp
Path64 pattern = Ellipse(new Point64(100,100), 30, 30);
Path64 path = Clipper.MakePath(new int[] { 0,0, 200,0, 200,200, 0,200, 0,0 });
Paths64 solution = Clipper.MinkowskiDiff(pattern, path, true);

//draw solution
```

![](images/MinkowskiDiff.svg)

## See Also

[MinkowskiSum](MinkowskiSum)
