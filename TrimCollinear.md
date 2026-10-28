<sub>[Home](Home) › [Clipper](Clipper-Unit) › TrimCollinear</sub>

# TrimCollinear

*Delphi*

```pascal
function TrimCollinear(const p: TPath64; isOpenPath: Boolean = false): TPath64;
function TrimCollinear(const p: TPathD; precision: integer; isOpenPath: Boolean = false): TPathD;
```

*C++*

```cpp
inline Path64 TrimCollinear(const Path64& p, bool is_open_path = false);
inline PathD TrimCollinear(const PathD& p, int precision, bool is_open_path = false);
```

*C#*

```csharp
public static Path64 TrimCollinear(Path64 path, bool is_open = false);
public static PathD TrimCollinear(PathD path, int precision bool, is_open = false);
```

This function removes the vertices between adjacent collinear segments. It will also remove duplicate vertices (adjacent vertices with identical coordinates).

With floating point paths, the `precision` parameter indicates the decimal precision that's required when determining collinearity.

Note: While duplicate vertices will be removed automatically from clipping solutions, collinear edges will not unless the **Clipper** object's **PreserveCollinear** property had been disabled.

## See Also

[Clipper64.PreserveCollinear](Clipper64-PreserveCollinear), [ClipperD.PreserveCollinear](ClipperD-PreserveCollinear)
