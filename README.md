# My Portfolio

My personal portfolio website. I'm a Computer Science student at Modern Academy (Cairo) building front-end projects, and this site collects them.

**Live site:** https://hassan-el-shazly.github.io/

![Link preview image of the portfolio: name, role and portrait](og-image.jpg)

## What's inside
- Single page: hero with portrait, about, skills, projects, education and courses, contact
- Dark and light themes, saved in `localStorage`
- CSS animations: staggered hero entrance, hover lifts, scroll-reveal sections
- Responsive layout with a mobile menu

## What it teaches
- Theming a whole site with CSS custom properties and one `data-theme` attribute
- Layout with flexbox and CSS grid, an arch-shaped portrait with `border-radius` and `object-fit`
- Keyframe animations and transitions
- A little JavaScript: theme switching with `localStorage`, class toggling, `IntersectionObserver`

## How to run it

Nothing to install and nothing to build.

```bash
git clone https://github.com/Hassan-El-Shazly/Hassan-El-Shazly.github.io.git
cd Hassan-El-Shazly.github.io
python3 -m http.server 8000
# http://localhost:8000
```

Opening `index.html` directly also works. The site is published from the `main` branch with GitHub Pages, so a push to `main` is the deploy.

## Files
- `index.html` - page structure
- `style.css` - both themes and all animations
- `script.js` - theme toggle, mobile menu, scroll reveal (commented)
- `img/` - my portrait and screenshots of the three projects

## Credits
Photos used on the demo sites are from [Unsplash](https://unsplash.com) (Unsplash License). Fonts: Space Grotesk, Inter and JetBrains Mono from Google Fonts.

Built by Hassan El Shazly.
