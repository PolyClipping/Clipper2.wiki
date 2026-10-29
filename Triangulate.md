<sub>[Home](Home) › [clipper.h](Clipper-Unit) › Triangulate</sub>

# Triangulate

```cpp
TriangulateResult Triangulate(const Paths64& subject, Paths64& solution, bool useDelaunay = true);
TriangulateResult Triangulate(const PathsD& subject, int decPlaces, PathsD& solution, bool useDelaunay = true);
```

This function [**Triangulates**](https://en.wikipedia.org/wiki/Polygon_triangulation) `subject` polygons. By default, the algorithm performs [**Constrained Delaunay Triangulation**](https://en.wikipedia.org/wiki/Constrained_Delaunay_triangulation), but the function can also produce simpler triangles that avoids the overhead of Delaunay compliance.

While polygons in *clipping* operations may intersect and even self-intersect, `subject` polygons passed to this function **must not intersect**, either with other polygons or through self-intersections. If intersections are possible in `subject` polygons, these must be removed (eg. via a [**Union**](Union) operation) before performing Triangulation, otherwise the function will fail.

**Example:**

```cpp
SvgReader sr = SvgReader(folder + "coral3.svg"); 
PathsD subject = sr.paths; 
Triangulate(subject, 0, sol, true); 
DisplaySolution("coral3_t.svg", sol, multicolor);
```

![](images/coral3.svg)   ![](images/coral3_t.svg)

## See Also

[Union](Union), [TriangulateResult](TriangulateResult)
