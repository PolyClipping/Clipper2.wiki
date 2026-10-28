<sub>[Home](Home) › [Clipper](Clipper-Unit) › Triangulate</sub>

# Triangulate

*C++*

```cpp
TriangulateResult Triangulate(const Paths64& subject, Paths64& solution, bool useDelaunay = true);
TriangulateResult Triangulate(const PathsD& subject, int decPlaces, PathsD& solution, bool useDelaunay = true);
```

*C#*

```csharp
public static TriangulateResult Triangulate(Paths64 subject, Paths64 solution, bool useDelaunay = true);
public static TriangulateResult Triangulate(PathsD subject, int decimalPrec, PathsD solution, bool useDelaunay = true);
```

*Delphi*

```pascal
function Intersect(const subjects: TPaths64; out solution: TPaths64; useDelaunay: Boolean = true): TriangulateResult;
function Intersect(const subjects: TPathsD; decPrecision: integer; out solution: TPathsD; useDelaunay: Boolean = true): TriangulateResult;
```

This function [**Triangulates**](https://en.wikipedia.org/wiki/Polygon_triangulation) `subject` polygons. By default, the algorithm performs [**Constrained Delaunay Triangulation**](https://en.wikipedia.org/wiki/Constrained_Delaunay_triangulation), but the function can also produce simpler triangles that avoids the overhead of Delaunay compliance.

While polygons in *clipping* operations may intersect and even self-intersect, `subject` polygons passed to this function **must not intersect**, either with other polygons or through self-intersections. If intersections are possible in `subject` polygons, these must be removed (eg. via a [**Union**](Union) operation) before performing Triangulation, otherwise the function will fail.

**C++ Example:**

```cpp
SvgReader sr = SvgReader(folder + "coral3.svg"); 
PathsD subject = sr.paths; 
Triangulate(subject, 0, sol, true); 
DisplaySolution("coral3_t.svg", sol, multicolor);
```

**C# Example:**

```csharp
string TestFile = "coral3.svg"; 
srcFile = svgFolder + TestFile; 
SvgReader sr = new(srcFile); 
PathsD pp = sr.Paths; 
if (Clipper.Triangulate(pp, 0, out solution) == TriangulateResult.success)  
  Display(solution, tmpFolder + TestFile);
```

![](images/coral3.svg)   ![](images/coral3_t.svg)

## See Also

[Union](Union), [TriangulateResult](TriangulateResult)
