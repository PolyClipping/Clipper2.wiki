<sub>[Home](Home) › [clipper.offset.h](Clipper-Offset-Unit) › [ClipperOffset](ClipperOffset) › ClipperOffset.AddPaths</sub>

# ClipperOffset.AddPaths

```cpp
void AddPaths(const Paths64& paths, JoinType jointype, EndType endtype);
```

Adds [**Paths64**](Paths64) to a ClipperOffset object in preparation for offsetting.

Each call with at least one path makes a group that uses the given [**JoinType**](JoinType) and [**EndType**](EndType). For polygons, the group's largest path sets its orientation and paths wound the other way are its holes (see [**ClipperOffset**](ClipperOffset#notes) note 6). *Closed* paths must have at least 3 vertices, though polygon groups also accept points and two-vertex paths. *Open* paths may have as few as one vertex, and they're offset by the magnitude of delta. A one-vertex open path gives nothing when that magnitude is under 1.

## See Also

[EndType](EndType), [JoinType](JoinType), [Paths64](Paths64)
