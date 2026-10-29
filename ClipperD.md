<sub>[Home](Home) › [clipper.engine.h](Clipper-Engine-Unit) › ClipperD</sub>

# ClipperD

## Ancestors

ClipperBase

The **ClipperD** class performs [boolean 'clipping'](ClipType). This class is very similar to [**Clipper64**](Clipper64) except that coordinates passed to `ClipperD` objects are of type `double` instead of type `int64_t`.

*Subject* and *Clip* paths are passed to a Clipper object via [**AddSubject**](ClipperD-AddSubject), [**AddOpenSubject**](ClipperD-AddOpenSubject) and [**AddClip**](ClipperD-AddClip) methods. Clipping operations are then initiated by calling [**Execute**](ClipperD-Execute). And `Execute` can be called multiple times (ie with different [ClipType](ClipType)s & [FillRule](FillRule)s) without having to reload these paths.

## Reference

| Methods                                   | Properties                                      |
|-------------------------------------------|-------------------------------------------------|
| [AddClip](ClipperD-AddClip)               | [PreserveCollinear](ClipperD-PreserveCollinear) |
| [AddOpenSubject](ClipperD-AddOpenSubject) | [ZCallback](ClipperD-ZCallback)                 |
| [AddSubject](ClipperD-AddSubject)         |                                                 |
| [Clear](ClipperD-Clear)                   |                                                 |
| [Constructor](ClipperD-Constructor)       |                                                 |
| [Execute](ClipperD-Execute)               |                                                 |
| [GetBounds](ClipperD-GetBounds)           |                                                 |

## See Also

[Clipper64](Clipper64), [ClipType](ClipType), [FillRule](FillRule)
