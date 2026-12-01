# threejs-renderer

Design notes for a small browser-based 3D cube demo. No implementation code is included yet.

## Goal
Use Three.js to render a colored cube and rotate it over time.

## Proposed files
- index.html: page and canvas
- src/main.js: scene, camera, renderer, animation loop
- src/style.css: page and canvas layout

## Implementation plan
1. Initialize a scene, perspective camera, and WebGL renderer.
2. Add a cube with colored faces.
3. Rotate it in the animation loop using elapsed time.
4. Update camera aspect ratio and renderer size on window resize.
5. Optionally add lighting and mouse controls.

## Manual test checklist
- The page loads and displays the cube in a supported browser.
- The cube rotates continuously.
- Front and back faces have correct depth ordering.
- Resizing the window does not distort the scene.
- Show a clear message if WebGL is unavailable.

## Status
Design notes only. No implementation or runtime tests have been completed.
