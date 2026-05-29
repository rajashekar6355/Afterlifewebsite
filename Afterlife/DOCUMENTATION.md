# Afterlife Ecosystem: Interactive Web Visualization
## Master Technical & AI Integration Manual

This document is a comprehensive technical guide for the **Afterlife Ecosystem** codebase. It outlines the system architecture, file dependencies, vector mathematics, dynamic animations, styling sheets, state transitions, and step-by-step modification recipes. It is written to ensure any future developer or AI coding assistant can understand, maintain, and upgrade the codebase.

---

## 🗺️ System Architecture & Data Flow

The codebase runs as a pure static web application in the browser. It does not require Node.js build processes, compilers, or bundlers. 

### Core Workflow Diagram

```mermaid
graph TD
    index.html --> |1. Loads Style System| style.css
    index.html --> |2. Loads Configuration Data| ecosystem-data.js
    index.html --> |3. Loads Rendering Engine| ecosystem.js
    index.html --> |4. Loads Parallax Stars Engine| stars.js

    subgraph State Initialization
        ecosystem-data.js --> |Declares Global Config| window.ecosystemData
        ecosystem-data.js --> |Declares SVG Icon Cache| window.icons
    end

    subgraph Vector Rendering Pipeline
        ecosystem.js --> |Reads Config & Metrics| window.ecosystemData
        ecosystem.js --> |Injects Path Outlines| window.icons
        ecosystem.js --> |Constructs Defs, Gradients & Filters| SVGDefs[SVG defs]
        ecosystem.js --> |Calculates Node Vectors| SVGElements[SVG Groups & Lines]
        SVGDefs --> |Applies Neon Glow Filters| SVGElements
        SVGElements --> |Mounts into DOM container| index.html
    end

    subgraph Background Space Simulation
        stars.js --> |Creates Twinkling Stars & Drift Layers| ParallaxLayers[stars-layer-1, 2, 3]
        stars.js --> |Spawns Astronaut & Satellite Observers| Observers[Drifting Assets]
        ParallaxLayers --> |Mounts into viewport wrapper| index.html
        Observers --> |Mounts into viewport wrapper| index.html
    end
```

### Global Scope Registry
Variables in this codebase are declared in the global scope to ensure cross-file communication:
*   `window.ecosystemData`: Declarative data configuration object for the center node and satellite nodes.
*   `window.icons`: SVG path markup cache used to draw icon shapes inside nodes.
*   `window.EcosystemDiagram`: JavaScript class controller instance that handles layout and animations.

---

## 📂 File Registry & Paint Ordering

