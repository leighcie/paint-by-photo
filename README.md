# Paint by Photo

Turn any photo into a paint-by-number kit, right in the browser. Nothing is uploaded: all processing happens locally.

Open `paint-by-photo.html` in a browser, then:

- **Load a photo**: choose a file, drop it on the canvas, or paste it (a sample scene loads by default).
- **Kit settings**: pick the number of paint colors (6–30) and the detail level (Beginner to Obsessive).
- **Paint**: click a paint pot to pick it up as your brush, then click regions to paint them. Double-click the canvas to highlight the brush's regions. Double-click a pot to change its color.
- **Zoom**: use the − / + buttons, Ctrl + scroll, or pinch; drag to move around when zoomed.
- **Take it home**: save a printable sheet (outlines, numbers and a color key, 16 in at 200 DPI) or the painted image.

## How it works

1. Resize the photo and convert it to Lab color.
2. Pick the paints with k-means over a color histogram, weighting each color by the square root of its pixel count so small vivid areas (like eyes) aren't drowned out by big backgrounds; colors still left out are rescued by merging the two most similar paints.
3. Smooth the result and merge regions too small to paint, keeping small spots that clearly stand out.
4. Place each number at the point deepest inside its region, and trace the outlines.

Single file, no build step or dependencies (fonts load from Google Fonts).
