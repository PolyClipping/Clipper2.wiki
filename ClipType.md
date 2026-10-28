<sub>[Home](Home) › [Clipper](Clipper-Unit) › ClipType</sub>

# ClipType

*Delphi*

```pascal
type TClipType = (ctIntersection, ctUnion, ctDifference, ctXor);
```

*C++*

```cpp
enum ClipType { Intersection, Union, Difference, Xor };
```

*C#*

```csharp
public enum ClipType { Intersection, Union, Difference, Xor };
```

There are four boolean operations:

- AND (intersection) - regions covered by both subject and clip polygons
- OR (union) - regions covered by subject or clip polygons, or both polygons
- NOT (difference) - regions covered by subject, but not clip polygons
- XOR (exclusive or) - regions covered by subject or clip polygons, but not both

Of these four operations, only `difference` is [non-commutative](https://en.wikipedia.org/wiki/Commutative_property). This means that `subject` and `clip` paths are interchangeable *except* when performing difference operations (and as long as subject paths are closed).  
![](images/clip.svg) ![](images/clip_intersect.svg) ![](images/clip_union.svg) ![](images/clip_difference.svg) ![](images/clip_xor.svg)

All polygon clipping is performed with a [Clipper](Clipper64) object with the specific boolean operation indicated by the *ClipType* parameter passed in its [Execute](Clipper64-Execute) method.

With regard to **open** paths (polylines), clipping rules generally match those of closed paths (polygons).  
However, when there are both polyline and polygon subjects, the following clipping rules apply:

- union operations - polylines will be clipped by **any** overlapping polygons so that only non-overlapped portions will be returned in the solution, together with solution polygons
- intersection, difference and xor operations - polylines will be clipped by 'clip' polygons, and there will be not interaction between polylines and any subject polygons.

Example of clipping behaviour when mixing polyline and polygon subjects:  
![](images/open_clipping1.svg)  ![](images/open_clipping2.svg)  ![](images/open_clipping3.svg)

## See Also

[Overview](Overview), [Clipper64](Clipper64), [Clipper64.Execute](Clipper64-Execute)
