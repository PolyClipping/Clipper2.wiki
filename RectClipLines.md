<sub>[Home](Home) › [clipper.h](Clipper-Unit) › RectClipLines</sub>

# RectClipLines

```cpp
Paths64 RectClipLines64(const Rect64 rect, const Paths64& subjects);
PathsD RectClipLinesD(const RectD rect, const PathsD& subjects);
```

**RectClipLines64** and **RectClipLinesD** *intersect* open subject paths (polylines) with the specified *rectangular* clipping region.

These functions are *extremely fast* when compared to the Library's general purpose polygon clipper. Where the general purpose [**Intersect**](Intersect) function has roughly **O(n³)** performance, **RectClipLines** has **O(n)** performance.

![](images/RectClipLines.svg)

## See Also

[Intersect](Intersect), [RectClip](RectClip), [Paths64](Paths64), [PathsD](PathsD), [Rect64](Rect64), [RectD](RectD)
