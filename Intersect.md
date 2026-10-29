<sub>[Home](Home) › [clipper.h](Clipper-Unit) › Intersect</sub>

# Intersect

```cpp
Paths64 Intersect(const Paths64& subjects, const Paths64& clips, FillRule fillrule);
PathsD Intersect(const PathsD& subjects, const PathsD& clips, FillRule fillrule, int decimalPrec);
```

This function only intersects **closed** [subject](Overview#terminology) paths with [clip](Overview#terminology) paths. More complex clipping operations (eg clipping **open** paths), will require you to use the [**Clipper64**](Clipper64) or [**ClipperD**](ClipperD) classes directly.

When using floating point types, the `precision` parameter specifies the desired coordinate precision (up to 8 decimal places).

**Example:**

```cpp
Paths64 subject, clip, solution;
subject.push_back(MakePath({100, 50, 10, 79, 65, 2, 65, 98, 10, 21}));
clip.push_back(MakePath({98, 63, 4, 68, 77, 8, 52, 100, 19, 12}));
solution = Intersect(subject, clip, FillRule::NonZero);  
//draw solution
```

![](images/none.svg)   ![](images/intersect.svg)

## See Also

[Overview](Overview), [Clipper64](Clipper64), [ClipperD](ClipperD), [FillRule](FillRule)