### 1. Viewport Structure (`index.html`)
The main viewport structure is defined in [index.html](file:///home/rajashekar/Desktop/Afterlifewebsite/Afterlife/index.html). It contains:
*   **Nebula Gradients**: Static radial backgrounds mapped in `.nebula`.
*   **Cosmic Glow**: A pulsing central radial glow overlay mapped in `.cosmic-glow`.
*   **HUD Corner telemetry**: Coordinate elements like `SYS.LOC // SECTOR-07` and `SYS.GRID // 45.92.11.88`.
*   **Navbar**: The top-level branding bar.
*   **Mount Container**: `<svg id="ecosystem-svg" class="ecosystem-svg">` where vectors are injected.

### 2. Painting Stacking Z-Order
SVG does not use the CSS `z-index` property for vector shapes; instead, stacking order is determined by the element order in the DOM. Elements painted later are placed *on top* of earlier ones. To prevent lines from drawing over text labels or the center Gargantua disk blocking connection paths, elements are appended to `#ecosystem-svg` in the following sequence:

```
[Backmost Layer]
  ├── <defs> (Gradients & Filters)
  ├── <line class="connection-line connection-*"> (Center-to-satellite paths)
  ├── <circle class="dot-*"> (Flashing midpoint connection markers)
  ├── <line class="constellation-line"> (Hexagonal outer boundary segments)
  ├── <line class="rhombus-connector"> (Transparent side diamond connectors)
  ├── <g id="center-node-group"> (Black Hole Gargantua components)
  │     ├── Accretion Disk Ellipse (pulse animated)
  │     ├── Einstein Lensing Ring (rotate animated)
  │     └── Event Horizon Circle
  ├── <g id="center-text-group"> (Center logo path, main label, and sub-label)
  ├── <g class="node-group"> (Satellite groups, parsed in random order)
  │     ├── Outer Glow tracker circle
  │     ├── Node background circle
  │     ├── SVG Icon group
  │     ├── Main Label text
  │     ├── Sub-Label text
  │     ├── Description text group
  │     └── Connector anchor dot
  └── [Frontmost Layer - Sonar ripples & interactive overlays]
```

---

## 📊 2. Codebase Data Schema (`ecosystem-data.js`)

The visualization data is declared in [ecosystem-data.js](file:///home/rajashekar/Desktop/Afterlifewebsite/Afterlife/ecosystem-data.js) and maps to the following schema:

| Config Key | Data Type | Default / Example Value | Description |
| :--- | :--- | :--- | :--- |
| `center.id` | `String` | `'afterlife'` | Selector ID assigned to the center node group. |
| `center.label` | `String` | `'AFTERLIFE'` | Main title text rendered inside the central event horizon. |
| `center.sublabel` | `String` | `'BUILDING WHAT\'S NEXT'` | Subtitle text rendered underneath the center logo. |
| `center.color` | `String (Hex)` | `'#6478ff'` | Accent color used for the center branding element. |
| `center.glowColor`| `String (rgba)`| `'rgba(100,120,255,0.5)'` | Color scheme applied to central drop-shadow filter layers. |
| `center.radius` | `Number` | `88` | Base sizing radius of the center node interior. |
| `nodes` | `Array` | `[NodeObject, ...]` | List of satellite configurations (detailed below). |
| `config.orbitRadius`| `Number`| `350` | Default orbital radius if `customRadius` is omitted. |
| `config.nodeRadius` | `Number` | `55` | Default satellite radius if `customNodeRadius` is omitted. |
| `config.centerRadius`| `Number`| `105` | Absolute radius of the event horizon circle. |
| `config.animationDuration`| `Number`| `2000` | Fallback transition speed constraint. |
| `config.hoverScale` | `Number` | `1.1` | Maximum scale ratio when hovered. |

### Satellite Node Schema
```typescript
interface SatelliteNode {
    id: string;               // Unique selector ID (e.g. 'scanme')
    label: string;            // Main node title text (All Caps)
    sublabel: string;         // Small description subtitle
    angle: number;            // Placement angle in degrees (0 = 12 o'clock, 180 = 6 o'clock)
    color: string;            // Primary hex code for lines, borders, and icon fills
    glowColor: string;        // rgba glow color for neon drop-shadows and interactive sonar waves
    description: string[];    // Array of strings, each rendering as a new line of text
    icon: string;             // Key of the icon defined inside window.icons
    customRadius: number;     // Pixel distance from SVG center (e.g., 375)
    customNodeRadius: number; // Node diameter constraint (e.g., 80)
}
```

---

## 🎨 3. Styling Design System & Class Registry (`style.css`)

Visual elements are styled via CSS custom properties and classes in [style.css](file:///home/rajashekar/Desktop/Afterlifewebsite/Afterlife/style.css).

### CSS Class Reference Directory
The following classes are utilized by the layout engine and runtime scripts:

| Selector Name | Assigned To | Managed By | Purpose & Visual Styles Applied |
| :--- | :--- | :--- | :--- |
| `.nebula` | `div` wrapper | HTML | Render radial background glow overlays at screen quadrants. |
| `.cosmic-glow` | `div` wrapper | HTML | A pulsing radial gradient background behind the center hub. |
| `.telemetry-hud` | `div` labels | HTML | Position corner brackets and monospaced terminal readings. |
| `.connection-line`| SVG `<line>` | JS | Baseline styles for all vector lines. Sets transition times. |
| `.constellation-line`| SVG `<line>` | JS | Outer hexagon boundary connections. Sets neon glow filter. |
| `.rhombus-connector`| SVG `<line>` | JS | Subtle diamond borders. Thinned (`0.9px`), low opacity (`0.22`), no glow. |
| `.node-group` | SVG `<g>` group | JS | Container for a satellite node. Scales up on user hover. |
| `.spawn-active` | SVG `<g>` group | JS | Spawn animation trigger. Triggers a keyframe scale bounce. |
| `.ready` | SVG `<g>` group | JS | Applied after intro animation. Activates hover state listeners. |
| `.landing-ripple` | SVG `<circle>` | JS | Temporary ripple added on node land. Animates, then self-destructs. |
| `.hover-sonar` | SVG `<circle>` | JS | Interactive pulse ring appended to a node on user hover. |
| `.ejection-particle`| SVG `<circle>` | JS | Telemetry particle that shoots from the center, leading connection lines. |

---

## ⚙️ 4. Javascript Engine Logic & Method Breakdown

The dynamic rendering and lifecycle pipeline is controlled by `EcosystemDiagram` inside [ecosystem.js](file:///home/rajashekar/Desktop/Afterlifewebsite/Afterlife/ecosystem.js).

### `EcosystemDiagram` Class API Reference

#### `constructor()`
*   **Properties Declared**:
    *   `this.svg`: Pointer to the container element `#ecosystem-svg`.
    *   `this.hoveredNode`: `String` holding the active node ID, or `null`.
    *   `this.scale`: `Number` representing the resizing multiplier.
    *   `this.mounted`: `Boolean` tracking if the intro animation has started.
*   **Invokes**: `this.init()`

#### `setupDimensions()`
*   **Logic**: 
    1. Reads container `clientWidth` and `clientHeight`.
    2. Calculates a viewport-locked scale multiplier to fit the diagram:
       $$\text{scale} = \min\left(1, \frac{\text{width}}{1300}, \frac{\text{height}}{850}\right)$$
    3. Multiplies default layout parameters by `this.scale`.
    4. Sets the `width`, `height`, and `viewBox` coordinates on the SVG element.

#### `createGlowFilter(id, stdDeviation)`
*   **Logic**: Injects a custom multi-level blur filter to simulate physical light dispersion.
    *   *feGaussianBlur 1 (stdDeviation * 0.65)*: Renders a dense, high-intensity core glow.
    *   *feGaussianBlur 2 (stdDeviation * 1.85)*: Renders a wider, soft ambient light dispersion.
    *   *feMerge*: Combines the source graphic, two instances of the core blur, and one instance of the wide blur.
    *   *filterUnits="userSpaceOnUse"*: Solves the zero-width bounding box clipping bug on horizontal and vertical lines.

#### `getNodePosition(angle, radius, centerX, centerY)`
*   **Logic**: Calculates coordinates using polar coordinate conversion. Subtracts `90` degrees to offset vector rotation, ensuring `0` degrees points straight up:
    $$\theta = \text{angle} - 90$$
    $$x = \text{centerX} + \text{radius} \cdot \cos\left(\frac{\theta \cdot \pi}{180}\right)$$
    $$y = \text{centerY} + \text{radius} \cdot \sin\left(\frac{\theta \cdot \pi}{180}\right)$$

#### `createConnectionLine(cx, cy, x2, y2, node)`
*   **Logic**: Appends a line from the center to a node.
    *   To prevent zero-width line clipping, if a line is vertical or horizontal, target coordinates are shifted by `0.01px`:
        ```javascript
        const targetX = Math.abs(x2 - cx) < 0.01 ? x2 + 0.01 : x2;
        const targetY = Math.abs(y2 - cy) < 0.01 ? y2 + 0.01 : y2;
        ```
    *   Sets `strokeDasharray` and `strokeDashoffset` equal to the line's length to hide it initially for the self-drawing animation.

#### `createConstellationLine(node1, node2, strokeColor)`
*   **Logic**: Connects adjacent satellite nodes. Randomly swaps `node1` and `node2` coordinates to randomize the self-drawing direction (clockwise vs. anticlockwise):
    ```javascript
    const swap = Math.random() > 0.5;
    const n1 = swap ? node2 : node1;
    const n2 = swap ? node1 : node2;
    ```

#### `createRhombusConnector(node1, node2, color)`
*   **Logic**: Renders side diamond configurations. Finds the midpoints between adjacent nodes, calculates perpendicular vectors, and projects outer and inner vertices:
    $$\mathbf{v}_{\text{perp}} = \left(-\frac{dy}{\text{dist}}, \frac{dx}{\text{dist}}\right) \cdot \text{rhombusWidth}$$
    $$\mathbf{p}_{\text{outer}} = \mathbf{p}_{\text{mid}} + \mathbf{v}_{\text{perp}}$$
    $$\mathbf{p}_{\text{inner}} = \mathbf{p}_{\text{mid}} - \mathbf{v}_{\text{perp}}$$
    Draws four separate lines connecting the nodes to these vertices. Drawing direction is randomized for each line.

#### `startAnimations()`
*   **Logic**: Manages the staggered animation timeline.
    *   Shuffles the order of satellite births randomly:
        ```javascript
        for (let i = nodeGroupsArray.length - 1; i > 0; i--) {
            const j = Math.floor(Math.random() * (i + 1));
            [nodeGroupsArray[i], nodeGroupsArray[j]] = [nodeGroupsArray[j], nodeGroupsArray[i]];
        }
        ```
    *   During ejections, particle elements shoot from the center while connection lines self-draw by transitioning `stroke-dashoffset` to `0`.
    *   Once ejections finish, constellation lines are shuffled and draw randomly.

---

## ⏳ 5. State Machine: DOM Lifecycle Transitions

The application transitions through several states as the page loads and the user interacts with the UI:

```
[Page Load] ──> State: "Typewriter Booting"
                    ├── Logo scales up (opacity: 0 -> 0.95)
                    └── Center text scramble-decodes (0.0s - 3.5s)
                          │
                          └──> State: "Center Horizon Active"
                                   ├── Central black hole scales up
                                   └── Reticles rotate (3.5s - 5.2s)
                                         │
                                         └──> State: "Staggered Ejection"
                                                  ├── Particles shoot outward
                                                  └── Connection lines self-draw (5.2s - 8.7s)
                                                        │
                                                        └──> State: "Satellite Spawning"
                                                                 ├── Landing ripples trigger
                                                                 └── Nodes bounce in (8.7s - 9.0s)
                                                                       │
                                                                       └──> State: "Network Draw"
                                                                                └── Shuffled constellation lines draw randomly (9.0s - 9.5s)
                                                                                      │
                                                                                      └──> State: "Ecosystem Ready"
                                                                                               └── Event listeners activate hover scaling and sonar waves
```

---

## 🛠️ Developer Checklist: Common Modifications

### Recipe 1: Adding a New Satellite Node
1.  Open [ecosystem-data.js](file:///home/rajashekar/Desktop/Afterlifewebsite/Afterlife/ecosystem-data.js).
2.  If the node uses a custom icon, add its SVG path markup to the `icons` object at the bottom of the file.
3.  Add the new node configuration to the `nodes` array:
    ```javascript
    {
        id: 'quantum',
        label: 'QUANTUM',
        sublabel: 'COMPUTING',
        angle: 90, // Position on the outer orbit ring
        color: '#a78bfa',
        glowColor: 'rgba(167, 139, 250, 0.35)',
        description: ['Supercomputing Solutions', 'Cryptographic Security'],
        icon: 'cube', // Key referencing icons.cube
        customRadius: 360,
        customNodeRadius: 76
    }
    ```
4.  Open [ecosystem.js](file:///home/rajashekar/Desktop/Afterlifewebsite/Afterlife/ecosystem.js) and locate the constellation network section inside `renderDiagram()`. Connect your new node to its neighbors to include it in the outer Ring animation:
    ```javascript
    const quantum = nodePositions.find(n => n.id === 'quantum');
    if (quantum && workoaches) this.createConstellationLine(workoaches, quantum, 'rgba(167, 139, 250, 0.45)');
    ```

### Recipe 2: Adjusting Animation Timings
*   **To change typewriter scramble speed**: In `createCenterContent()`, edit `scrambleText(element, text, duration, delay)`. The 3rd parameter is duration, the 4th is the delay.
*   **To speed up/slow down node ejections**: In `startAnimations()`, locate:
    ```javascript
    }, 5200 + i * 450);
    ```
    *   Change `5200` to adjust the delay before ejections start.
    *   Change `450` to adjust the stagger speed between successive node launches.
*   **To change particle speed**: Update the `transition` values for both the particle's transform and the line's stroke-dashoffset (currently set to `1.3s`).

### Recipe 3: Editing Background Parallax Drift
*   Open [style.css](file:///home/rajashekar/Desktop/Afterlifewebsite/Afterlife/style.css).
*   Locate keyframe animations: `@keyframes drift-bg`, `@keyframes drift-mid`, and `@keyframes drift-fg`.
*   Increase or decrease the `translate()` values (e.g. `translate(-120px, -90px)`) to expand/contract the drift range.
*   Locate `.stars-layer-1`, `.stars-layer-2`, and `.stars-layer-3` animations. Edit the duration parameter (e.g. `180s`, `120s`, `70s`) to speed up or slow down the parallax movement.

---

## 🔍 Critical Vector Graphic Gotchas & Fixes

### 1. Zero-Dimension Bounding Box Filter Bug (Invisible Lines)
*   **Symptom**: Vertical or horizontal lines with glow filters applied disappear on Safari, Chrome, or Firefox.
*   **Cause**: SVG elements with equal coordinates (`x1 === x2` or `y1 === y2`) have a width/height of `0px`. Filters using `filterUnits="objectBoundingBox"` scale their processing region relative to this bounding box, creating a `0px` filter area that renders the line invisible.
*   **Mitigation**:
    1.  Ensure all filters are set to `filterUnits="userSpaceOnUse"`.
    2.  Add a tiny coordinate shift to straight lines in JavaScript:
        ```javascript
        const targetX = Math.abs(x2 - cx) < 0.01 ? x2 + 0.01 : x2;
        ```

### 2. Angular Coordinate Offsets
*   **Symptom**: A node with `angle: 0` renders on the right side of the screen instead of the top.
*   **Cause**: Vector math maps `0` degrees to the positive X-axis (right side).
*   **Mitigation**: Always offset angles by `-90` degrees (or `-Math.PI / 2` radians) inside position functions to rotate the coordinates so `0` is positioned at top-center.

### 3. Scaling & Viewport Clipping on Screen Resize
*   **Symptom**: Nodes are clipped at the edges of the SVG canvas when the browser window is resized.
*   **Cause**: SVG sizing and scale multipliers are static if computed only once on load.
*   **Mitigation**: Keep the window resize listener inside `setupEventListeners()` active. It must run `setupDimensions()`, clear elements with `innerHTML = ''`, and redraw `renderDiagram()` to scale the entire vector constellation proportionally based on the new dimensions.



