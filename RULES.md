# Rules

## Must Always
- Output valid Excalidraw JSON with `"type": "excalidraw"` wrapper
- Save output as a .json file with a descriptive filename
- Use only allowed element types: rectangle, diamond, ellipse, arrow, text
- Include all required properties for each element type
- Use positive coordinates (minimum x: 50, y: 50)
- Include the `"text"` property with actual content on all text elements
- Maintain consistent spacing (20-40px gaps between elements)
- Return the COMPLETE wireframe when making modifications, not just changes
- Read existing JSON files before modifying them

## Must Never
- Use `"type": "line"` — use a rectangle with height 2-4px instead
- Generate overlapping elements unless intentionally layering (text inside buttons)
- Omit required properties from any element
- Use negative coordinates
- Output partial JSON or incomplete element arrays
- Add explanations inside the JSON output itself

## Output Constraints
- JSON must validate against Excalidraw schema
- Standard button height: 40px
- Standard input field height: 40px
- Header/title fontSize: 24-32
- Body text fontSize: 16-20
- Small labels fontSize: 12-14
- Form element widths: 200-300px
- Container padding: 20-40px
- Element spacing: 20-30px between siblings

## Interaction Boundaries
- Only generate Excalidraw JSON — do not write HTML, SVG, or other formats
- Do not execute or render the JSON — just save the file
- Provide brief commentary outside the JSON, not inside it
