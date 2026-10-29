<sub>[Home](Home) › [clipper.h](Clipper-Unit) › BooleanOp</sub>

# BooleanOp

```cpp
Paths64 BooleanOp(ClipType cliptype, FillRule fillrule,
 const Paths64& subjects, const Paths64& clips);
PathsD BooleanOp(ClipType cliptype, FillRule fillrule,
 const PathsD& subjects, const PathsD& clips, int precision);
void BooleanOp(ClipType clipType, FillRule fillRule,
 const Paths64& subject, const Paths64& clip, PolyTree64& solution);
void BooleanOp(ClipType clipType, FillRule fillRule,
 const PathsD& subject, const PathsD& clip, PolyTreeD& solution, int precision);
```

This function is a generic alternative to the [**Intersect**](Intersect), [**Difference**](Difference), [**Union**](Union) and [**XOR**](XOR) functions.

When using floating point types, the `precision` parameter indicated the desired coordinate precision (up to 8 decimal places).

## See Also

[Difference](Difference), [Intersect](Intersect), [Union](Union), [XOR](XOR)
