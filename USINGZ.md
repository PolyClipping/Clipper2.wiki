<sub>[Home](Home) › USINGZ</sub>

# USINGZ

```cpp
#define USINGZ
```

Occasionally users may wish to assign user-defined data to vertices, including vertices created at path intersections during clipping operations. To facilitate this, in addition to the X and Y members in [**Point64**](Point64) and [**PointD**](PointD) structures, the pre-processor directive `USINGZ` will add an `int64_t` `Z` member to these structures. (`Z` will only contain user-defined data, so don't confuse the additional `Z` member in these point structures with 3D coordinates.)

With the `USINGZ` directive set, users can assign user-defined data to every **Point64** or **PointD** in both *subject* and *clip* paths, and these values will be retained if these vertices are returned in clipping solutions. Additionally, a [**ZCallback**](Clipper64-ZCallback) function can be assigned to **Clipper64** and **ClipperD** objects that will allow users to assign user-defined `Z` values when new vertices are created at path intersections.

[**ClipperOffset**](ClipperOffset) also takes a Z callback through `SetZCallback`. For points where offset edges cross, if the crossing edges share a nonzero z the point takes that z.  Otherwise the final union calls the callback.  The offsetter itself makes a vertex where the two offset edges cross for a corner that meets the shrinking conditions of [**ClipperOffset**](ClipperOffset#notes) note 12, as well as for one that [**NonNegativeInput**](ClipperOffset-NonNegativeInput) applies to.  That vertex copies the input corner's z and the callback isn't called for it.

The CMake option `CLIPPER2_USINGZ` (`ON`, `OFF` or `ONLY`) controls whether the `Clipper2Z` library, which is compiled with `USINGZ` defined, is built. See the [UsingZ example](https://github.com/PolyClipping/Clipper2/tree/main/CPP/Examples/UsingZ).

Note: `USINGZ` will have a small impact on performance, so the library's default is to leave this directive undefined.

## See Also

[Clipper64.ZCallback](Clipper64-ZCallback), [ClipperD.ZCallback](ClipperD-ZCallback), [Point64](Point64), [PointD](PointD)
