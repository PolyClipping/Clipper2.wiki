<sub>[Home](Home) › [clipper.h](Clipper-Unit) › XOR</sub>

# XOR

```cpp
Paths64 Xor(const Paths64& subjects, const Paths64& clips, FillRule fillrule);
PathsD Xor(const PathsD& subjects, const PathsD& clips, FillRule fillrule, int decimalPrec);
```

This function [**'XORs'**](ClipType) **closed** [subject](Overview#terminology) paths and [clip](Overview#terminology) paths. However, with more complex clipping operations (eg when clipping **open** paths), you'll need to use the [**Clipper64**](Clipper64) or [**ClipperD**](ClipperD) classes directly.

When using floating point types, the `precision` parameter indicated the desired coordinate precision (up to 8 decimal places).

**Example:**

```cpp
Paths64 subject, clip, solution;
subject.push_back(MakePath({100, 50, 10, 79, 65, 2, 65, 98, 10, 21}));
clip.push_back(MakePath({98, 63, 4, 68, 77, 8, 52, 100, 19, 12}));
solution = Xor(subject, clip, FillRule::NonZero);  
//draw solution
```

![](images/none.svg)   ![](images/xor.svg)

## See Also

[Overview](Overview), [Clipper64](Clipper64), [ClipperD](ClipperD), [ClipType](ClipType), [FillRule](FillRule)
