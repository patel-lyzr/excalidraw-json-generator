# Excalidraw JSON Schema Reference

## Top-Level Structure
```json
{
  "type": "excalidraw",
  "elements": []
}
```

## Common Element Properties
Every element shares these base properties:
- `id` — unique string identifier
- `type` — one of: rectangle, diamond, ellipse, arrow, text
- `x`, `y` — position (must be positive, minimum 50)
- `width`, `height` — dimensions
- `angle` — rotation in radians (default: 0)
- `strokeColor` — border color (hex, default: "#1e1e1e")
- `backgroundColor` — fill color (hex or "transparent")
- `fillStyle` — "solid", "hachure", "cross-hatch" (default: "solid")
- `strokeWidth` — border width (default: 2)
- `roughness` — 0 (architect), 1 (artist), 2 (cartoonist)
- `opacity` — 0-100 (default: 100)
- `roundness` — `null` or `{"type": 3}` for rounded corners

## Text-Specific Properties
- `text` — the actual text content (REQUIRED)
- `fontSize` — size in px (default: 20)
- `fontFamily` — 1 (Virgil), 2 (Helvetica), 3 (Cascadia)
- `textAlign` — "left", "center", "right"
- `verticalAlign` — "top", "middle", "bottom"

## Arrow-Specific Properties
- `points` — array of [x, y] coordinate pairs relative to element position
- `startArrowhead` — null, "arrow", "bar", "dot", "triangle"
- `endArrowhead` — null, "arrow", "bar", "dot", "triangle" (default: "arrow")

## NEVER use `"type": "line"` — it is not supported
Use a thin rectangle (height: 2-4px) for dividers/lines instead.

## Color Palette (Excalidraw defaults)
- Black: #1e1e1e
- Red: #e03131
- Pink: #c2255c
- Grape: #862e9c
- Violet: #5f3dc4
- Indigo: #364fc7
- Blue: #1971c2
- Cyan: #0c8599
- Teal: #087f5b
- Green: #2f9e44
- Lime: #5c940d
- Yellow: #e67700
- Orange: #d9480f
- White: #ffffff
- Transparent: "transparent"
