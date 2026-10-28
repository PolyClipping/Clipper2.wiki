<sub>[Home](Home) › [Clipper](Clipper-Unit) › JoinType</sub>

# JoinType

*Delphi*

```pascal
type TJoinType = (jtMiter, jtBevel, jtSquare, jtRound);
```

*C++*

```cpp
enum JoinType {Miter, Bevel, Square, Round};
```

*C#*

```csharp
public enum JoinType {Miter, Bevel, Square, Round};
```

The **JoinType** enumeration is only needed when [**offsetting**](Clipper-Offset-Unit) (inflating/shrinking). It isn't needed for polygon clipping. It specifies how to manage offsetting at convex angled joins. Concave joins will always be offset with a mitered join.

When adding paths to a [ClipperOffset](ClipperOffset) object via the [AddPaths](ClipperOffset-AddPaths) method, the `JoinType` parameter must specify one of the following types - Miter, Square, Bevel or Round.

![](images/JoinType_miter.svg) ![](images/JoinType_square.svg) ![](images/JoinType_bevel.svg) ![](images/JoinType_round.svg)

Note: the inner angle at vertex A is more acute than the one at B and the mitered offset would exceed the specified 'miter limit' (default = 2).

- **JoinType.Miter**: Edges are first offset a specified distance away from and parallel to their original (ie starting) edge positions. These offset edges are then extended to points where they intersect with adjacent edge offsets. However a limit must be imposed on how far mitered vertices can be from their original positions to avoid very convex joins producing unreasonably long and narrow [**spikes**](ClipperOffset-MiterLimit)). To avoid unsightly spikes, joins will be 'squared' wherever distances between original vertices and their calculated offsets exceeds a specified value (expressed as a ratio relative to the offset distance).  
- **JoinType.Square**: Convex joins will be truncated using a 'squaring' edge. And the mid-points of these squaring edges will be exactly the offset distance away from their original (or starting) vertices.
- **JoinType.Bevel**: Bevelled joins are similar to 'squared' joins except that squaring won't occur at a fixed distance. While bevelled joins may not be as pretty as squared joins, bevelling is much easier (ie faster) than squaring. And perhaps this is why bevelling rather than squaring is preferred in numerous graphics display formats (including [SVG](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/stroke-linejoin) and [PDF](https://helpx.adobe.com/indesign/using/applying-line-stroke-settings.html) document formats).
- **JoinType.Round**: Rounding is applied to all convex joins with the arc radius being the offset distance, and the original join vertex the arc center.

## See Also

[Clipper.Offset](Clipper-Offset-Unit), [ClipperOffset](ClipperOffset), [ClipperOffset.AddPaths](ClipperOffset-AddPaths), [ClipperOffset.MiterLimit](ClipperOffset-MiterLimit)
