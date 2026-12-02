# Frontend Mentor - Four card feature section solution

This is a solution to the [Four card feature section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/four-card-feature-section-weK1eFYK). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [What tripped me up](#what-tripped-me-up)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

A responsive feature section with a two-weight heading, an intro and four color-coded cards that stack on phones, form a diamond on tablets and a staggered three-column layout on desktop; the only interactive elements are the footer links, which have hover and keyboard focus styles.

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Screenshot

![Four feature cards in a staggered three-column layout below a centered heading](./screenshot.jpg)

### Links

- Solution URL: [Frontend Mentor solution](https://www.frontendmentor.io/solutions/four-card-section-with-css-grid-spans-diamond-tablet-and-figma-tokens-Zvqt3ty8fQ)
- Repository URL: [github.com/Avi-E-Koenig/four-card-feature-section](https://github.com/Avi-E-Koenig/four-card-feature-section)
- Live Site URL: [avi-e-koenig.github.io/four-card-feature-section](https://avi-e-koenig.github.io/four-card-feature-section/)

## My process

Colors and fonts come from the style guide; text sizes, spacing and the tablet layout come from the Figma file. The header and card positions were measured against the Figma frames at 375px, 768px and 1440px, and the layout was checked at widths from 320px to 1920px in Chromium and Firefox.

### Built with

- Semantic HTML5 markup (`main`, `header`, `ul`, one `h1` and an `h2` per card)
- CSS custom properties mirroring the Figma tokens
- CSS Grid for the layouts, Flexbox inside the cards
- Mobile-first layout with two `em` breakpoints
- Google Fonts (Poppins 200, 400, 600)

### What I learned

**Half-card offsets with spans.** In the desktop design the outer cards sit halfway between the two middle ones. With four equal rows and every card spanning two of them, starting one row later shifts a card by exactly half a card plus half a gap. No margins or transforms are needed:

```css
.features__list {
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: repeat(4, 1fr);
}

.card--supervisor {
  grid-area: 2 / 1 / span 2;
}

.card--team-builder {
  grid-area: 1 / 2 / span 2;
}
```

The tablet diamond is the same idea turned 90 degrees: four columns, each card spanning two, and the single cards starting on column 2.

**One accent bar, four colors.** Each modifier only sets `--card-accent`. The bar is a background layer, so the card's rounded corners clip it the way the design does, while a `border-top` would curve and taper at the corners:

```css
background: linear-gradient(var(--card-accent) 0 0) top / 100% 4px no-repeat
  var(--clr-white);
```

### What tripped me up

**The tablet design uses a different card order.** Mobile starts with Supervisor, but the tablet diamond puts Team Builder on top, so no single HTML order matches both. I kept the mobile order in the HTML and placed the cards with grid. I normally avoid visual reordering, but these are four independent cards with nothing focusable inside, so tab order is unaffected and the content makes sense in any order.

**The title broke onto extra lines at 320px.** At that width "Reliable, efficient delivery" needs slightly more room than 30px side padding leaves. A fluid title size alone fixed it in Firefox but not in Chromium, so the side padding is fluid too and still reaches 30px at 375px.

**Larger default fonts.** With a 20px browser default font, the `em` breakpoints trigger later, so a 1024px window gets the tablet layout instead of three squeezed columns. On screens around 320px to 340px the title still wraps to four lines at that setting; `text-wrap: balance` keeps those lines even.

### Continued development

- Try container queries, so the layout follows the width of the section rather than the viewport.
- Self-host the fonts (subset WOFF2) instead of using Google Fonts, to drop the third-party request.

### Useful resources

- [MDN – `grid-area`](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-area) - Shorthand for row and column placement with spans.
- [MDN – Grid layout and accessibility](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout/Grid_layout_and_accessibility) - When visual reordering becomes a problem.

### AI Collaboration

I used [Claude Code](https://claude.com/claude-code) as a pair programmer:

- I directed the work, decided how to handle the tablet card order, and reviewed the result. Claude drafted the markup, CSS and this README, and read the exact values from the Figma file.
- Verification was tool-driven: geometry measurements against the Figma frames, a width sweep in Chromium and Firefox (including a 20px default font), automated hover and keyboard focus checks, and WCAG contrast calculations.
- The width sweep caught the 320px title wrap.

## Author

- Frontend Mentor - [@Avi-E-Koenig](https://www.frontendmentor.io/profile/Avi-E-Koenig)
- GitHub - [@Avi-E-Koenig](https://github.com/Avi-E-Koenig)
