<sub>[Home](Home) › [clipper.offset.h](Clipper-Offset-Unit) › [ClipperOffset](ClipperOffset) › ClipperOffset.Execute</sub>

# ClipperOffset.Execute

```cpp
void Execute(double delta, Paths64& paths);
void Execute(double delta, PolyTree64& polytree);
void Execute(DeltaCallback64 delta_cb, Paths64& paths);
```

With closed paths (polygons), a positive `delta` specifies how much outer polygon contours will expand and how much inner "hole" contours will contract (and the converse with negative deltas).

With open paths (polylines) including [**EndType::Joined**](EndType), each side is offset by the magnitude of `delta`, so the inflated line is twice as **wide** as that.

`Execute` can also be called multiple times (using different deltas).

The third overload sets a delta callback that gives each vertex its own delta, then offsets as `Execute(1.0, paths)` would. The callback stays set for later calls, including those given a constant `delta`, until `SetDeltaCallback(nullptr)` clears it. A call whose `delta` has a magnitude under 0.5 doesn't offset (see [**ClipperOffset**](ClipperOffset#notes) note 11), so it doesn't call the callback either.

If the offset can't be built within the [coordinate range](Overview#coord_range), `Execute` leaves `paths` or `polytree` empty and `ErrorCode()` returns 64 (range error). This happens if: 1. an input coordinate lies outside the range, 2. `delta` (or a value from the delta callback) is infinite, NaN or at least `MAX_COORD` in magnitude, 3. a miter join or any other offset point falls outside the range, or 4. a round join, round end cap or single point's circle needs more arc steps than an `int` can count.  `delta` is checked even when no paths were added.  [**ClampToRange**](ClipperOffset-ClampToRange) clamps these offsets instead, except for a NaN delta.  It also caps the arc steps of every offset, including ones that wouldn't have failed.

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

[ClampToRange](ClipperOffset-ClampToRange), [InflatePaths](InflatePaths), [EndType](EndType)
