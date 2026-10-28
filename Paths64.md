<sub>[Home](Home) › [Clipper](Clipper-Unit) › Paths64</sub>

# Paths64

*Delphi*

```pascal
TPaths = array of TPath64;
```

*C++*

```cpp
typedef std::vector< Path64 > Paths64;
```

*C#*

```csharp
using Paths64 = List<List< Point64 >>;
```

`Paths64` represent one or more [Path64](Path64) structures. While a single path can represent a simple polygon, multiple paths are usually required to define complex polygons that contain one or more holes.

While it's *usual* to list outer path contours before their inner path (hole) contours, this isn't strictly necessary. Whether a given path in a **Paths64** object is a hole or otherwise is derived by its geometric position relative to the other paths in the **Paths64** object and with reference to a [**filling rule**](FillRule) that's usually associated with **Paths64** objects.

## See Also

[Clipper64.AddClip](Clipper64-AddClip), [Clipper64.AddOpenSubject](Clipper64-AddOpenSubject), [Clipper64.AddSubject](Clipper64-AddSubject), [Clipper64.Execute](Clipper64-Execute), [InflatePaths](InflatePaths), [FillRule](FillRule), [Path64](Path64), [PathsD](PathsD), [Point64](Point64)
