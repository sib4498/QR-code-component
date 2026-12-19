# Frontend Mentor - QR code component solution

This is a solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

A centered, single-card QR code component built with semantic HTML and CSS custom properties, paired with the starter `images/image-qr-code.png` asset.

### Links

- Solution URL: Add your Frontend Mentor solution URL
- Live Site URL: Add your GitHub Pages live URL

## My process

### Built with

- Semantic HTML5 markup (`<main>`, `<article>`, `<img>`, `<h1>`, `<p>`)
- CSS custom properties (`:root` design tokens)
- CSS Grid (`min-height: 100svh`, `place-items: center`)
- Flexbox (`.page` wrapper)
- Starter asset (`images/image-qr-code.png`)

### What I learned

- Centering a fixed-width card reliably across mobile and desktop viewports with `100svh` and `place-items: center`.
- Preventing baseline gaps and preserving square proportions on images using `display: block` and `aspect-ratio: 1 / 1`.
- Confirming that `index.html` and `styles.css` still require the starter image asset (`images/image-qr-code.png`) so the live page does not render a broken image.

```css
.qr-card__image {
  display: block;
  width: 100%;
  aspect-ratio: 1 / 1;
  object-fit: cover;
  border-radius: var(--radius-image);
}
