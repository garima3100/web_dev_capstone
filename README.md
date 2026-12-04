# Goodfood — Capstone Lab Assignment 5

A beginner-friendly, responsive Food Delivery App landing page built with semantic HTML5 and CSS3. It includes a neighborhood menu, ordering steps, customer reviews, and a contact form. No JavaScript or external assets are required.

## Files
- `index.html` — page structure and content
- `style.css` — palette, responsive layouts, interactions, animation
- `images/` — locally stored SVG food illustrations

## Sections and features
Header with internal navigation and skip link; hero/banner; menu cards and visual-only category chips; three-step ordering section; customer reviews; labelled inquiry form with required fields; footer with contact and social links. CSS Grid and Flexbox, hover transitions, one keyframe animation, and reduced-motion support are included. The static form validates required fields but does not send or save messages.

## Breakpoints and layouts
Desktop: `min-width: 1024px`. Tablet: `max-width: 768px` (cards/reviews stack and navigation wraps). Mobile: `max-width: 560px` (compact spacing and stacked form). Flexbox aligns navigation, footer and controls; Grid lays out hero, cards, reviews and contact. CSS variables are in `:root`; relative units include rem, %, vw, and clamp().

## Run locally
Unzip the folder and open `index.html` in a current browser. No server, install, or internet connection is needed. Resize the window to view responsive layouts.

## GitHub submission
Create a repository named `capstone-Student Name-lab5` (replace Student Name with your name), add the project files, then share the repository link with your faculty. GitHub Pages is optional.