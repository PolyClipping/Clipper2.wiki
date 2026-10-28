<sub>[Home](Home) › [Clipper](Clipper-Unit) › Intersect</sub>

# Intersect

*Delphi*

```pascal
function Intersect(const subjects, clips: TPaths64; fillRule: TFillRule): TPaths64;
function Intersect(const subjects, clips: TPathsD; fillRule: TFillRule; decimalPrec: integer): TPathsD;
```

*C++*

```cpp
Paths64 Intersect(const Paths64& subjects, const Paths64& clips, FillRule fillrule);
PathsD Intersect(const PathsD& subjects, const PathsD& clips, FillRule fillrule, int decimalPrec);
```

*C#*

```csharp
public static Paths64 Intersect(Paths64 subject, Paths64 clip, FillRule fillRule);
public static PathsD Intersect(PathsD subject, PathsD clip, FillRule fillRule, int decimalPrec);
```

This function only intersects **closed** [subject](Overview#terminology) paths with [clip](Overview#terminology) paths. More complex clipping operations (eg clipping **open** paths), will require you to use the [**Clipper64**](Clipper64) or [**ClipperD**](ClipperD) classes directly.

When using floating point types, the `precision` parameter specifies the desired coordinate precision (up to 8 decimal places).

**C++ Example:**

```cpp
Paths64 subject, clip, solution;
subject.push_back(MakePath({100, 50, 10, 79, 65, 2, 65, 98, 10, 21}));
clip.push_back(MakePath({98, 63, 4, 68, 77, 8, 52, 100, 19, 12}));
solution = Intersect(subject, clip, FillRule::NonZero);  
//draw solution
```

**C# Example:**

```csharp
Paths64 subj = new Paths64();
Paths64 clip = new Paths64();
subj.Add(Clipper.MakePath(new int[] { 100, 50, 10, 79, 65, 2, 65, 98, 10, 21 }));
clip.Add(Clipper.MakePath(new int[] { 98, 63, 4, 68, 77, 8, 52, 100, 19, 12 }));
Paths64 solution = Clipper.Intersect(subj, clip, FillRule.NonZero);
//draw solution
```

![](images/none.svg)   ![](images/intersect.svg)

## See Also

[Overview](Overview), [Clipper64](Clipper64), [ClipperD](ClipperD), [FillRule](FillRule)
