<sub>[Home](Home) › [clipper.engine.h](Clipper-Engine-Unit) › PolyPathD</sub>

# PolyPathD

## Ancestors

PolyPathBase

**PolyPathD** objects are contained inside [**PolyTreeD**](PolyTreeD)s and represents a single polygon contour. **PolyPathD**s can also contain children, and there's no limit to nesting. Each child's [**Polygon**](PolyPathD-Polygon) will be inside its parent's **Polygon**.

## Reference

| Methods                  | Properties                   |
|--------------------------|------------------------------|
| [Clear](PolyPathD-Clear) | [Child](PolyPathD-Child)     |
|                          | [Count](PolyPathD-Count)     |
|                          | [IsHole](PolyPathD-IsHole)   |
|                          | [Level](PolyPathD-Level)     |
|                          | [Polygon](PolyPathD-Polygon) |

## See Also

[PolyPath64](PolyPath64), [PolyTreeD](PolyTreeD)
