<sub>[Home](Home) › [Clipper.Offset](Clipper-Offset-Unit) › [ClipperOffset](ClipperOffset) › ClipperOffset.Constructor</sub>

# ClipperOffset.Constructor

*Delphi*

```pascal
constructor Create(miterLimit: double; arcTolerance: double; PreserveCollinear: Boolean; ReverseSolution: Boolean);
```

*C++*

```cpp
ClipperOffset(double miter_limit = 2.0, double arc_tolerance = 0.0, bool preserve_collinear = false, bool reverse_solution = false)
```

*C#*

```csharp
ClipperOffset(double miterLimit = 2.0, double arcTolerance = 0.01, bool preserveCollinear = false, bool reverseSolution = false);
```

Creates a **ClipperOffset** object, using the supplied (or default) parameters.

## See Also

[ArcTolerance](ClipperOffset-ArcTolerance), [MiterLimit](ClipperOffset-MiterLimit), [ReverseSolution](ClipperOffset-ReverseSolution)
