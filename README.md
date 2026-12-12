# Frontend Mentor - Profile card component solution

This is a solution to the [Profile card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/profile-card-component-cfArpWshJ). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
- [Author](#author)

## Overview

### Screenshot

![Solution screenshot](./images/preview.jpg)

### Links

- Solution URL: [Add solution URL here](https://github.com/SkayaXXX/profile-card-component)
- Live Site URL: [Add live site URL here](https://skayaxxx.github.io/profile-card-component/)

## My process

### Built with

- Semantic **HTML5** markup (`<main>`, `<article>`, semantic lists for stats)
- **SCSS (Sass)** preprocessor
- **BEM** methodology for clean class naming
- **Flexbox** for layout alignment and centering
- **CSS Logical Properties** (`inline-size`, `block-size`, `margin-block`, `padding-inline`)
- Responsive design using relative units (`rem`, `vw`, `vh`) and `clamp()`
- **Mobile-first** workflow

### What I learned

In this project, I used the **SCSS** preprocessor in practice for the very first time to organize my stylesheets:
- Extracted the color palette and typography from the style guide into **SCSS variables** (`$`) for cleaner and more maintainable code.
- Applied **nesting** and the **parent selector (`&`)** to keep BEM class structures readable and modular.
- Created a reusable **mixin** (`@mixin` / `@include`) to quickly center containers with Flexbox.
- Configured multi-layered SVG background positioning with viewport units (`vw`/`vh`) so the decorative patterns stay responsive without triggering scrollbars.
- Focused on web accessibility by setting an empty `alt=""` attribute for the purely decorative card banner and ensuring proper text contrast.

## Author

- GitHub — [@SkayaXXX](https://github.com/SkayaXXX)
- Frontend Mentor — [@SkayaXXX](https://www.frontendmentor.io/profile/SkayaXXX)
- Telegram — [@Skaya_xxx](https://t.me/SkayaXXX)
