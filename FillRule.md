<sub>[Home](Home) › [Clipper](Clipper-Unit) › FillRule</sub>

# FillRule

*Delphi*

```pascal
type TFillRule = (EvenOdd, NonZero, Positive, Negative);
```

*C++*

```cpp
enum FillRule {EvenOdd, NonZero, Positive, Negative};
```

*C#*

```csharp
public enum FillRule {EvenOdd, NonZero, Positive, Negative};
```

Complex polygons are defined by one or more closed paths that set both outer and inner polygon boundaries. But only portions of these paths (or 'contours') may be setting polygon boundaries, so crossing a path may or may not mean entering or exiting a 'filled' polygon region. For this reason complex polygons require *filling rules* that define which polygon sub-regions will be considered inside a given polygon, and which sub-regions will not.

The Clipper Library supports 4 filling rules: Even-Odd, Non-Zero, Positive and Negative. These rules are base on the **winding numbers** (see below) of each polygon sub-region, which in turn are based on the **orientation** of each path. Orientation is determined by the order in which vertices are declared during path construction, and whether these vertices progress roughly clockwise or counter-clockwise.

![](images/fillrule0.svg) Winding numbers for polygon sub-regions can be derived using the following algorithm:

1.  From a point that's outside a given polygon, draw an imaginary line through the polygon.
2.  Starting with a winding number of zero, and beginning at the start of this imaginary line, follow the line as it crosses the polygon.
3.  For each polygon contour that you cross, increment the winding number if the line is heading right to left (relative to your imaginary line), otherwise decrement the winding number.
4.  And as you enter each polygon sub-region, allocate to it the current winding number.

![](images/fillrule1.svg) ![](images/fillrule2.svg) ![](images/fillrule3.svg)  
**Filling Rules:**

- **Even-Odd**: Only odd numbered sub-regions are filled
- **Non-Zero**: Only non-zero sub-regions are filled
- **Positive**: Only sub-regions with winding counts \> 0 are filled
- **Negative**: Only sub-regions with winding counts \< 0 are filled

![](images/evenodd.svg) ![](images/nonzero.svg) ![](images/positive.svg) ![](images/negative.svg)

By far the most widely used fill rules are Even-Odd and Non-Zero. Most graphics rendering libraries ([AGG](http://www.antigrain.com/__code/include/agg_basics.h.html#filling_rule_e), [Android Graphics](http://developer.android.com/reference/android/graphics/Path.FillType.html), [Cairo](http://cairographics.org/manual/cairo-cairo-t.html#cairo-fill-rule-t), [GDI+](http://msdn.microsoft.com/en-us/library/windows/desktop/ms534120(v=vs.85).aspx), [OpenGL](http://www.glprogramming.com/red/chapter11.html), [Quartz 2D](http://developer.apple.com/library/ios/#documentation/GraphicsImaging/Conceptual/drawingwithquartz2d/dq_paths/dq_paths.html#//apple_ref/doc/uid/TP30001066-CH211-TPXREF101) etc) and vector graphics storage formats ([SVG](http://www.w3.org/TR/SVG/painting.html#FillRuleProperty), Postscript, [Photoshop](http://www.adobe.com/devnet-apps/photoshop/fileformatashtml/PhotoshopFileFormats.htm#50577409_17587) etc) support both these rules. However some libraries (eg Java's [Graphics2D](https://docs.oracle.com/javase/8/docs/api/java/awt/Graphics.html)) only support EvenOdd filling. *Android Graphics* and *OpenGL* are the only libraries that I'm aware of that support filling rules other than EvenOdd and NonZero.

**Additional notes:**

- Reversing a polygon's path will reverse its orientation, as will inverting the Y-axis in which it's displayed. Yet reversing orientation won't affect winding number odd-ness or even-ness, or whether it's zero. It will only change the winding number's *sign* (ie from positive to negative and vice-versa).
- Only clipping functions require filling rules together with path definitions. Polygon filling has no bearing on polygon offsetting.

## See Also

[Difference](Difference), [Intersect](Intersect), [Union](Union), [XOR](XOR)
