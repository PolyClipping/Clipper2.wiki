<sub>[Home](Home) › Clipper.Export</sub>

# Clipper.Export

This **C++** unit contains the code that exports the Clipper library's functions via shared object files (.DLL or .so). To ensure that these functions can be accessed by any programming language, the exported path structures are simple C style arrays (of type `int64_t` and `double`). For details, see the extensive comments embedded in the [**clipper.export.h**](https://github.com/PolyClipping/Clipper2/blob/main/CPP/Clipper2Lib/include/clipper2/clipper.export.h) file.

The library also contains C++ code that creates a Windows DLL file, and several sample applications written in C# and Delphi that demonstrate accessing the DLL's functions from other languages.

### Exported functions:

- Version
- BooleanOp64 (`int64_t` array parameters)
- BooleanOpD (`double` array parameters)
- BooleanOp_PolyTree64
- BooleanOp_PolyTreeD
- InflatePaths64
- InflatePathsD
- RectClip64
- RectClipD
- RectClipLines64
- RectClipLinesD
- DisposeExportedCPath64
- DisposeExportedCPathD
- DisposeExportedCPaths64
- DisposeExportedCPathsD
- DisposeExportedCPolyTree64
- DisposeExportedCPolyTreeD
