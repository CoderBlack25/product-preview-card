# Frontend Mentor - Product preview card component solution

This is a solution to the [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa).  
Frontend Mentor challenges help you improve your coding skills by building realistic projects.

---

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [Key features](#key-features)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

---

## Overview

This project is a **responsive product preview card**, featuring a clean design, hover states, and mobile-friendly layout.  
It was built as part of a Frontend Mentor challenge.

### Screenshot

(Screenshot 2025-08-28 at 02.28.06.png)

(Add your screenshot here once you capture it.)

### Links

- Solution URL: (https://github.com/CoderBlack25/product-preview-card)

---

## My process

### Built with

- Semantic **HTML5** markup
- **CSS custom properties**
- **Flexbox** for layout
- **Mobile-first workflow**
- Media queries for responsive design

### Key features

- Product card with **image + description**
- Responsive design for desktop, tablet, and mobile
- Pricing section with **discount + original price**
- Hover states for the "Add to Cart" button
- Accessible color palette

### What I learned

I practiced using **Flexbox** to create side-by-side card layouts and then made them responsive with media queries.

Example: Responsive card switching from row → column at `max-width: 768px`:

```css
@media (max-width: 768px) {
  .container {
    flex-direction: column;
    max-width: 100%;
  }
}
```

### Continued development

In future projects, I want to practice:

- Using CSS Grid for layout control.

- Adding accessibility improvements (keyboard focus styles, ARIA labels).

- Experimenting with reusable utility classes.

### Useful resources

- MDN CSS documentation (https://developer.mozilla.org/en-US/docs/Web/CSS)

- [W3Schools HTML and CSS Tutorials] (https://www.w3schools.com)

### Author

Frontend Mentor - [@CoderBlack25](https://www.frontendmentor.io/profile/CoderBlack25)
Twitter - [@dWeb3Oracle](https://x.com/dWeb3Oracle)

### Acknowledgments

Thanks to Frontend Mentor for providing these challenges, they’re a great way to sharpen frontend skills.
