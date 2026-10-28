<sub>[Home](Home) › [Clipper.Engine](Clipper-Engine-Unit) › [PolyPath64](PolyPath64) › PolyPath64.Level</sub>

# PolyPath64.Level

*Delphi*

```pascal
property Level: Integer; //read-only
```

*C++*

```cpp
int Level(); const
```

*C#*

```csharp
int Level { get {} };
```

Indicates the level of nesting of the PolyPath64 object. The PolyTree64 object itself (which is simply a container since it has no [**Polygon**](PolyPath64-Polygon) contour) is level 0, and top-most polygons are at level 1.

## See Also

[Polygon](PolyPath64-Polygon)
