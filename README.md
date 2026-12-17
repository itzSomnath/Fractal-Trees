# Fractal Trees – Recursive Branching

An interactive recursive fractal tree: drag the slider to change the branch angle.

**Live demo:** https://itzsomnath.github.io/Fractal-Trees/

## Overview

A tree drawn by one recursive function. Each branch splits into two smaller branches, turned left and right by the same angle, until the branches are tiny.

## Features

- Recursive `branch()` function
- Live slider for the branching angle (0 to 2π)
- Asymmetric branch lengths (78% and 56%) for a natural look

## How it works

`branch(len)` draws a line, moves to its end and, while `len > 4`, calls itself twice inside `push()`/`pop()`: once rotated by `+angle` and once by `−angle`.

## Controls

Drag the slider under the canvas to change the angle.

## Built with

- JavaScript
- [p5.js](https://p5js.org/)
- HTML
- CSS

## Run it locally

1. Clone or download this repository.
2. Open `index.html` in a modern browser.

Or serve the folder, then open http://localhost:8000:

```bash
python3 -m http.server 8000
```

## Project structure

```text
Fractal-Trees/
├── index.html
├── style.css
├── sketch.js
└── README.md
```

## Credits

- Based on Coding Challenge #14 “Fractal Trees – Recursive” by Daniel Shiffman — The Coding Train.

## Author

**Somnath Low**

- Portfolio: https://somnathlow.vercel.app
- GitHub: [@itzSomnath](https://github.com/itzSomnath)
