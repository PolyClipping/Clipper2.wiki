<sub>[Home](Home) › [Clipper](Clipper-Unit) › SimplifyPaths</sub>

# SimplifyPaths

*Delphi*

```pascal
function SimplifyPath(const path: TPath64; epsilon: double;
  isClosedPath: Boolean = true): TPath64; overload;
function SimplifyPaths(const paths: TPaths64;
  epsilon: double; isClosedPath: Boolean = true): TPaths64; overload;
function SimplifyPath(const path: TPathD;
  epsilon: double; isClosedPath: Boolean = true): TPathD; overload;
function SimplifyPaths(const paths: TPathsD;
  epsilon: double; isClosedPath: Boolean = true): TPathsD; overload;
```

*C++*

```cpp
inline Path<T> SimplifyPath(const Path<T>& path, double epsilon,
 bool isClosedPath = true);
inline Paths<T> SimplifyPaths(const Paths<T>& path, double epsilon,
 bool isClosedPath = true);
```

*C#*

```csharp
public static Path64 SimplifyPath(Path64 path, double epsilon, bool isClosedPath = true);
public static Paths64 SimplifyPaths(Paths64 path, double epsilon, bool isClosedPath = true);
public static PathD SimplifyPath(PathD path, double epsilon, bool isClosedPath = true);
public static PathsD SimplifyPaths(PathsD path, double epsilon, bool isClosedPath = true);
```

![](images/rabbit_offset.svg)  
This function removes vertices that are less than the specified `epsilon` distance from an imaginary line that passes through its 2 adjacent vertices. Logically, smaller epsilon values will be less aggressive in removing vertices than larger epsilon values.

This function is strongly recommended before [**offsetting**](InflatePaths) (ie before inflating/shrinking) when paths may contain redundant segments. (See notes on redundant segments [here](ClipperOffset).) And removing redundant segments is especially important when offsetting paths that have themselves been offset.

**C++ Code Sample:**

```cpp
#include "../../Clipper2Lib/clipper.h"
#include "../../Utils/clipper.svg.h"
#include "../../Utils/clipper.svg.utils.h"
...
using namespace Clipper2Lib;

int main()
{
  SvgReader svg_reader;
  svg_reader.LoadFromFile("./rabbit.svg");
  PathsD p = svg_reader.GetPaths(), solution;

  while (p.size())
  {
    //copy each iteration of 'p' into solution until 'p' is no more
    solution.reserve(solution.size() + p.size());
    copy(p.begin(), p.end(), back_inserter(solution));

    p = InflatePaths(p, -2.5, JoinType::Round, EndType::Polygon);
    p = SimplifyPaths(p, 0.025);
  }

  SvgAddSolution(svg, solution, false);
  SvgSaveToFile(svg, "rabbit_offset.svg", 338, 540, 0);
}
```

## See Also

[ClipperOffset](ClipperOffset), [InflatePaths](InflatePaths)
