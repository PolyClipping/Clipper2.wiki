<sub>[Home](Home) › [Clipper.Engine](Clipper-Engine-Unit) › PolyPath64</sub>

# PolyPath64

## Ancestors

PolyPathBase

**PolyPath64** objects are contained inside [**PolyTree64**](PolyTree64)s and represents a single polygon contour. **PolyPath64**s can also contain children, and there's no limit to nesting. Each child's [**Polygon**](PolyPath64-Polygon) will be inside its parent's **Polygon**.

**C++ Example:**

```cpp
PolyPath64 polypath;
//populate polypath in a clipping function then ...

for (auto child in polypath)
  //do something with child, or ...

for (size_t i = 0; i < polypath.Count(); ++i)
  //do something else with polypath[i]
```

**C# Example:**

```csharp
PolyPath64 polypath = new PolyPath64();
//populate polypath in a clipping function then ...

foreach (PolyPath64 child in polypath)
  //do something with child, or ...

for (int i = 0; i < polypath.Count; i++)
  //do something else with polypath[i]
```

## Reference

| Methods                   | Properties                    |
|---------------------------|-------------------------------|
| [Clear](PolyPath64-Clear) | [Child](PolyPath64-Child)     |
|                           | [Count](PolyPath64-Count)     |
|                           | [IsHole](PolyPath64-IsHole)   |
|                           | [Level](PolyPath64-Level)     |
|                           | [Polygon](PolyPath64-Polygon) |

## See Also

[PolyPathD](PolyPathD), [PolyTree64](PolyTree64)
