<sub>[Home](Home) › [Clipper](Clipper-Unit) › Path64</sub>

# Path64

*Delphi*

```pascal
TPath64 = array of TPoint64;
```

*C++*

```cpp
typedef std::vector<Point64> Path;
```

*C#*

```csharp
using PathD = List<Point64>;
```

This structure contains a sequence of [**Point64**](Point64) vertices defining *a single contour* (see also [terminology](Overview#terminology)). Paths may be *open* and represent a series of line segments defined by 2 or more vertices, or they may be *closed* and represent polygons. Whether or not a path is open depends on its context. *Closed* paths may be '*outer*' contours, or they may be '*hole*' contours, and this usually depends on their orientation (whether arranged roughly clockwise, or arranged counter-clockwise).

Multiple `Path64` structures can be grouped into a [Paths64](Paths64) structure.

## See Also

[Examples](Examples), [Overview](Overview), [Clipper64.AddClip](Clipper64-AddClip), [Clipper64.AddOpenSubject](Clipper64-AddOpenSubject), [Clipper64.AddSubject](Clipper64-AddSubject), [PathD](PathD), [Paths64](Paths64), [Point64](Point64)
