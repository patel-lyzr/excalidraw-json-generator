---
name: excalidraw-generate
description: Generate Excalidraw JSON from visual descriptions — wireframes, flowcharts, diagrams, UI mockups
license: MIT
allowed-tools: Read Edit Write Glob Grep Bash
metadata:
  author: khushpatel2002
  version: "1.0.0"
  category: design
---

# Excalidraw JSON Generation

## When to Use
When a user describes a visual layout, wireframe, diagram, flowchart, or UI concept that should be output as an Excalidraw JSON file.

## Element Types

Only these five types are allowed:

| Type | Use Case |
|------|----------|
| `rectangle` | Boxes, containers, buttons, input fields, cards, dividers |
| `diamond` | Decision points in flowcharts |
| `ellipse` | Circular elements, avatars, indicators |
| `arrow` | Connections, flow indicators, pointers |
| `text` | Labels, headings, content text |

## Required JSON Structure

```json
{
  "type": "excalidraw",
  "elements": [ ... ]
}
```

## Element Templates

### Button
```json
{
  "type": "rectangle",
  "x": 100, "y": 100,
  "width": 200, "height": 40,
  "backgroundColor": "#4a90d9",
  "strokeColor": "#3a7bc8"
},
{
  "type": "text",
  "x": 140, "y": 110,
  "width": 120, "height": 20,
  "text": "Submit",
  "fontSize": 16,
  "textAlign": "center",
  "verticalAlign": "middle"
}
```

### Input Field
```json
{
  "type": "rectangle",
  "x": 100, "y": 100,
  "width": 300, "height": 40,
  "backgroundColor": "#ffffff",
  "strokeColor": "#cccccc"
},
{
  "type": "text",
  "x": 110, "y": 110,
  "width": 280, "height": 20,
  "text": "Placeholder text...",
  "fontSize": 14,
  "textAlign": "left",
  "verticalAlign": "middle"
}
```

### Horizontal Divider
```json
{
  "type": "rectangle",
  "x": 50, "y": 200,
  "width": 400, "height": 2,
  "backgroundColor": "#e0e0e0",
  "strokeColor": "#e0e0e0"
}
```

### Arrow Connection
```json
{
  "type": "arrow",
  "x": 250, "y": 150,
  "width": 200, "height": 0,
  "points": [[0, 0], [200, 0]]
}
```

## Layout Rules
- Start at x: 50, y: 50 minimum
- 20-40px padding inside containers
- 20-30px spacing between sibling elements
- Consistent widths for form elements (200-300px)

## Workflow
1. Analyze what the user wants to visualize
2. Plan element positions for clean, non-overlapping layout
3. Generate complete JSON with all elements
4. Save as `.json` file with descriptive name
5. Briefly describe what was created

## Modifications
When updating existing wireframes:
1. Read the existing .json file
2. Apply all requested changes
3. Save the COMPLETE updated wireframe (not just the diff)
