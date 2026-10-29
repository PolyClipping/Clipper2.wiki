<sub>[Home](Home) › [clipper.h](Clipper-Unit) › MinkowskiSum</sub>

# MinkowskiSum

```cpp
Paths64 MinkowskiSum(const Path64& pattern, const Path64& path, const isClosed);
```

For an explanation of this function see [Minkowski Addition](https://en.wikipedia.org/wiki/Minkowski_addition) at Wikipedia.

**Example:**

```cpp
Path64 pattern = Ellipse(Point64(100,100), 30, 30);
Path64 path = MakePath({0,0, 200,0, 200,200, 0,200, 0,0});
Paths64 solution = MinkowskiSum(pattern, path, true);

//draw solution
```

![](images/MinkowskiSum.svg)

## See Also

[MinkowskiDiff](MinkowskiDiff)
