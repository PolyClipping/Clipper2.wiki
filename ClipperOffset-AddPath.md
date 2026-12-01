<sub>[Home](Home) › [clipper.offset.h](Clipper-Offset-Unit) › [ClipperOffset](ClipperOffset) › ClipperOffset.AddPath</sub>

# ClipperOffset.AddPath

```cpp
void AddPath(const Path64& path, JoinType jointype, EndType endtype);
```

Adds a [**Path64**](Path64) to a ClipperOffset object in preparation for offsetting.

Each call makes its own group with the given [**JoinType**](JoinType) and [**EndType**](EndType).  That group holds only this path, unless the path is empty.  For a polygon, the path's winding sets the group's initial orientation, and the polygon will become a hole if the innermost enclosing path from another group is a larger outer with the opposite winding (see [**ClipperOffset**](ClipperOffset#notes) note 6). *Closed* paths need at least 3 vertices, although polygon groups will also accept points and two-vertex paths.  *Open* paths can have as few as one vertex and are offset by the magnitude of delta.  Please note that a one-vertex open path gives nothing when that magnitude is under 1.

## See Also

[EndType](EndType), [JoinType](JoinType), [Path64](Path64)
