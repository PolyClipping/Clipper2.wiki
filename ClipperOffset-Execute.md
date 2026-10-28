<sub>[Home](Home) › [Clipper.Offset](Clipper-Offset-Unit) › [ClipperOffset](ClipperOffset) › ClipperOffset.Execute</sub>

# ClipperOffset.Execute

*Delphi*

```pascal
procedure Execute(delta: double; out solution: TPaths64); overload;
procedure Execute(delta: double; polytree: TPolyTree64); overload;
```

*C++*

```cpp
void Execute(double delta, Paths64& paths);
void Execute(double delta, PolyTree64& polytree);
```

*C#*

```csharp
public void Execute(double delta, Paths64 paths);
public void Execute(double delta, PolyTree64 polytree);
```

With closed paths (polygons), a positive `delta` specifies how much outer polygon contours will expand and how much inner "hole" contours will contract (and the converse with negative deltas).

With open paths (polylines) including [**EndType.Joined**](EndType), `delta` specifies the **width** of the inflated line.

`Execute` can also be called multiple times (using different deltas).

```cpp
#include "clipper2/clipper.h"  
...
using namespace Clipper2Lib;

int main()
{
  Paths64 subjects, solution;
  subjects.push_back(MakePath({100,100, 1500,100, 100,1500, 1500,1500}));
  ClipperOffset co;
  co.AddPaths(subjects, JoinType::Miter, EndType::Square);
  co.Execute(200, solution);
  //draw polyline and inflated solution
}
```

![](images/offset2.svg)

```cpp
#include "clipper2/clipper.h"  
...
using namespace Clipper2Lib;

int main()
{
  Paths64 subjects, solution;
  // add outer polygon contour
  subjects.push_back(Ellipse(Rect64(100, 100, 1500, 1500)));
  // add inner "hole" contour (note reversed orientation)
  subjects.push_back(Ellipse(Rect64(400, 400, 1200, 1200)));
  std::reverse(subjects[0].begin(), subjects[0].end());
  ClipperOffset co;
  co.AddPaths(subjects, JoinType::Round, EndType::Polygon);
  co.Execute(100, solution);
  //draw polygon and inflated solution
}
```

![](images/offset1.svg)

## See Also

[InflatePaths](InflatePaths), [EndType](EndType)
