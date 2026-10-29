<sub>[Home](Home) › [clipper.h](Clipper-Unit) › MakePath</sub>

# MakePath

```cpp
Path64 MakePath(const T(&list)[N]);
PathD MakePathD(const T(&list)[N]);
```

**Example:**

```cpp
Path64 path1 = Clipper2Lib::MakePath({10,10, 100,10, 100,100, 10,100});
```
