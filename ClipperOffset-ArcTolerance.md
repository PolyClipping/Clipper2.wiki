<sub>[Home](Home) › [Clipper.Offset](Clipper-Offset-Unit) › [ClipperOffset](ClipperOffset) › ClipperOffset.ArcTolerance</sub>

# ClipperOffset.ArcTolerance

*Delphi*

```pascal
property ArcTolerance: double; //read and write
```

*C++*

```cpp
double ArcTolerance;
```

*C#*

```csharp
public double ArcTolerance {get; set;}
```

ArcTolerance is only relevant when offsetting with [**JoinType**](JoinType).Round and / or [**EndType**](EndType).Round (see [**ClipperOffset.AddPath**](ClipperOffset-AddPath) and [**ClipperOffset.AddPaths**](ClipperOffset-AddPaths)).

The **Clipper2 library** approximates arcs by using series of relatively short straight line segments (see [**Trigonometry**](Trigonometry)). And logically, shorter line segments will produce better arc approximations. But very short segments can degrade performance, usually with little or no discernable improvement in curve quality. Very short segments can even detract from curve quality, due to the effects of integer rounding.

Arc tolerance is user defined since there isn't an optimal number of line segments for any given arc radius (ie that perfectly balances curve approximation with performance). Nevertheless, when the user doesn't define an arc tolerance and uses the default value (0.0), a 'default' arc tolerance is calculated (see below) that generally produces visually smooth arc approximations, while avoiding excessively small segment lengths.

The default ArcTolerance is: offset_radius / 500.

*When changing ArcTolerance to a value \> 0, it needs to be a sensible fraction of the offset delta for the reasons given above.*

## See Also

[Trigonometry](Trigonometry), [AddPath](ClipperOffset-AddPath), [AddPaths](ClipperOffset-AddPaths), [EndType](EndType), [JoinType](JoinType)
