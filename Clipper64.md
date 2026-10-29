<sub>[Home](Home) › [clipper.engine.h](Clipper-Engine-Unit) › Clipper64</sub>

# Clipper64

## Ancestors

ClipperBase

The **Clipper** class performs [boolean 'clipping'](ClipType). This class is very similar to [**ClipperD**](ClipperD) except that coordinates passed to `Clipper64` objects are of type `int64_t` instead of type `double`.

*Subject* and *Clip* paths are passed to a Clipper object via [**AddSubject**](Clipper64-AddSubject), [**AddOpenSubject**](Clipper64-AddOpenSubject) and [**AddClip**](Clipper64-AddClip) methods. Clipping operations are then initiated by calling [**Execute**](Clipper64-Execute). And `Execute` can be called multiple times (ie with different [ClipType](ClipType)s & [FillRule](FillRule)s) without having to reload these paths.

## Reference

| Methods                                    | Properties                                       |
|--------------------------------------------|--------------------------------------------------|
| [AddClip](Clipper64-AddClip)               | [PreserveCollinear](Clipper64-PreserveCollinear) |
| [AddOpenSubject](Clipper64-AddOpenSubject) | [ReverseSolution](Clipper64-ReverseSolution)     |
| [AddSubject](Clipper64-AddSubject)         | [ZCallback](Clipper64-ZCallback)                 |
| [Clear](Clipper64-Clear)                   |                                                  |
| [Execute](Clipper64-Execute)               |                                                  |
| [GetBounds](Clipper64-GetBounds)           |                                                  |

## See Also

[ClipperD](ClipperD), [ClipType](ClipType), [FillRule](FillRule)
