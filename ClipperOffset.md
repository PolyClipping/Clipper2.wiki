<sub>[Home](Home) › [clipper.offset.h](Clipper-Offset-Unit) › ClipperOffset</sub>

# ClipperOffset

Geometric **offsetting** refers to the process of creating [**parallel curves**](https://en.wikipedia.org/wiki/Parallel_curve) that are offset a specified distance from their primary curves.

The ClipperOffset class manages the process of offsetting (inflating/deflating) both open and closed paths using a number of different join types and end types. The library user will rarely need to access this header directly since it will generally be easier to use the [**InflatePaths**](InflatePaths) function when doing polygon offsetting.

<a id="notes"></a> **Notes:**

1.  When offsetting *closed* paths (polygons), a positive offset `delta` specifies how much outer polygon contours will expand and how much inner "hole" contours will contract. The converse occurs with negative deltas. (Outer polygons should all have the same winding orientation, and holes should have the opposite orientation.)

2.  You cannot shrink *open* paths (polylines). The magnitude of `delta` sets how far they're offset on each side.

3.  When offsetting, it's important not to confuse **[EndType](EndType)::Polygon** with **EndType::Joined**.  
    **EndType::Polygon** should be used when offsetting polygons (*closed* paths).  
    **EndType::Joined** should be used with polylines (*open* paths).  
    ![](images/offset_polygon.svg) ![](images/offset_joined.svg)

4.  Offsetting should **not** be performed on **intersecting closed paths**, as doing so will almost always produce undesirable results.

    ``` cpp
    PathsD pp { MakePathD({ 40,40, 360,360, 360,40, 40,360 }) };
    PathsD sol = InflatePaths(pp, 40, JoinType::Square, EndType::Polygon);
    ```

    ![](images/offset_bad.svg)  
    Intersections must be removed before offsetting, and this can be achieved through a [**Union**](Union) clipping operation.

    ``` cpp
    PathsD pp { MakePathD({ 40,40, 360,360, 360,40, 40,360 }) };
    pp = Union(pp, FillRule::NonZero);
    PathsD sol = InflatePaths(pp, 40, JoinType::Square, EndType::Polygon);
    ```

    ![](images/offset_bad2.svg)  
    And it's not just self-intersections that must be avoided, offsetting any paths that intersect will very likely produce undesirable results.  
    ![](images/offset_bad3.svg)  ![](images/offset_bad4.svg)

5.  It is, however, quite OK to offset self-intersecting open paths (polylines), though the intersecting (ie overlapping) regions will be flattened in the solution polygon. This is demonstrated in the following example:

    ``` cpp
    PathsD paths = PathsD{ MakePathD({10,10, 100,200, 10,200, 100,10}) };
    PathsD sol = InflatePaths(paths, 10, JoinType::Round, EndType::Round);
    ```

    ![](images/offset_good.svg)

6.  When offsetting closed paths (polygons), the closed path with the largest area in each [**AddPaths**](ClipperOffset-AddPaths) group sets that group's orientation, and paths wound the other way are its holes. If the innermost path of another group that encloses the group's largest path is a larger, oppositely wound outer, the group's outer and hole roles swap. A group inside a hole therefore stays an island. A hole is dropped unless an outer at least as large has one of the hole's vertices strictly inside, or all of the hole's vertices lie on that outer's boundary. Whatever the input's orientation, outer polygons in the solution have [**Positive**](IsPositive) orientation and holes have negative orientation, unless [**ReverseSolution**](ClipperOffset-ReverseSolution) is set. (In version 2.0.1 the first polygon group decided the solution's orientation.)

7.  When offsetting open paths (polylines), the solutions follow the same orientation rule as note 6, including **ReverseSolution**.

8.  Path **order** following offsetting very likely *won't* match path order prior to offsetting.

9.  While the `ClipperOffset` class itself won't accept paths with floating point coordinates, the [**InflatePaths**](InflatePaths) function that encapsulates the functionality of this class will accept paths with floating point coordinates. (The float-integer conversions will be performed by the InflatePaths function.)

