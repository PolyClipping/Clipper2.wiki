<sub>[Home](Home) › clipper.offset.h</sub>

# clipper.offset.h

![](images/rabbit_offset.svg) This header contains the [**ClipperOffset**](ClipperOffset) class that performs all polygon offsetting. Nevertheless, the vast majority of offset operations can be performed using the simple [**InflatePaths**](InflatePaths)<sup>\*</sup> function that's found in [**clipper.h**](Clipper-Unit).

<sup>\*</sup> The **InflatePaths** function name was preferred over **OffsetPaths** because programmers often use *offset* when they're referring to [**translation**](https://en.wikipedia.org/wiki/Translation_(geometry)). Hopefully **InflatePaths** will be less confusing despite it encapsulating and performing most of the functions of the [**ClipperOffset**](ClipperOffset) class.

## Contents

## Classes

[ClipperOffset](ClipperOffset)

## See Also

[ClipperOffset](ClipperOffset), [clipper.h](Clipper-Unit), [InflatePaths](InflatePaths)
