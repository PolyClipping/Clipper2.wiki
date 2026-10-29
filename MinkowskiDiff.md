<sub>[Home](Home) › [clipper.h](Clipper-Unit) › MinkowskiDiff</sub>

# MinkowskiDiff

```cpp
Paths64 MinkowskiDiff(const Path64& pattern, const Path64& path, const isClosed);
```

**Example:**

```cpp
Path64 pattern = Ellipse(Point64(100,100), 30, 30);
Path64 path = MakePath({0,0, 200,0, 200,200, 0,200, 0,0});
Paths64 solution = MinkowskiDiff(pattern, path, true);

//draw solution
```

![](images/MinkowskiDiff.svg)

## See Also

[MinkowskiSum](MinkowskiSum)
