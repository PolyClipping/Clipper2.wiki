<sub>[Home](Home) › [Clipper](Clipper-Unit) › EndType</sub>

# EndType

*Delphi*

```pascal
type TEndType = (etPolygon, etJoined, etButt, etSquare, etRound);
```

*C++*

```cpp
enum EndType {Polygon, Joined, Butt, Square, Round};
```

*C#*

```csharp
public enum EndType {Polygon, Joined, Butt, Square, Round};
```

The **EndType** enumerator is only needed when [**offsetting**](Clipper-Offset-Unit) (inflating/shrinking). It isn't needed for polygon clipping.

**EndType** has 5 values:

- **Polygon:** the path is treated as a polygon
- **Joined:** ends are joined and the path treated as a polyline
- **Square:** ends extend the offset amount while being *squared* off
- **Round:** ends extend the offset amount while being *rounded* off
- **Butt:** ends are squared off without any extension

With both **EndType.Polygon** and **EndType.Joined**, path closure will occur regardless of whether or not the first and last vertices in the path match.

![](images/EndType_square.svg) ![](images/EndType_round.svg) ![](images/EndType_butt.svg) ![](images/EndType_join.svg) ![](images/EndType_polygon.svg)

## See Also

[Clipper.Offset](Clipper-Offset-Unit), [InflatePaths](InflatePaths)
