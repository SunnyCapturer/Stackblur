<div align="center">

# Stackblur

**用 KDE StackBlur 算法绘制窗口阴影的 Qt/C++ 小示例。**

**简体中文** · [English](README.md)

<img src="https://img.shields.io/badge/status-archived-inactive" alt="已归档" />
<img src="https://img.shields.io/badge/C%2B%2B-17-00599C" alt="C++17" />
<img src="https://img.shields.io/badge/Qt-5.15%20%7C%206-41CD52" alt="Qt 5.15 | 6" />
<img src="https://img.shields.io/badge/CMake-3.16%2B-064F8C" alt="CMake 3.16+" />

</div>

> **本仓库已归档。** 保留在线上，作为从 Qt 程序调用 KDE 图像滤镜的参考。

## 简介

KDE `kio` 图像滤镜中的 `ImageFilter::shadowBlur()` 接收一个 `QImage`、模糊半径与阴影颜色，为已绘制的内容生成柔和的投影。本示例把它包在一个最小的 Qt Widgets 工程里，无需引入整套 KDE 依赖即可试用和对比效果。

仓库中保留了两份上游滤镜实现，便于对照：

| 目录 | 来源 |
| --- | --- |
| `stackblur/master/` | [KDE/kio-extras — thumbnail/imagefilter.cpp](https://github.com/KDE/kio-extras/blob/master/thumbnail/imagefilter.cpp) |
| `stackblur/sinp-4.14/` | [KDE/kdelibs 4.14 — kio/kio/imagefilter.cpp](https://github.com/KDE/kdelibs/blob/KDE/4.14/kio/kio/imagefilter.cpp) |

## 示例做了什么

`main.cpp` 创建一个 200×200 的 ARGB 图像，用 `QPainter` 画上图形，再调用 `ImageFilter::shadowBlur(image, radius, shadowColor)`，最后把结果写入文件；修改两个参数并重新运行即可调整半径与阴影颜色。

## 构建

环境要求：CMake 3.16+、支持 C++17 的编译器，以及带 Widgets 模块的 Qt 5.15 或 Qt 6。

```bash
cmake -B build -S .
cmake --build build -j
```

## 相关链接

| | |
| --- | --- |
| SunnyCapturer 系列 | <https://sunny.xmuli.tech/zh-cn/> |
| 截图工具档案 | <https://screenshot-archive.xmuli.tech/> |

---

<sub>[XMuli](https://github.com/XMuli) 的 [SunnyCapturer](https://github.com/SunnyCapturer) 系列作品之一。</sub>
