<div align="center">

# Matching Game

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-brightgreen?style=flat-square)](https://soumendrak.github.io/matching-game/)
[![MIT License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-%23E34F26?style=flat-square&logo=html5&logoColor=white)](https://html.spec.whatwg.org/)
[![Zero Dependencies](https://img.shields.io/badge/dependencies-0-success?style=flat-square)](https://www.w3.org/TR/html52/)

<!-- Inline SVG logo -->
<svg width="140" height="140" viewBox="0 0 140 140" xmlns="http://www.w3.org/2000/svg">
<rect width="140" height="140" rx="24" fill="#0a0a14"/>
  <rect x="16" y="24" width="24" height="24" rx="4" fill="#1a1a2e"/>
  <text x="28" y="40" text-anchor="middle" font-size="12">😀</text>
  <rect x="46" y="24" width="24" height="24" rx="4" fill="#ff6b35"/>
  <text x="58" y="40" text-anchor="middle" font-size="12">❓</text>
  <rect x="76" y="24" width="24" height="24" rx="4" fill="#1a1a2e"/>
  <text x="88" y="40" text-anchor="middle" font-size="12">😍</text>
  <rect x="106" y="24" width="24" height="24" rx="4" fill="#ff6b35"/>
  <text x="118" y="40" text-anchor="middle" font-size="12">❓</text>
  <!-- second row -->
  <rect x="16" y="54" width="24" height="24" rx="4" fill="#ff6b35"/>
  <text x="28" y="70" text-anchor="middle" font-size="12">❓</text>
  <rect x="46" y="54" width="24" height="24" rx="4" fill="#1a1a2e"/>
  <text x="58" y="70" text-anchor="middle" font-size="12">😂</text>
  <rect x="76" y="54" width="24" height="24" rx="4" fill="#ff6b35"/>
  <text x="88" y="70" text-anchor="middle" font-size="12">❓</text>
  <rect x="106" y="54" width="24" height="24" rx="4" fill="#1a1a2e"/>
  <text x="118" y="70" text-anchor="middle" font-size="12">🤔</text>
  <text x="70" y="110" text-anchor="middle" font-family="sans-serif" font-size="8" fill="#8a8a9a">moves: 0  ·  time: 0</text>
  <text x="70" y="125" text-anchor="middle" font-family="sans-serif" font-size="8" fill="#5a5a6e">★☆☆</text>
</svg>

**Classic 4×4 memory card flip game with emoji pairs and local high scores.**

**Live:** [https://soumendrak.github.io/matching-game/](https://soumendrak.github.io/matching-game/)

</div>

---

## Features

- 4×4 grid with 8 emoji pairs (😀😂😍🤔😎🙄😴🤩)
- 3D CSS flip animation on card reveal
- Timer and move counter tracking your performance
- Star rating (1-3 stars) based on move efficiency
- Local high score (best time) saved in localStorage
- 'New Game' button to restart anytime
- Dark theme with orange accent (#ff6b35)

## How It Works

Cards are shuffled using Fisher-Yates. Each card click triggers a CSS 3D flip via a `rotateY` transform. Two flipped cards are compared by their dataset index: if they match, they stay face-up with a green border; if not, they flip back after 800ms. Stars are awarded: ≤12 moves = 3 stars, ≤18 = 2 stars, else 1 star.

## Usage

1. Open `https://soumendrak.github.io/matching-game/` in any browser.
2. No build step, no installation, no server required.
3. Deploy anywhere — GitHub Pages, Netlify, or any static host.

```bash
git clone https://github.com/soumendrak/matching-game.git
# Open index.html directly
```

## License

Licensed under the [MIT License](LICENSE).

---

<p align="center"><sub>Built with ❤️ and zero dependencies</sub></p>
