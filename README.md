# Etch a Sketch

A browser-based pixel drawing app built with vanilla HTML, CSS, and JavaScript. Sketch on a customizable square grid using a custom color picker or random RGB mode, styled with a retro pixel font.

## Live Demo

Try it out here: [https://kanai-06.github.io/odin-etch_a_sketch/](https://kanai-06.github.io/odin-etch_a_sketch/)

## Features

- **Customizable Grid Size:** Resize the canvas between `1` and `64` boxes per side (defaults to `16 × 16`), with preset suggestions for `16`, `32`, and `64`. Press `Enter` or click **Change size** to apply.
- **Color & Random Modes:** Draw with any color from the built-in color picker (defaults to black), or switch to **Random Mode** to paint each cell a random RGB color.
- **Mouse & Touch Support:** Click and drag with a mouse, or draw directly on touchscreens via pointer events (`touch-action: none`).
- **One-Click Reset:** Clear the entire canvas back to white with the **Reset** button.
- **Responsive Square Canvas:** Automatically scales to fit the viewport using `min(85vh, 85vw)`.

## Project Structure

```text
.
├── index.html   # App layout, controls, and grid presets
├── style.css    # Styling, responsive layout, and Pixelify Sans font
└── script.js    # Grid generation, drawing events, color modes, and reset logic
```

## Getting Started

No build step or dependencies are required.

1. Clone or download this repository.
2. Open `index.html` in any modern web browser.

*(Optional: An internet connection is only needed to load the `Pixelify Sans` Google Font.)*

## Usage

- **Draw:** Click and hold (or touch and drag) inside the bordered canvas.
- **Change Color:** Select a color with the color picker, or click **Color Mode** to switch back from Random Mode.
- **Random Colors:** Click **Random Mode** to assign a random `rgb()` color to each cell as you draw.
- **Resize Grid:** Enter a number from `1` to `64` in the input field and click **Change size** (or press `Enter`).
- **Clear Canvas:** Click **Reset** to wipe all painted cells back to white.

## Tech Stack

- **HTML5** — semantic markup, `<input type="color">`, and `<datalist>` presets
- **CSS3** — Flexbox, `aspect-ratio`, `min()`, and Google Fonts (`Pixelify Sans`)
- **JavaScript (ES6)** — DOM manipulation and mouse/pointer event handling