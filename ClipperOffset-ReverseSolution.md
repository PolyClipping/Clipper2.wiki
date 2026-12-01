<sub>[Home](Home) › [clipper.offset.h](Clipper-Offset-Unit) › [ClipperOffset](ClipperOffset) › ClipperOffset.ReverseSolution</sub>

# ClipperOffset.ReverseSolution

```cpp
void ReverseSolution(bool value);
```

Reverses the solution's orientation. Outer polygons then have negative orientation and holes positive.

Without it, outer polygons in the solution always have [**Positive**](IsPositive) orientation, whatever the orientation of the input (see [**ClipperOffset**](ClipperOffset#notes) note 6). In version 2.0.1 the first polygon group decided the solution's orientation, and this property reversed it relative to that group.

## See Also

[ClipperOffset](ClipperOffset), [IsPositive](IsPositive), [Constructor](ClipperOffset-Constructor)
