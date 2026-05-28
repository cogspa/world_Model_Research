# World Model Ecosystem: Weight & OpenUSD Alignment

An interactive Euler-style ecosystem map illustrating the relationships, maturity weights, and OpenUSD alignment of key domains in world model AI, graphics, simulation, and digital twins.

![Ecosystem UI Mockup](https://raw.githubusercontent.com/cogspa/world_Model_Research/main/screenshot_placeholder.png) *(Note: Replace placeholder with active dashboard image)*

## Features

- **Euler-style Interactive Mapping:** A fluid, screen-blending D3.js SVG visualization with zoom, panning, and automatic resetting.
- **Premium Glassmorphic Aesthetics:** Designed with custom radial ambient backlighting, beautiful linear text gradients, sleek glowing color swatches, and high-readability typography (`Plus Jakarta Sans` for headers and `Inter` for data content).
- **Draggable Control Windows:** Complete workspace organization. Drag the **Score guide**, **Domain Details**, and **How to read the map** panels anywhere across the screen, constrained to the viewport limits.
- **Dynamic Collapsible Panels:** Minimize side windows into sleek header bars to reduce clutter. Expand them with a clean CSS-grid height transition.
- **Context-Aware Dynamic Details:** Selecting any circle or overlap region automatically updates and expands the details panel, styling links as premium blue buttons.

## Technology Stack

- **Core Structure:** HTML5 Semantic Markup
- **Styling:** Custom CSS Custom Properties (Variables), modern flexbox/grid layout, and Backdrop Filter glassmorphism.
- **Data & Animation:** D3.js v7 with interactive SVG transitions and Zoom behaviors.

## Running Locally

To run the application locally, you can use any static file server:

```bash
# Using Python
python3 -m http.server 5176

# Using Node.js (npx)
npx serve -l 5176
```

Open your browser and navigate to `http://localhost:5176`.
