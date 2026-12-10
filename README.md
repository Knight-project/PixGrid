# PixGrid Studio

**PixGrid Studio** is a zero-dependency, single-file browser-based workstation engineered for strict **1:1 pixel art, icon design, sprite animation, and crisp vector export**. Built with HTML5 Canvas, Tailwind CSS, and Vanilla JavaScript, it runs completely client-side with automatic local storage persistence.

---

## Key Features

### Precision 1:1 Drawing & Vector Tools

- **Pixel-Perfect Brush (`B`)**: Automatic L-shaped double-corner jaggy removal for clean 1px freehand lines, plus adjustable brush footprints (`1px` to `4px`).
- **Warm/Cool Pixel Shading Brush (`S`)**: Left-click to apply warm highlights; right-click to apply cool shadows with optional automatic hue-shifting.
- **Checkerboard Dither Brush (`D`)**: Instant alternating pixel stippling for retro shading and gradients.
- **Vector-Accurate Primitives**: Bresenham **Line (`L`)**, **Rectangle (`R`)**, and **Circle/Ellipse (`C`)** tools with toggleable Outline/Filled modes and live canvas previews.
- **Smart Fill & Selection**: Flood **Bucket Fill (`G`)**, **Global Color Replacer (`H`)**, **Marquee Select (`M`)**, contiguous or global **Magic Wand (`W`)**, and **Move/Floating Paste (`V`)**.
- **Live Symmetry & Guides**: Real-time **Horizontal (`X`)**, **Vertical (`Y`)**, **4-Way Quad**, and **Diagonal** mirroring, paired with customizable grid lines and center crosshairs.
- **3×3 Seamless Tile Preview (`T`)**: Live tiling mode to design and test seamless game textures and patterns without edge seams.

### Pro Color & Harmony Studio

- **Interactive HSV Picker**: Dedicated Saturation/Value square, Hue strip, Hex input, and Alpha transparency slider.
- **5-Step Dynamic Shading Ramp**: Automatically generates hue-shifted shadow-to-highlight swatches based on your active color.
- **Color Harmony Generator**: Real-time Complementary, Analogous, Triadic, and Split-Complementary palettes.
- **Curated & Extracted Palettes**: Built-in presets (_Vibrant Studio, Endesga 32, PICO-8, Soft Pastel, GameBoy DMG, Cyberpunk Neon, Monochrome_) plus 1-click palette extraction from your active canvas.

### Multi-Layer Stack & Pixel Effects

- **Layer Management**: Add, duplicate, reorder, lock, toggle visibility, merge down, flatten, and adjust per-layer opacity.
- **Canvas Blend Modes**: Supports `Normal`, `Multiply`, `Screen`, `Overlay`, and `Add (Glow)`.
- **1-Click Layer Effects**:
  - **Auto-Outline**: Wraps opaque pixels in a 1px border using your active color.
  - **Drop Shadow**: Adds an offset pixel shadow directly onto the layer.
  - **Color Adjustments**: Grayscale, Invert Colors, and live Hue/Saturation/Lightness sliders.
- **Quick Layer Transforms**: Flip Horizontal/Vertical, Rotate 90° CW/CCW, and 1px toroidal wrap-shifting (`← ↑ ↓ →`).

### Frame-by-Frame Animation Timeline

- **Interactive Filmstrip**: Add, duplicate, reorder, and delete frames with live thumbnail previews.
- **Playback Engine**: Adjustable `1–24 FPS` playback with Loop toggle (`Enter` to play/pause).
- **Dual-Tint Onion Skinning**: Displays the previous frame in translucent red and the next frame in translucent cyan for smooth motion arcs.

### Image Tracing & Auto-Pixelization

- Import any `PNG`, `JPG`, `WebP`, or `SVG` image with automatic 1:1 center-cropping.
- Either **convert directly to grid cells** or use it as an adjustable-opacity **tracing overlay**.

### 12-Format Export Studio

Export your 1:1 artwork with optional transparent-edge trimming, cell padding, gridline overlays, and customizable cast drop shadows:

1. **SVG** (Run-length optimized crisp rectangles, rounded cells, circular dots, or blueprint outlines)
2. **PNG** (Native resolution or scaled up to `2048×2048`)
3. **WebP** & **JPEG**
4. **Favicon `.ICO`** (Binary 32×32 icon encoder)
5. **Animated `.GIF`** (Built-in client-side LZW encoder respecting timeline FPS)
6. **Sprite Sheet `.PNG` + `.JSON` Metadata** (Horizontal strip or square atlas)
7. **React `.JSX` Component**
8. **CSS `box-shadow` Pixel Art**
9. **HTML/CSS Grid Markup**
10. **Base64 Data URI**
11. **Project `.JSON`** (Full multi-layer, multi-frame save/load state)

---

## Getting Started

Because **PixGrid Studio** is engineered as a self-contained single-file web application, no build step or package installation is required:

1. Clone or download this repository:

```bash
git clone https://github.com/your-username/pixgrid-studio.git
```

2. Open `index.html` directly in any modern web browser (Chrome, Firefox, Edge, Safari).

_(Note: An active internet connection is only used to load Tailwind CSS and Google Fonts via CDN.)_

---

## Keyboard Shortcuts

| Action                    | Shortcut              | Action                     | Shortcut             |
| ------------------------- | --------------------- | -------------------------- | -------------------- |
| **Brush (Pixel-Perfect)** | `B`                   | **Marquee Select**         | `M`                  |
| **Shading Brush**         | `S`                   | **Magic Wand**             | `W`                  |
| **Dither Brush**          | `D`                   | **Move Selection / Layer** | `V`                  |
| **Eraser**                | `E` / `Right-Click`   | **Swap Primary/Secondary** | `X`                  |
| **Bucket Fill**           | `G`                   | **3×3 Seamless Tile Mode** | `T`                  |
| **Global Color Replacer** | `H`                   | **Pan Viewport**           | `Space` + `Drag`     |
| **Eyedropper**            | `I` / `Alt` + `Click` | **Zoom Viewport**          | `Mouse Wheel`        |
| **Line / Rect / Circle**  | `L` / `R` / `C`       | **Undo / Redo**            | `Ctrl+Z` / `Ctrl+Y`  |
| **Play / Pause Timeline** | `Enter`               | **Copy / Cut / Paste**     | `Ctrl+C` / `X` / `V` |
| **Toggle Side Docks**     | `[` / `]`             | **Shortcuts Cheat Sheet**  | `?`                  |

---

## License

This project is open-source and available under the [MIT License](LICENSE).
