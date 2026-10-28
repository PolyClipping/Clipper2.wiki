<sub>[Home](Home) › [Clipper.Engine](Clipper-Engine-Unit) › [PolyPathD](PolyPathD) › PolyPathD.Level</sub>

# PolyPathD.Level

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

Indicates the level of nesting of the `PolyPathD` object. The `PolyTreeD` object itself (which is simply a container since it has no [**Polygon**](PolyPathD-Polygon) contour) is level 0, and top-most polygons are at level 1.

## See Also

[Polygon](PolyPathD-Polygon)
