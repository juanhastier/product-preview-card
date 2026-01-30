# Frontend Mentor - Product preview card component solution

This is a solution to the [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover and focus states for interactive elements

### Screenshots

![Desktop](./product-preview-card-desktop.png)

![Mobile](./product-preview-card-mobile.png)

### Links

- Solution URL: [https://github.com/juanhastier/product-preview-card](https://github.com/juanhastier/product-preview-card)
- Live Site URL: [https://juanhastier.github.io/product-preview-card](https://juanhastier.github.io/product-preview-card)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow

### What I learned

UI really liked this project because I learned about the use of the HTML picture element. In this case, I defined several image sources with media queries, and the browser chose the one that corresponded to the viewport width.

```html
<picture>
  <source media="(min-width: 768px)" srcset="images/image-product-desktop.jpg">
  <source srcset="images/image-product-mobile.jpg">
  <img src="images/image-product-mobile.jpg"
    alt="A bottle of Gabrielle Essence Eau De Parfum lays on a white surface between two leafy stems">
</picture>
```

### Continued development

For now, I would like to continue my learning path at Frontend Mentor and thus solve increasingly complex challenges.

### Useful resources

- [MDN](https://developer.mozilla.org/en-US/) - I really enjoyed studying on MDN, and I will continue to use it in the future.solution or for yourself when you look back on this project in the future.**

## Author

- Frontend Mentor - [@juanhastier](https://www.frontendmentor.io/profile/juanhastier)
