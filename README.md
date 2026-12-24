<p align="center">
  <img src="assets/F1%20icon.png" width="160" alt="F1 Car logo">
</p>

<h1 align="center">F1 Car</h1>

<p align="center"><strong>An animated Alfa Romeo F1 themed website with 3D visuals and smooth scrolling.</strong></p>
<p align="center"><em>A frontend project built to explore web animation.</em></p>

<div align="center">

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=222)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![GSAP](https://img.shields.io/badge/GSAP-Animation-88CE02?logo=greensock&logoColor=white)](https://gsap.com/)
[![Web](https://img.shields.io/badge/Web-Live%20Demo-0070F3?logo=vercel&logoColor=white)](https://f1-c43.vercel.app/)
[![MIT License](https://img.shields.io/badge/License-MIT-blue)](LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/rahulde2007/F1-Car?style=social)](https://github.com/rahulde2007/F1-Car)

</div>

## Preview

<p align="center">
  <a href="https://f1-c43.vercel.app/">
    <img src="assets/desktop-hero.png" width="100%" alt="F1 Car website desktop preview">
  </a>
</p>

## About

F1 Car is a single-page, Alfa Romeo C43-inspired concept showcase built with HTML, CSS, and vanilla JavaScript. It pairs a motorsport-themed product layout with motion and image effects, local video, and an embedded Spline 3D scene. It is a visual frontend project, not a working car store.

## Features

- Product-style hero featuring the 2023 Alfa Romeo F1 Team Stake C43.
- Sections presenting the car's steering wheel, rims, engine, and brakes.
- Embedded Spline scene and locally stored video clips.
- Smooth scrolling with Lenis and a continuously moving GSAP marquee.
- Shery.js mouse-following, magnetic-link, text, and image effects.
- Click-to-play/pause behavior for the inline video.
- Responsive layout adjustments for small screens.
- Contact form markup connected to Web3Forms and social profile links.

The page also loads fonts, icons, and animation libraries from external CDNs; an internet connection is needed for those resources and the embedded Spline scene.

## Tech Stack

- **HTML5** for page structure and embedded media.
- **CSS3** for layout, styling, responsive rules, and the rotating graphic.
- **Vanilla JavaScript** for animation setup and video playback toggle.
- **GSAP** for the animated marquee.
- **Lenis** for smooth scrolling.
- **Shery.js** for mouse, text, and image effects.
- **Spline** for the embedded 3D scene.
- **Vanilla Tilt** is loaded for tilt effects on the linked social images.
- **Three.js**, **ScrollTrigger**, and **ControlKit** are also loaded by the page.

## Project Structure

```text
.
├── assets/
│   ├── gooey/             # Images used by the animated gallery
│   ├── F1 icon.png        # README logo
│   ├── f1img.png          # Hero car image
│   ├── *.png, *.jpg       # Component, decoration, and social images
│   └── *.mp4              # Local video clips
├── index.html             # Page content and external library imports
├── script.js              # Smooth scrolling and animation behavior
├── style.css              # Styling and responsive layout
├── LICENSE                # MIT license for the source code
└── README.md
```

## Run Locally

No build step or package installation is required. Clone the repository and open `index.html` in a browser:

```bash
git clone https://github.com/rahulde2007/F1-Car.git
cd F1-Car
```

Then open `index.html` directly, or serve the project with any static file server. Internet access is needed for the external libraries, fonts, Spline scene, and contact form service.

## Author

**Rahul De**<br>
GitHub: [rahulde2007](https://github.com/rahulde2007)

## Disclaimer

This is a fan-made practice project and is not affiliated with, endorsed by, or connected to Formula 1 or Alfa Romeo. All trademarks and third-party images belong to their respective owners.

<p align="center">Created with ❤️ by RAHUL DE</p>
