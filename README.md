# Frontend Mentor - QR code component solution

A centered QR code card built for the [Frontend Mentor QR code component challenge](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H).

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
- [Author](#author)

## Overview

This project implements a single-card QR code component using semantic HTML and CSS custom properties, styled to stay centered across desktop and mobile viewports.

### Screenshot

![QR code component preview](./image-qr-code.png)

### Links

- Solution URL: `https://www.frontendmentor.io/solutions/<your-solution-slug>`
- Live Site URL: `https://<your-github-username>.github.io/<your-repo-name>/`

## My process

### Built with

- Semantic HTML5 (`<main>`, `<article>`, `<img>`, `<h1>`, `<p>`)
- CSS custom properties (`:root` variables)
- CSS Grid (`min-height: 100svh`, `place-items: center`)

### What I learned

- **Layout centering:** Combining `min-height: 100svh` with `place-items: center` keeps the card centered without awkward mobile viewport jumps.
- **Asset path debugging:** When deploying to GitHub Pages, relative paths in `index.html` must match the actual repository layout (`./image-qr-code.png` and `style.css` at the root rather than nested folders).

### Continued development

- Load the `Outfit` font explicitly via `<link>` in `index.html` so typography does not rely on system fallbacks.
- Apply the same token-driven CSS structure to multi-card responsive layouts.

## Author

- Frontend Mentor - [@yourusername](https://www.frontendmentor.io/profile/yourusername)
- GitHub - [@yourusername](https://github.com/yourusername)
