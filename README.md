# User Interface Design with Scrimba

I worked through a series of UI design exercises in HTML and CSS. The current version is a responsive dashboard with a slide-out menu on smaller screens and an always-visible sidebar on desktop.

## What I learned

- **White space and alignment.** I used padding and margins to group related content, give navigation links more room, and line up dashboard sections.
- **Color and contrast.** I used a limited palette in the contact form and changed the field border on focus. On the Stop, Drop & Roll landing page, I darkened the background image to make the headline easier to read.
- **Typography, scale, and visual hierarchy.** I used font size, weight, and line height to distinguish headings from supporting text in the client meeting layout. On the dashboard, I made the figures stand out from their labels.
- **Responsive layouts.** I practiced arranging article cards and dashboard content with Flexbox, using media queries to adjust the layout as the viewport widens, and using CSS Grid to place the dashboard sidebar, header, and main content on desktop.
- **Navigation states.** I used JavaScript click handlers to toggle a CSS class and CSS transitions to slide the menu in and out.

## Run locally

```sh
npm install
npm run build
```

Open `index.html` in your browser. Use `npm run watch` to rebuild the JavaScript when it changes.

[Scrimba dashboard exercise](https://scrimba.com/fullstack-path-c0fullstack/~0pu)
