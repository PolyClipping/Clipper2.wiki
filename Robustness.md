<sub>[Home](Home) › Robustness</sub>

# Robustness

In computational geometry, polygon coordinates are [**always**](https://cs.stackexchange.com/q/71657) represented by discrete numbers, whether as integer or as float variables. And quite often these coordinate values differ from their [**real**](https://en.wikipedia.org/wiki/Real_number) values. While geometric imprecision is usually more obvious when using integer coordinates, it still occurs when using float values. And if this imprecision isn't anticipated and handled properly, geometric computations won't be reliable ([**numerically robust**](https://en.wikipedia.org/wiki/Robust_geometric_computation)). For example, some imprecision must be expected when calculating where line segments intersect.

Imprecision associated with float variables (whether single or double type) will vary considerably depending on how large the values are (with very large values having much greater imprecision than very small values). But imprecision with integers will always be constant (±1 unit). And since it's much easier to differentiate significant from insignificant imprecision with integer coordinates, the Clipper library uses these internally for all geometric calculations. The Clipper library *is* numerically robust because it expects and carefully manages imprecision when calculating where segments intersect.

*Caution: Since integer imprecision is ±1 unit, the library user should not expect clipping solutions to contain polygons with near zero areas. For example, a triangle in a solution with an edge that's \< 2 units in length will be considered within a rounding adjustment of having zero area (despite the length of the other edges), and these triangles will be removed from solutions. When performing clipping operations, subject and clip paths should be scaled so that the effects of integer rounding in solutions become insignificant for the purposes of the library user.*

## Rounding artefacts

## Example 1

In the unscaled image below, the area of intersection of two polygons has been highlighted in bright green.

![](images/rounding1.svg)  
When we zoom in on the lowest point of intersection, in Clipper1 we'd find a tiny self-intersecting artefact in the clipping solution. This self-intersection occurs because 1. the polygon wasn't split into two polygons, and 2. the orientation of the 3 lowermost vertices is reversed due to vertex rounding. (The three black dots highlight the 'real' unrounded points of intersection, and the red dots show where these three points are located once rounding is applied.). In Clipper2, this polygon is first split into two polygons, and since the smaller polygon has negligible area, it's discarded from the solution.  
![](images/rounding2.svg)

## Example 2

![](images/rounding4.svg)  
Performing a [**union**](Union) operation on this second polygon won't remove the two tiny self-intersections it contains, since they won't be detected due to rounding. With scaling however (eg × 100), these self-intersections will be detected and the polygon will be transformed into 3 separate polygons. But even the most aggressive scaling won't always prevent self-intersections from occurring in clipping solutions. Nevertheless, with sensible scaling, these tiny self-intersections shouldn't cause problems for the library user.

## See Also

[Union](Union)
