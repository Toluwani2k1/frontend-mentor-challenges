# Frontend Mentor - Testimonials grid section solution

This is a solution to the [Testimonials grid section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/testimonials-grid-section-Nnw6J7Un7). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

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

- View the optimal layout for the site depending on their device's screen size

### Screenshot

![Desktop view](../testimonials-grid-section/assets/img/Desktop_screen_screenshot.png)
![Mobile view](../testimonials-grid-section/assets/img/Mobile_screen_screenshot.jpg)

### Links

- Solution URL: [Add solution URL here](https://your-solution-url.com)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow
- BEM naming convention

### What I learned

This project deepened my understanding of CSS Grid and how it differs from Flexbox. I learned that Grid is the right tool for two-dimensional layouts - where you need to control both rows and columns simultaneously - while Flexbox shines for one-dimensional alignment inside components.

The biggest breakthrough was `grid-template-areas`. Instead of counting line numbers, I could draw a visual map of the layout:

```css
.testimonials {
  grid-template-areas:
    "daniel  daniel  jonathan kira"
    "jeanette patrick patrick  kira";
}
```

This made the responsive behavior incredibly clean. I only had to redraw the map at each breakpoint, while the individual cards simply flowed to wherever their name appeared.

I also solidified my understanding of the mobile-first workflow. Starting with the simplest layout (single column) and progressively enhancing for larger screens felt natural and prevented me from fighting the cascade. My breakpoints emerged from the content - not from device widths - which is how professionals approach responsive design.

BEM naming kept my CSS organized and scalable. Separating structure (.card) from theme (.card\_\_daniel) meant I could add a sixth testimonial tomorrow with zero new structural CSS — just a modifier class with colors.

Finally, I learned to use opacity for text hierarchy instead of defining dozens of color shades. The quote text is the same color as the headline, just at 70% opacity. This creates visual depth while keeping the color palette maintainable.

### Continued development

I want to refine my understanding of:

CSS Grid auto-placement and the dense keyword — for layouts where items have varying sizes and you want to fill gaps intelligently

Container Queries — media queries based on a container's width rather than the viewport, which is the future of component-based responsive design

CSS Subgrid — allowing grid children to align to their parent's grid tracks, useful for complex card layouts

Accessibility testing with screen readers — I added semantic HTML and focus states, but I want to verify the experience with actual assistive technology

### Useful resources

CSS Grid Garden - An interactive game that taught me Grid fundamentals through play. Highly recommend for anyone struggling with track placement.

A Complete Guide to Grid - CSS-Tricks' reference. I kept this open in a tab the entire project. The section on grid-template-areas was especially helpful.

BEM 101 - This article clarified why BEM matters and how it prevents specificity wars. My naming became much more intentional after reading it.

Every Layout - Not used directly in this project, but it shaped how I think about layout as a system of composable primitives rather than one-off solutions.

## Author

- Frontend Mentor - [@Toluwani2k1](https://www.frontendmentor.io/profile/Toluwani2k1)
