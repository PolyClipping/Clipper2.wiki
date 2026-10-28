<sub>[Home](Home) › [Clipper](Clipper-Unit) › ZCallbackD</sub>

# ZCallbackD

*Delphi*

```pascal
TZCallbackD = procedure (const bot1, top1, bot2, top2: TPointD; var intersectPt: TPointD) of object;
```

*C++*

```cpp
typedef std::function<void(const PointD& e1bot, const PointD& e1top, const PointD& e2bot, const PointD& e2top, PointD& pt)> ZCallbackD;
```

*C#*

```csharp
public delegate void ZCallbackD(PointD bot1, PointD top1, PointD bot2, PointD top2, ref PointD intersectPt);
```

Z Callback function definitions.

## See Also

[ClipperD.ZCallback](ClipperD-ZCallback), [ZCallback64](ZCallback64), [USINGZ](USINGZ)
