<sub>[Home](Home) › [Clipper](Clipper-Unit) › PathD</sub>

# PathD

*Delphi*

```pascal
TPathD = array of TPointD;
```

*C++*

```cpp
typedef std::vector<PointD> Path;
```

*C#*

```csharp
using PathD = List<PointD>;
```

This structure contains a sequence of [**PointD**](PointD) vertices defining *a single contour* (see also [terminology](Overview#terminology)). Paths may be *open* and represent a series of line segments defined by 2 or more vertices, or they may be *closed* and represent polygons. Whether or not a path is open depends on its context. *Closed* paths may be '*outer*' contours, or they may be '*hole*' contours, and this usually depends on their orientation (whether arranged roughly clockwise, or arranged counter-clockwise).

Multiple `PathD` structures can be grouped into a [PathsD](PathsD) structure.

## See Also

[Examples](Examples), [Overview](Overview), [ClipperD.AddClip](ClipperD-AddClip), [ClipperD.AddOpenSubject](ClipperD-AddOpenSubject), [ClipperD.AddSubject](ClipperD-AddSubject), [Path64](Path64), [PathsD](PathsD), [PointD](PointD)
