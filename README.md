# red-lily
to create such effect prompt - 
Turn the attached image into an animated ASCII-art effect as a single
self-contained HTML file (embed the image as a base64 data URI, no external
files, no libraries).

Requirements:
1. ASCII effect: draw the whole image with text characters on an HTML canvas.
   Pick each character by the pixel's brightness, using a ramp from light to
   dense (for example " .,:;ilI!+=xX#%&@"). Bright areas get dense characters
   and dark areas get light ones, so the subject is clearly recognizable.
2. Colors: each character takes its color from the original image, so the
   subject keeps its real colors. Keep the brightness natural, with no glow,
   no neon boost and no bold text.
3. Background: pure black. The background must also have the ASCII effect,
   using dim, faint characters that fill the empty area, much dimmer than the
   subject so the subject stands out.
4. Animation: every character stays at a FIXED grid position. No movement,
   swaying or drifting. Only the character itself changes. Re-roll every
   character on a constant timer (setInterval, about 30 changes per second)
   so the speed is always the same. Each character changes only slightly
   around its correct brightness, so the shape stays stable while flickering.
5. Sharpness: make the image look crisp. Apply an unsharp-mask or edge
   boost and a contrast curve before choosing characters, use a dense grid
   (about 170 columns across the screen), and render at device pixel ratio
   for sharp text.
6. Size: fit the image to the full screen height (contain, centered), with
   fairly large letters (cell width about screen width / 170, minimum 6px).
7. Layout: full-screen, responsive, black page background, no UI text, and
   no 3D tilt or parallax.

Optional (only if I ask): a 3D effect where the layers (background, mid
tones, bright areas) are separate canvases at different translateZ depths
and the whole stage tilts toward the cursor with smooth easing.
