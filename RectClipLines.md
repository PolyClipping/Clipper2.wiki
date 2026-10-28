<sub>[Home](Home) › [Clipper](Clipper-Unit) › RectClipLines</sub>

# RectClipLines

*Delphi*

```pascal
function RectClipLines64(const rect: TRect64; const subjects: TPaths64): TPathsD;
function RectClipLinesD(const rect: TRectD; const subjects: TPathsD): TPathsD;
```

*C++*

```cpp
Paths64 RectClipLines64(const Rect64 rect, const Paths64& subjects);
PathsD RectClipLinesD(const RectD rect, const PathsD& subjects);
```

*C#*

```csharp
public static Paths64 RectClipLines64(Rect64 rect, Paths64 subjects);
public static PathsD RectClipLinesD(RectD rect, PathsD subjects);
```

**RectClipLines64** and **RectClipLinesD** *intersect* open subject paths (polylines) with the specified *rectangular* clipping region.

These functions are *extremely fast* when compared to the Library's general purpose polygon clipper. Where the general purpose [**Intersect**](Intersect) function has roughly **O(n³)** performance, **RectClipLines** has **O(n)** performance.

![](images/RectClipLines.svg)

## See Also

[Intersect](Intersect), [RectClip](RectClip), [Paths64](Paths64), [PathsD](PathsD), [Rect64](Rect64), [RectD](RectD)
