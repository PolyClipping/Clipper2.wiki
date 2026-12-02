<sub>[Home](Home) › [clipper.offset.h](Clipper-Offset-Unit) › [ClipperOffset](ClipperOffset) › ClipperOffset.ClampToRange</sub>

# ClipperOffset.ClampToRange

```cpp
bool ClampToRange() const;
void ClampToRange(bool clamp_to_range);
```

ClampToRange is false by default.  In that case an offset that can't be built within the [coordinate range](Overview#coord_range) fails, [**Execute**](ClipperOffset-Execute) returns no paths and `ErrorCode()` returns 64 (range error).  Set it to true if you want such an offset clamped instead.

When it's set, a delta from Execute or from the delta callback that is infinite, or at least `MAX_COORD` (2<sup>61</sup> − 1) in magnitude, keeps its sign and takes the largest magnitude below `MAX_COORD`. Input and offset points (miter points included) have each out-of-range coordinate clamped to the nearest limit, and `ErrorCode()` stays 0.  The one exception is a NaN delta.  There is no magnitude to clamp, so it still fails with a range error.

This setting also caps round joins, round end caps and a single point's circle at 2<sup>20</sup> steps per full circle.  Please note that the cap applies to every offset, including ones that would have succeeded with the default.

Execute reads the setting each time it runs, so it also applies to paths you added earlier.  This means that after a range error you can turn it on and call Execute again with the same paths.  Turning it back off makes Execute reject out-of-range input again.

*Caution: A clamped point can cut across the region where an edge left the coordinate range.  The result will stay in range but can differ in shape from the true offset.  A capped arc can also be coarser than [**ArcTolerance**](ClipperOffset-ArcTolerance) asks for.*

By default a single point's circle that fits can still fail when double precision rounds one of its points to ±2<sup>61</sup>. With this set, the circle is built again. For a centre coordinate beyond 2<sup>53</sup> in magnitude, each offset is rounded before it is added, and otherwise the sum is rounded.

[**InflatePaths**](InflatePaths) always uses the default. To clamp, use a ClipperOffset directly.

```cpp
ClipperOffset offsetter;
offsetter.ClampToRange(true);
offsetter.AddPaths(subject, JoinType::Miter, EndType::Polygon);
Paths64 solution;
offsetter.Execute(delta, solution); // never fails for range unless delta is NaN
```

## See Also

[ArcTolerance](ClipperOffset-ArcTolerance), [Execute](ClipperOffset-Execute), [InflatePaths](InflatePaths), [MiterLimit](ClipperOffset-MiterLimit)
