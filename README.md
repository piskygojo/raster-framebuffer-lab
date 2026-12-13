# Raster Drawing and Frame-Buffer Visualiser

Computer Graphics Practical Assessment, Question 01 (15 marks). Option A: JavaScript with WebGL.

An interactive pixel-grid lab that draws points, lines, circles, rectangles and polygons using DDA, Bresenham and the midpoint circle algorithm. It shows a step-by-step calculation table, compares accuracy and speed, and calculates frame-buffer memory.

Live demo: https://piskygojo.github.io/raster-framebuffer-lab/

## Language and versions
- JavaScript (ES2018+), HTML5, CSS (Tailwind utility styles, already inlined in the file)
- WebGL2 with GLSL ES 3.00 shaders for drawing the pixels
- Tested on current Chrome and Edge. No installation, no npm packages, no internet needed.

## How to run
1. Download this repository (Code, then Download ZIP) and unzip it.
2. Double-click `index.html`. It opens in Chrome, Edge or Firefox.
3. Optional: in VS Code, right-click `index.html` and choose Open with Live Server.
4. If the grid is blank, press F12 and read the Console. WebGL2 must be enabled in the browser.

## How to use
1. Left panel: choose a tool (Point, DDA Line, Bresenham Line, Compare Lines, Midpoint Circle, Rectangle, Polygon).
2. Type coordinates, or click the grid to set the start and end points.
3. Press Plot Instant, or Clear Buffer to start again.
4. Test cases: buttons T1 to T5 at the top load and draw a preset.
5. Slow motion: Reset, then Next or Play. One pixel appears per step and the trace table highlights its row.
6. Right panel: Step-by-Step Math, Frame-Buffer and VRAM, Algorithm Analysis.
7. Hover over a pixel to see its coordinates, colour and VRAM offset.

## Test cases
| Test | Case | Input |
|---|---|---|
| T1 | Shallow positive slope | (2,3) to (18,10), Bresenham |
| T2 | Steep positive slope | (4,2) to (11,22), Bresenham |
| T3 | Negative slope, DDA vs Bresenham | (3,20) to (21,6), Compare |
| T4 | Horizontal line | (3,12) to (22,12), DDA |
| T5 | Midpoint circle | centre (16,16), r = 9 |

## Algorithms and equations
- DDA: steps = max(|dx|,|dy|); x_inc = dx/steps; y_inc = dy/steps; plot (round(x), round(y)).
- Bresenham: shallow lines p0 = 2dy - dx; steep lines swap the roles of x and y. If p < 0 then p = p + 2dy, else y changes by 1 and p = p + 2dy - 2dx. Integer arithmetic only.
- Midpoint circle: start (0,r), p0 = 1 - r. If p < 0 then p = p + 2x + 1, else y decreases by 1 and p = p + 2x + 1 - 2y. Each point is mirrored 8 ways.
- Rounding: DDA uses Math.round (halves round up). Bresenham needs no rounding because the decision parameter p chooses the next pixel.
- Accuracy: perpendicular distance |dy(x - x1) - dx(y - y1)| / sqrt(dx^2 + dy^2) for lines; |sqrt((x - cx)^2 + (y - cy)^2) - r| for circles.

## Frame buffer and memory
Memory (bytes) = Width x Height x Bits per pixel / 8

Example: 1920 x 1080 x 24 / 8 = 6,220,800 bytes (about 5.93 MiB). Double buffering doubles this.
VRAM offset of a pixel = ((H - 1 - y) x width + x) x bytes per pixel.

## How WebGL is used
The pixel grid is drawn by WebGL2. Each pixel is two triangles in a vertex buffer, drawn with one draw call per frame. A pixel where DDA and Bresenham agree is split into two coloured triangles. Grid lines, axis labels and the ideal-line overlay are drawn on a 2D canvas layered on top. If WebGL2 is unavailable the app falls back to 2D drawing.

## Limitations
- DDA uses floating point, so rare rounding ties can differ from Bresenham.
- The grid is limited to the sizes in the Grid Resolution menu.
- Timing (microseconds per call) uses performance.now() averaged over 3000 runs and varies between machines.
- Lines are one pixel wide with no anti-aliasing.

## Third-party assets
Tailwind CSS utility styles (inlined). Fonts fall back to system fonts. No other libraries. MDN WebGL tutorial used as a reference.

## Contributors
| Member | Role | Contribution |
|---|---|---|
| | Coordinator | |
| | DDA | |
| | Bresenham | |
| | Midpoint circle | |
| | WebGL rendering | |
| | Frame buffer and memory | |
| | Testing | |
| | Documentation | |
| | Presentation | |
| | Interface | |
