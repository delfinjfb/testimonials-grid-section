# Frontend Mentor - Testimonials grid section solution

A solution to the [Testimonials grid section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/testimonials-grid-section-Nnw6J7Un7).

## Overview

### The challenge

Users should be able to view the optimal layout for the section depending on their device's screen size.

### Screenshots

| Desktop (1440px) | Mobile (375px) |
| --- | --- |
| ![Desktop layout](./screenshots/desktop.png) | ![Mobile layout](./screenshots/mobile.png) |

### Links

- Solution URL: https://github.com/delfinjfb/testimonials-grid-section
- Live Site URL: https://testimonials-grid-section-ivory-six.vercel.app

## My process

### Built with

- Semantic HTML5 (`main`, one `h1`, one `article` per testimonial with a `blockquote`)
- CSS custom properties (colours and font from `style-guide.md`)
- CSS Grid, mobile-first, one breakpoint at 64rem (1024px)
- Barlow Semi Condensed (500, 600) from Google Fonts

### What I learned

The desktop layout is an irregular 4-column grid: Daniel spans two columns, Kira spans two rows, Patrick spans two columns on the second row. I kept the five cards as a flat list in the mobile reading order (Daniel, Jonathan, Jeanette, Patrick, Kira) and placed them with explicit grid areas on desktop, so the DOM, tab and screen-reader order never changes:

```css
.card--daniel   { grid-area: 1 / 1 / 2 / 3; }
.card--jonathan { grid-area: 1 / 3 / 2 / 4; }
.card--kira     { grid-area: 1 / 4 / 3 / 5; }
.card--jeanette { grid-area: 2 / 1 / 3 / 2; }
.card--patrick  { grid-area: 2 / 2 / 3 / 4; }
```

One problem I hit: my first version faded the secondary text with `opacity` to match the design. Measuring it showed the purple card failing WCAG AA (status line 4.27:1, quote 4.22:1, both under 4.5:1). I removed the opacity on that card and used the `purple-50` colour at full strength, which measures 5.20:1 and still looks close to the design.

The quotation-mark decoration is a `::after` pseudo-element with `z-index: -1` inside a card using `isolation: isolate`, so it stays behind the text without needing extra markup.

### Quality checks

- No horizontal scroll at 320, 375, 1023, 1024 and 1440px (`scrollWidth` equals the viewport width).
- Text contrast computed for every text style against WCAG AA (4.5:1): lowest ratio is 5.17:1 (grey 400 on white); the dark card reaches 10.38:1 and above.
- Avatars have `width`/`height` to avoid layout shift and `alt=""` because the name is next to them.
- Links have a visible `:focus-visible` outline.

### Continued development

- Add a tablet layout (only mobile and desktop designs were provided; between 600 and 1000px the cards simply stay in one column).
- Self-host the font to remove the Google Fonts request.

### AI collaboration

I used Claude Code to build the first version from the starter files and design images. I then checked the result with screenshots next to the designs, and the contrast ratios and horizontal scroll were measured by script, not assumed. That measurement caught the contrast problem above.

## Author

- GitHub - [@delfinjfb](https://github.com/delfinjfb)