10. Paths often contain redundant segments that don't contribute to path shape. These segments are either extremely short (\< 2 units), or extremely short relative to their adjacent segments. *These redundant segments not only slow down offsetting, but they can cause unexpected blemishes in offset solutions (see an example [here](https://github.com/AngusJohnson/Clipper2/issues/934)). So redundant segments should be removed before offsetting (see [**SimplifyPaths**](SimplifyPaths)), and between offsetting operations too.* (Why aren't redundant segments removed as part of the offset procedure? Because users don't want that additional overhead when they know their paths are free of redundant segments.)

11. When the absolute value of `delta` is less than 0.5 (in integer units, so after scaling for [**InflatePaths**](InflatePaths) with PathsD), open paths return nothing. Closed paths aren't offset, but they still go through the orientation rule of note 6 and the final union, so overlapping polygons merge.

12. When closed paths shrink (−2<sup>44</sup> \< delta ≤ −0.5), some corners are emitted as the single point where their two offset edges cross. A corner qualifies when the path turns there toward the side to which its edges are offset, by an angle θ of at most 90° with |delta| × (1 − cos θ) \< 2, so that each offset edge ends less than two units from the other offset edge's line. Please note that the corner and its two neighbors also need coordinates small enough for a double to place the crossing within a unit. A qualifying corner needs a reach of |delta × sin θ| + 1 units along each of its edges, and any other corner needs none. It uses the crossing only when each of its edges is at least as long as the sum of the reaches at that edge's two ends. This avoids the edges one or two units long that rounding the usual join can leave at such a corner. It applies to every join type, but not when a delta callback is assigned. The crossing rounds differently from the points it replaces.  This means that a shape shrunk past its own width can leave a sliver about a unit wide when it should have vanished. Under [**USINGZ**](USINGZ) the crossing keeps its input vertex's z.

13. Most offset points are worked out by adding a displacement to an input coordinate in double precision. Beyond 2<sup>53</sup> (about 9 × 10<sup>15</sup>) doubles can't hold every integer. Between 2<sup>k</sup> and 2<sup>k+1</sup> they are 2<sup>k−52</sup> units apart.  Once you get near to the [coordinate range](Overview#coord_range) limit that can reach up to 256 units and thus offset points in this limit can be off by about 256 units.  If your delta isn't much larger than this spacing, the offset can vanish or come out the wrong size and `ErrorCode()` won't report it. As an example, a round offset of 16 around the point (2<sup>60</sup>, 2<sup>60</sup>) will not return a path. For geometry far from the origin, you should subtract a nearby origin from its coordinates with integer arithmetic before offsetting and add it back to the result.

**Example:**

```cpp
#include "clipper2/clipper.h"  
...
using namespace Clipper2Lib;

int main()
{
  Paths64 subject;
  subject.push_back(MakePath({ 3480,2570, 3640,1480, 
    3620,1480, 3260,2410, 2950,2190, 2580,880, 
    4400,1290, 3700,1960, 3720,2750 }));
  Paths64 solution;
  ClipperOffset offsetter;
  offsetter.AddPaths(subject, JoinType::Round, EndType::Polygon);
  offsetter.Execute(-70, solution);
  solution = SimplifyPaths(solution, 2.5);

  //draw solution ...
  DrawPolygons(solution, 0x4000FF00, 0xFF009900);
}
```

![](images/offset.svg)

## Reference

| Methods                                  | Properties                                         |
|------------------------------------------|----------------------------------------------------|
| [AddPath](ClipperOffset-AddPath)         | [ArcTolerance](ClipperOffset-ArcTolerance)         |
| [AddPaths](ClipperOffset-AddPaths)       | [ClampToRange](ClipperOffset-ClampToRange)         |
| [Clear](ClipperOffset-Clear)             | [MiterLimit](ClipperOffset-MiterLimit)             |
| [Constructor](ClipperOffset-Constructor) | [NonNegativeInput](ClipperOffset-NonNegativeInput) |
| [Execute](ClipperOffset-Execute)         | [ReverseSolution](ClipperOffset-ReverseSolution)   |

## See Also

[InflatePaths](InflatePaths), [IsPositive](IsPositive), [SimplifyPaths](SimplifyPaths), [Union](Union), [EndType](EndType), [FillRule](FillRule)
