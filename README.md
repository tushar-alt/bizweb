# BizWeb

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

**Connecting Ideas to Technology** -- A hand-drawn, sketch-styled business website built with Vite. BizWeb showcases a unique aesthetic using paper textures, pencil cursors, doodle canvas animations, and fluid dark/light theme switching.

## Features

- **Hand-Drawn Aesthetic** -- Patrick Hand and Architects Daughter fonts, sketch-style buttons with animated border-drawing effects, and wavy underline decorations
- **Dark / Light Theme Toggle** -- Smooth theme switching with persistence via `localStorage`, including a pencil-styled custom cursor for each mode
- **Interactive Doodle Canvas** -- Floating geometric shapes (circles, triangles, lines) rendered on a full-screen canvas that react to hover events on interactive elements
- **Parallax Background** -- Mouse-driven parallax movement on the paper/asfalt texture backgrounds for a layered depth effect
- **Animated Service Cards** -- Staggered fade-up entrance animations with sketch border-drawing hover effects
- **Contact Form** -- Clean form layout with focus animations and dark-mode support
- **Responsive Design** -- Grid-based service boxes and flexible layouts that adapt to all screen sizes
- **Touch Device Support** -- Automatically spawns doodle animations on mobile/tablet devices

## Project Structure

```
bizweb/
├── index.html              # Main entry point (hero landing page)
├── index-C9PcZq0C.css      # Compiled stylesheet (Vite build output)
├── index-Di2XiDaA.js        # Compiled JavaScript (Vite build output)
└── vite.svg                 # Vite logo asset
```

> **Note:** This repository contains production build output from a Vite project. The minified CSS and JS files are the compiled artifacts.

## Installation

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- A local web server (optional, for CORS-safe font/texture loading)

### Quick Start

1. **Clone the repository**

   ```bash
   git clone https://github.com/tushar-alt/bizweb.git
   cd bizweb
   ```

2. **Serve the files**

   Using Python:
   ```bash
   python -m http.server 8000
   ```

   Using Node.js (npx):
   ```bash
   npx serve .
   ```

   Or simply open `index.html` directly in your browser.

3. **Open in browser**

   Navigate to `http://localhost:8000` (or the port your server uses).

## Usage

- **Landing Page** -- The hero section displays the tagline and a "Get Started" button that navigates to the services page
- **Theme Toggle** -- Click the toggle in the top-right corner to switch between light and dark modes; your preference is saved automatically
- **Hover Interactions** -- Hover over buttons, service cards, or back buttons to trigger doodle canvas animations and sketch border effects
- **Responsive** -- The layout adapts from single-column on mobile to multi-column grids on larger screens

## Pages

| Page | Description |
|------|-------------|
| `index.html` | Hero landing with tagline, CTA button, and doodle canvas |
| `services.html` | Grid of service offerings (Web, App, Software, Design) |
| Service detail pages | Individual pages for each service category |
| `contact.html` | Contact form for inquiries |

## Tech Stack

- **Build Tool:** [Vite](https://vitejs.dev/)
- **Fonts:** [Patrick Hand](https://fonts.google.com/specimen/Patrick+Hand), [Architects Daughter](https://fonts.google.com/specimen/Architects+Daughter) (Google Fonts)
- **Textures:** [Transparent Textures](https://www.transparenttextures.com/) (paper-fibers, asfalt-light)
- **Rendering:** HTML5 Canvas API for doodle animations
- **Styling:** Pure CSS with custom cursors (SVG data URIs), backdrop-filter, and CSS animations

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 tushar-alt
