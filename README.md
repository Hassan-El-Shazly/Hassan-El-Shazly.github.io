# Hassan El Shazly - Portfolio

My personal portfolio site. I'm a Computer Science student at Modern Academy in Cairo, and this is where I show my front-end work and the practice projects I built.

**Live site:** https://hassan-el-shazly.github.io/

![Preview of the site: name, role and portrait](og-image.jpg)

*Screenshot note: the image above is the social preview (1200 x 630). When the design changes a lot, replace `og-image.jpg` with a new screenshot of the hero section, the same size.*

## What it is

A one-page portfolio with:

- A hero with my photo, role and two buttons (see my work, get in touch)
- About me, skills, projects, education and courses, and contact
- Dark and light theme, remembered in the browser
- A mobile menu, and a layout that works down to phone width
- Scroll animations that respect the "reduce motion" setting on the device
- Keyboard-friendly: skip link, visible focus outlines, labelled buttons

## Tech used

- HTML5 (semantic sections, a `main` landmark, alt text on every image)
- CSS3 with variables for the two themes, Grid and Flexbox
- Plain JavaScript (no framework, no build step)
- Google Fonts (Inter, Space Grotesk, JetBrains Mono)
- Hosted on GitHub Pages

## How to run it

Nothing to install.

```bash
git clone https://github.com/Hassan-El-Shazly/Hassan-El-Shazly.github.io.git
cd Hassan-El-Shazly.github.io
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` straight from the folder works too.

## Files

- `index.html` - the page and its meta tags (search, link previews, icons)
- `style.css` - both themes, layout, responsive rules and animations
- `script.js` - theme button, mobile menu, scroll reveal
- `img/` - my photo and the project screenshots (kept under about 100 KB each)
- `og-image.jpg`, `favicon-32.png`, `apple-touch-icon.png` - link preview and icons

## Credits

Photos on the demo sites are from [Unsplash](https://unsplash.com). Fonts are from Google Fonts. The nav icons are from Font Awesome Free (CC BY 4.0).
