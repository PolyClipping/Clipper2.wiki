<sub>[Home](Home) › [Clipper](Clipper-Unit) › TranslatePath</sub>

# TranslatePath

*Delphi*

```pascal
function TranslatePath(const p: TPaths64, dx, dy: Int64): TPaths64;
```

*C++*

```cpp
void TranslatePath(Paths64 &p, int64_t dx, int64_t dy);
```

*C#*

```csharp
Paths64 TranslatePath(Paths64 p, long dx, long dy);
```

This function [**translates**](https://en.wikipedia.org/wiki/Translation_(geometry)) a path the specified distances relative to the X and Y axes. **Translation** is often called offsetting which is confusing since geometric [**offsetting**](InflatePaths) more specifically refers to creating [**parallel curves**](https://en.wikipedia.org/wiki/Parallel_curve).

## See Also

[InflatePaths](InflatePaths)
