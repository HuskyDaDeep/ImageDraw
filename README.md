# Img2Vec

A fast desktop app, written in C++17, that converts raster images (PNG, JPG, BMP, TGA, GIF) into clean vector graphics. It has a small, color-free GUI: choose an image, convert it, inspect the result, then export it as SVG, PDF, EPS or PNG.

It is built for flat-color artwork: logos, icons, cartoons, illustrations, t-shirt designs and similar. Photos work too, but they come out as a stylized, posterized version of the original (see [Limitations](#limitations)).

> **Status:** the vectorizer, renderer and exporters (`vectorizer.cpp`, `raster.cpp`, `exporter.cpp`) were compiled and tested with several real images. The GUI (`main.cpp`) was written against Dear ImGui 1.91.5 but has **not** been compiled by its author's tooling yet, so a small fix may be needed on the first build. If you hit a compile error, open an issue with the message.

---

## Contents

- [Features](#features)
- [Quick start](#quick-start)
- [Building](#building)
- [Using the app](#using-the-app)
- [Settings guide](#settings-guide)
- [How it works](#how-it-works)
- [Project structure](#project-structure)
- [Performance](#performance)
- [Limitations](#limitations)
- [Troubleshooting](#troubleshooting)
- [Roadmap](#roadmap)
- [Third-party libraries](#third-party-libraries)

---

## Features

- **Two-tab interface:** *1. Choose image* and *2. Result*. Everything (code and UI) is in English, and the layout uses no custom colors.
- **Drag and drop** an image onto the window, or use the file dialog.
- **Presets:** Logo, Illustration and Photo, plus a Custom state when you move any slider.
- **Real vector preview** with zoom, panning and a before/after comparison slider. The preview is rendered from the vector data, not from the quantized bitmap.
- **Export from one download icon:** SVG, PDF, EPS, PNG (original size or 2x), or copy the SVG code to the clipboard.
- **Responsive:** conversion runs on a worker thread with a progress bar and a Cancel button.
- **Multi-threaded** color conversion, quantization and layer tracing.
- **Transparent background option:** removes the background color connected to the image border.
- **Large images:** images above a configurable size are traced at a reduced size, and the output keeps the original coordinates.

## Quick start

1. Install the build tools (see [Building](#building)).
2. Build and run:

   ```
   cmake -B build
   cmake --build build --config Release
   ```
3. Start the app, drop an image on the window, pick a preset, press **Convert to vector**, and use the download icon on the *Result* tab.

## Building

### Requirements

- CMake 3.20 or newer
- A C++17 compiler (MSVC 2019+, GCC 9+, Clang 10+)
- Git (CMake downloads the dependencies with it)
- OpenGL 3.0+ drivers

All libraries are fetched automatically by CMake (see [Third-party libraries](#third-party-libraries)); nothing else needs to be installed by hand.

### Windows (PowerShell)

Install the tools. If `winget` fails (for example with `0x80080008`), install them manually:

| Tool | Where |
|---|---|
| Git | https://git-scm.com/download/win |
| CMake | https://cmake.org/download/ (check *Add CMake to the system PATH*) |
| C++ compiler | *Build Tools for Visual Studio 2022*, workload **Desktop development with C++** |

Close and reopen PowerShell, then:

```powershell
cmake --version
git --version

cmake -B build
cmake --build build --config Release
.\build\Release\img2vec.exe
```

If CMake cannot find a compiler, run the same commands from the **Developer PowerShell for VS 2022**.

### Linux

```bash
sudo apt install build-essential cmake git libgtk-3-dev xorg-dev libgl1-mesa-dev
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
./build/img2vec
```

### macOS

Change `"#version 130"` to `"#version 150"` in `main.cpp` (the `ImGui_ImplOpenGL3_Init` call), then build with the same CMake commands as Linux.

## Using the app

### Tab 1: Choose image

1. Press **Select image...** or drop a file on the window.
2. Pick a **Preset** (or adjust the sliders; the preset switches to *Custom*).
3. Press **Convert to vector**. A progress bar and a **Cancel** button replace it while the conversion runs.

When the conversion finishes, the app switches to the *Result* tab.

### Tab 2: Result

- **Zoom - / Zoom + / Fit**, or hold **Ctrl** and use the mouse wheel. When zoomed in, drag with the left mouse button to pan.
- **Compare with original** shows the source image on the left of a divider and the vector on the right; move the divider with the slider.
- The status line shows the number of color layers and paths.
- The **download icon** (bottom right) opens the export menu:

| Item | Output |
|---|---|
| Save as SVG... | Scalable vector, even-odd fills |
| Save as PDF... | One-page PDF with vector paths |
| Save as EPS... | Encapsulated PostScript |
| Save as PNG (original size)... | Rasterized from the vector, transparent where the image is transparent |
| Save as PNG (2x)... | Same, at twice the size |
| Copy SVG code to clipboard | For pasting into editors or HTML |

EPS and PDF output has no transparency support.

## Settings guide

| Control | Range | What it does |
|---|---|---|
| **Preset** | Logo / Illustration / Photo / Custom | Loads a set of values (below) |
| **Colors** | 2 to 32 | Number of base colors in the palette |
| **Ignore specks** | 0 to 200 px² | Shapes smaller than this are dropped (short, elongated strokes are kept when *Keep fine details* is on) |
| **Simplify** | 0.1 to 5.0 px | Path simplification. Higher = fewer points, smoother but less exact. Small shapes automatically use a tighter value |
| **Clean edges** | 0 to 3 passes | Replaces isolated or 1 px slivers produced by anti-aliasing with the surrounding color |
| **Shading detail** | 0 to 4 | Adds extra tones where colors vary smoothly (gradients, soft shadows). Stops by itself when regions are already uniform |
| **Texture** | Off / Light / Strong | Simplifies grunge, halftone and speckle textures (median filter + majority filter + larger minimum shape size) |
| **Max size (px)** | 512 to 4096 | Longest side used for tracing. Larger images are reduced for processing; output coordinates keep the original size |
| **Smooth curves** | on/off | Fits cubic Béziers with corner detection. Off gives straight-segment polygons |
| **Keep fine details** | on/off | Preserves hairlines and thin strokes (see below) |
| **Reduce noise** | on/off | Light 3×3 blur before quantization, useful for JPEG artifacts and photos |
| **Remove background** | on/off | Makes the border-connected background color transparent |

### Presets

| Preset | Colors | Specks | Simplify | Denoise | Clean edges | Shading |
|---|---|---|---|---|---|---|
| Logo | 6 | 4 | 0.4 | off | 1 | 0 |
| Illustration | 12 | 8 | 0.6 | off | 1 | 1 |
| Photo | 24 | 16 | 1.0 | on | 2 | 2 |

All presets use *Smooth curves* on, *Keep fine details* on, *Texture* Off and *Max size* 2048.

### Recommended starting points

| Image | Suggestion |
|---|---|
| Logo, icon, flat vector-style art | Logo preset; raise *Colors* if tones merge |
| Cartoon or illustration with shading | Illustration preset; try 16 to 24 colors, *Shading detail* 1 to 2, *Ignore specks* 2 to 4 |
| Detailed AI-generated art with soft shadows | 24 to 32 colors, *Shading detail* 2, *Ignore specks* 2 to 4, *Simplify* 0.6 |
| Halftone, distressed or grunge textures | *Texture* Light or Strong; turn *Keep fine details* off if the file is too heavy |
| Photo | Photo preset (expect a posterized look) |
| T-shirt or print design on a solid background | Turn on *Remove background* |

### About *Keep fine details*

Hairlines are 1 to 2 px wide and anti-aliased, so their darkest pixel is often just a mid tone that gets absorbed by the surrounding color. With this option on, the converter:

- keeps lines of one color over a uniform surrounding when cleaning edges,
- keeps short, clearly elongated strokes that would fail the minimum-area test,
- darkens dark features narrower than about 4 px before quantization (a black-hat filter on luminance) so they quantize to the stroke color.

The darkening step is skipped when *Texture* is on or *Reduce noise* is on. On halftone images the option produces more paths; turn it off there.

## How it works

The pipeline (all in `vectorizer.cpp`):

1. **Preprocess.** Optional box-filter downscale to *Max size*; optional 3×3 denoise; optional per-channel median filter for *Texture*; optional thin-line darkening for *Keep fine details*.
2. **Color space.** Pixels are converted to CIE Lab, so color distances match perception better than RGB. Optionally, the background connected to the image border is flood-filled to transparent.
3. **Palette.** The local color gradient of every pixel is measured. The palette is trained with k-means (farthest-point initialization) **only on flat pixels**, so the blended colors of anti-aliased edges never become palette entries (this removes halos and fringes). Images that are mostly gradients (photos) train on all pixels instead.
4. **Shading tones.** If *Shading detail* > 0, the palette entry with the largest color error is repeatedly split along its principal axis, until the extra budget is used or every entry is visually uniform. Flat colors never get extra tones.
5. **Assignment.** Flat pixels take the nearest palette color. Edge pixels are classified: if their color is a blend of two nearby colors (anti-aliasing), they snap to the closest of those; otherwise (a real thin feature) they take the closest palette color overall.
6. **Cleanup.** Optional majority filter (*Texture*) and edge-cleanup passes (*Clean edges*).
7. **Layers.** Colors are ordered by pixel count. Layer *L* contains the pixels of its color plus a 2 px band into higher-ranked neighbors. The band is hidden under the upper layer but guarantees there are never gaps, and layers never repeat each other's boundaries, so anti-aliased edges are not composited through several unrelated layers. The largest layer becomes a plain rectangle when the image has no transparency.
8. **Contours.** Each layer mask is smoothed with a `[1 2 1]` kernel and traced with **marching squares** at sub-pixel precision, which avoids the staircase look of pixel-edge tracing. Work is limited to each layer's bounding box.
9. **Curves.** Each loop is filtered by area and elongation, simplified with Douglas–Peucker (tolerance shrinks for small shapes), scanned for corners, and converted into line segments and cubic Béziers whose tangents are estimated from neighboring points. Corners keep straight, sharp joins.
10. **Rendering and export.** A small anti-aliased scanline renderer (even-odd fill, 4 vertical samples per pixel) draws the preview and PNG exports. SVG, PDF and EPS are written directly from the same path data.

Threading: Lab conversion, palette assignment, filters and layer tracing run in parallel (up to 8 threads for pixel work and up to 4 for layers, limited by a memory budget of roughly 24 bytes per cell per worker).

## Project structure

```
Img2Vec/
├── CMakeLists.txt     Build file; downloads GLFW, Dear ImGui, stb and nativefiledialog-extended
├── main.cpp           GUI: tabs, controls, presets, preview, compare slider, export menu
├── vectorizer.h       Options, path data model (Loop / Seg / Shape), vectorize() API
├── vectorizer.cpp     The conversion pipeline described above
├── raster.h / .cpp    Software renderer for the preview and PNG export
├── exporter.h / .cpp  SVG, PDF and EPS writers; UTF-8 safe file writing
└── README.md
```

Core API (no GUI dependency, so it can be reused in a command-line tool):

```cpp
Options opt;                       // see vectorizer.h
Control ctl;                       // progress and cancel, shared with another thread
VectorImage v = vectorize(rgba, width, height, opt, &ctl);
std::string svg = toSVG(v);        // exporter.h
std::vector<uint8_t> px = renderRGBA(v, width, height);   // raster.h
```

## Performance

Measured in a development sandbox with **one CPU core**; a multi-core PC should be faster. Times are for the conversion only.

| Image | Settings | Time | SVG size |
|---|---|---|---|
| 1024×1024 cartoon | 16 colors, shading 1 | about 0.2 to 0.4 s | about 0.35 MB |
| 896×1088 AI illustration | 24 colors, shading 2, specks 4 | about 0.4 to 0.55 s | about 0.8 MB |
| 2048×2048 halftone art | 12 colors, Texture Off | about 1.0 to 1.2 s | about 1.6 to 3 MB |
| 2048×2048 halftone art | 12 colors, Texture Light / Strong | about 3 s / 4.4 s | about 1.1 to 2.2 MB / 1.3 MB |
| 2048×1536 noisy photo-like | 24 colors | about 1.7 s | about 1 MB |

*Texture* is the slowest option because of the median filter. File sizes depend heavily on how many fine details the image has.

## Limitations

- **Gradients become bands.** There is no gradient fitting yet. *Shading detail* and more colors make the steps finer, but they remain visible in strong gradients.
- **Photos are posterized.** The method reduces the image to flat color regions.
- **Not a Potrace-level curve fit.** Curves come from simplified points with estimated tangents. Small or very pointed shapes can show slight imperfections.
- **Sharp corners are rounded by about 0.3 px** because of the mask smoothing used for sub-pixel contours.
- **Very thin or faint details** (below about 1 px, or with low contrast) can still be lost.
- **Thin dark strokes may look slightly bolder** than in the original when *Keep fine details* is on.
- **Texture and halftone** produce many small shapes unless *Texture* is used, which in turn removes the dotted look.
- **EPS and PDF** exports have no transparency. A transparent background simply has no background shape.
- **Memory:** tracing uses roughly 24 bytes per cell of each layer's bounding box per worker.
- The GUI has not been verified on all platforms.
- `stb` is fetched from its `master` branch; pin it to a commit in `CMakeLists.txt` for reproducible builds.

## Troubleshooting

| Problem | What to try |
|---|---|
| `cmake` is not recognized | Install CMake and reopen the terminal so it is on `PATH` |
| `winget` fails with `0x80080008` | Run `winget source reset --force`, or install the tools manually from the links above |
| CMake cannot find a C++ compiler | Install the *Desktop development with C++* workload, or use the Developer PowerShell for VS |
| First configure is slow | It is downloading the dependencies; this happens once |
| Output looks blurry or flat | Raise *Colors*, set *Shading detail* to 2, lower *Ignore specks* to 2 to 4, lower *Simplify* |
| Fringes or odd colors around letters | Keep *Clean edges* at 1 or 2 and avoid very low *Colors* |
| Fine strokes are broken | Make sure *Keep fine details* is on and *Reduce noise* / *Texture* are off |
| SVG is too heavy | Lower *Colors* and *Shading detail*, raise *Ignore specks* and *Simplify*, or use *Texture* |
| Halftone dots become noisy blobs | Use *Texture* Light or Strong |
| Cannot open a file with accented characters | Paths are handled as UTF-8; make sure the file is readable and not locked |
| macOS shows a shader error | Use `"#version 150"` in `main.cpp` |

## Roadmap

- Sharper corners (fit straight lines on each side and use their intersection).
- Real linear and radial gradients in SVG, with matching preview, PNG and PDF support.
- Texture *Preserve* mode (keep grunge as a separate, simplified layer).
- Command-line mode and automated tests for the core.
- Native share integration per platform.

## Third-party libraries

Fetched by CMake at configure time:

| Library | Version | Use |
|---|---|---|
| [GLFW](https://github.com/glfw/glfw) | 3.4 | Window and input |
| [Dear ImGui](https://github.com/ocornut/imgui) | v1.91.5 | GUI |
| [stb](https://github.com/nothings/stb) | master | `stb_image` (loading) and `stb_image_write` (PNG export) |
| [nativefiledialog-extended](https://github.com/btzy/nativefiledialog-extended) | v1.2.1 | Native open and save dialogs |

Check each project's license before redistributing binaries. This project has no license file yet; add one that fits how you plan to share it.
