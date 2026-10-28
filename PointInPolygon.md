<sub>[Home](Home) › [Clipper](Clipper-Unit) › PointInPolygon</sub>

# PointInPolygon

*Delphi*

```pascal
function PointInPolygon(const pt: TPoint64; const polygon: TPath64): TPointInPolygonResult;
```

*C++*

```cpp
template <typename T>
 PointInPolygonResult PointInPolygon(const Point<T>& pt, const Path<T>& polygon);
```

*C#*

```csharp
public static PointInPolygonResult PointInPolygon(Point64 pt, Path64 polygon);
```

The function result indicates whether the point is inside, or outside, or on one of the specified polygon's edges.

## See Also

[PointInPolygonResult](PointInPolygonResult)
