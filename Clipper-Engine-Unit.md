<sub>[Home](Home) › Clipper.Engine</sub>

# Clipper.Engine

To accommodate clipping paths with integer or floating point coordinates, the **Clipper2 Library** supports two simple [**path**](Overview#terminology) structures (ie [**Paths64**](Paths64) and [**PathsD**](PathsD)). And likewise, there are two clipping classes [**Clipper64**](Clipper64) and [**ClipperD**](ClipperD) that accommodate these two path types. Nevertheless it's important to note that **PathsD** paths will be converted to and from **Paths64** paths during clipping, since all clipping is performed internally on **Paths64** structures (see [**Robustness**](Robustness)).

The [**PolyTree64**](PolyTree64) and [**PolyTreeD**](PolyTreeD) classes are read-only data structures. These structures are alternatives to **Paths64** and **PathsD** to receive polygon clipping solutions. Their more complex tree structure exposes polygon ownership (ie which outer polygon contours contain holes and which holes contain other polygons etcetera, to any level of nesting). However, building **Polytree** objects does require more processing and reduces clipping performance by about 5-10%.

Finally, for most clipping operations you won't need to use the **Clipper64** and **ClipperD** classes directly. The clipping functions in the [**Clipper**](Clipper-Unit) unit (eg [**Intersect**](Intersect)) nicely hide the mechanics of using these classes. Nevertheless you may need to use these classes directly for some clipping tasks (eg. when clipping open paths).

## Contents

## Classes

[Clipper64](Clipper64) · [ClipperD](ClipperD) · [PolyPath64](PolyPath64) · [PolyPathD](PolyPathD) · [PolyTree64](PolyTree64) · [PolyTreeD](PolyTreeD)

## See Also

[Robustness](Robustness), [Clipper64](Clipper64), [ClipperD](ClipperD), [PolyTree64](PolyTree64), [PolyTreeD](PolyTreeD), [Clipper](Clipper-Unit), [Intersect](Intersect), [Paths64](Paths64), [PathsD](PathsD)
