<sub>[Home](Home) › [clipper.h](Clipper-Unit) › Point64</sub>

# Point64

```cpp
struct Point64 { int64_t X; int64_t Y; };
```

The **Point64** structure is used to represent a single vertex (or coordinate) in a series that together make a path or contour (see [Path64](Path64)). Closed paths are usually referred to as polygons, and open paths are referred to as lines or polylines.

All coordinates are represented internally using *integers* as this is the only way to ensure [**numerical robustness**](https://en.wikipedia.org/wiki/Robust_geometric_computation). While the library also accepts floating point coordinates (see [**PointD**](PointD)), these will be converted into integers internally (using user specified scaling).

## See Also

[Path64](Path64), [PathD](PathD), [Paths64](Paths64), [PointD](PointD)
