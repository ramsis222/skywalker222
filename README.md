# Skywalker222

A modern, responsive static website built with vanilla HTML, CSS, and JavaScript.

## Overview

Skywalker222 is a clean, dark-themed landing page featuring:

- **Hero section** with animated gradient orbs and a bold headline
- **About section** with a brief description
- **Features grid** with six cards and scroll-triggered fade-in animations
- **Contact form** with client-side validation
- **Responsive navigation** with a mobile hamburger menu

## Project Structure

```
skywalker222/
├── index.html   # Page markup
├── style.css    # All styles (CSS custom properties, responsive layout)
├── script.js    # Mobile nav, form validation, scroll animations
└── README.md    # This file
```

## Getting Started

No build tools or dependencies required. Simply open `index.html` in a browser:

```bash
# Option 1 — open directly
open index.html

# Option 2 — serve locally with Python
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Customization

| What to change | Where |
|---|---|
| Colors & fonts | CSS custom properties at the top of `style.css` |
| Section content | `index.html` |
| Form submission | `script.js` — replace the simulated handler with a real API call |

## License

MIT
