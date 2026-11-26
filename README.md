<div align="center">

# Stackblur

**A small Qt/C++ demo that renders window shadows with the KDE StackBlur algorithm.**

[简体中文](README.zh_CN.md) · **English**

<img src="https://img.shields.io/badge/status-archived-inactive" alt="Archived" />
<img src="https://img.shields.io/badge/C%2B%2B-17-00599C" alt="C++17" />
<img src="https://img.shields.io/badge/Qt-5.15%20%7C%206-41CD52" alt="Qt 5.15 | 6" />
<img src="https://img.shields.io/badge/CMake-3.16%2B-064F8C" alt="CMake 3.16+" />

</div>

> **This repository is archived.** It stays online as a reference for how KDE's image filter can be called from a Qt application.

## Overview

`ImageFilter::shadowBlur()` from KDE's `kio` image filter takes a `QImage`, a blur radius and a shadow colour, and writes a soft drop shadow around the painted content. This demo wraps it in a minimal Qt Widgets project so the effect can be tried out and compared without pulling in the whole KDE stack.

Two copies of the upstream filter are kept for comparison:

| Directory | Origin |
| --- | --- |
| `stackblur/master/` | [KDE/kio-extras — thumbnail/imagefilter.cpp](https://github.com/KDE/kio-extras/blob/master/thumbnail/imagefilter.cpp) |
| `stackblur/sinp-4.14/` | [KDE/kdelibs 4.14 — kio/kio/imagefilter.cpp](https://github.com/KDE/kdelibs/blob/KDE/4.14/kio/kio/imagefilter.cpp) |

## What the demo does

`main.cpp` builds a 200×200 ARGB image, paints a shape into it, calls `ImageFilter::shadowBlur(image, radius, shadowColor)` and writes the result to disk, so the radius and shadow colour can be tuned by editing two values and running the program again.

## Building

Requirements: CMake 3.16+, a C++17 compiler and Qt 5.15 or Qt 6 with the Widgets module.

```bash
cmake -B build -S .
cmake --build build -j
```

## Related

| | |
| --- | --- |
| SunnyCapturer series | <https://sunny.xmuli.tech/> |
| Screenshot tool archive | <https://screenshot-archive.xmuli.tech/> |

---

<sub>Part of the [SunnyCapturer](https://github.com/SunnyCapturer) series by [XMuli](https://github.com/XMuli).</sub>
