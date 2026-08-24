# Frontend Mentor - E-commerce product page solution

This is a solution to the [E-commerce product page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/ecommerce-product-page-UPsZ9MJp6). The goal was to build a responsive product page with a gallery, product details, quantity selector, and cart behavior that matches the provided design.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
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

https://elgautinho.github.io/E-Commerce-page-challenge-by-El-Gauthino/


### The challenge

The project recreates an e-commerce product landing page for a sneaker brand. The page includes:

- A responsive layout for desktop and mobile screens
- A product image gallery with thumbnail switching
- A quantity selector for choosing the number of products
- An add-to-cart button that updates the cart state
- A cart dropdown showing the selected items and total price
- A delete function and checkout confirmation message
- A mobile navigation menu with overlay behavior
- Keyboard support for interactive controls

### Links

- Repository: This project is available in the local workspace and can be opened directly in the browser.
- Live site: Open the project locally by launching the HTML file in a browser, or serve the folder with a simple local web server.

## My process

I built the page using plain HTML, CSS, and JavaScript to match the challenge design while keeping the behavior interactive and accessible.

The main tasks were:

1. Structuring the product page with semantic HTML for the header, navigation, gallery, pricing section, and cart UI.
2. Styling the layout to match the provided design using CSS for spacing, colors, responsiveness, and hover states.
3. Implementing JavaScript interactions for thumbnail switching, quantity management, cart updates, and mobile navigation.
4. Making sure the key user actions worked cleanly: adding items, deleting them, toggling the cart, and confirming checkout.

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox and responsive layout techniques
- JavaScript DOM manipulation
- Mobile-first styling approach
- Google Fonts

### What I learned

This challenge helped me better understand how to connect UI design with interactive behavior in vanilla JavaScript.

One of the key lessons was managing the cart state so the total quantity and price always stayed in sync with user actions. I also improved my understanding of accessibility by adding keyboard support for clickable elements and by creating a clear interaction flow for the cart and mobile menu.

```js
const quantityDisplay = document.getElementById("quantityDisplay");

function updateQuantity(newValue) {
  quantity = Math.max(0, newValue);
  quantityDisplay.textContent = quantity;
}
```

This small pattern reinforced the importance of state updates and keeping the DOM in sync with the actual application data.

### Continued development

In future versions, I would like to:

- Add localStorage so the cart persists after a page refresh
- Implement a full lightbox gallery modal for the product images
- Improve animation and micro-interactions for the cart and menu
- Rewrite the functionality in a framework like React for better component structure
- Enhance the project with stronger form validation and accessibility testing

### Useful resources

- [Frontend Mentor Challenge Page](https://www.frontendmentor.io/challenges/ecommerce-product-page-UPsZ9MJp6)
- [MDN Web Docs - JavaScript Event Handling](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener)
- [MDN Web Docs - Accessibility](https://developer.mozilla.org/en-US/docs/Web/Accessibility)
- [Google Fonts](https://fonts.google.com/)

### AI Collaboration

This project was completed without using external AI tools during the implementation. The code, layout, and interactions were built directly in the project files through standard HTML, CSS, and JavaScript work.

## Author

- Name: Gauthier
- GitHub: [El Gauthino ](https://github.com/ElGautinho)
- Frontend Mentor: Completed as a personal challenge solution

## Acknowledgments

This project was completed as part of the Frontend Mentor e-commerce product page challenge. Thanks to the challenge design and the platform for providing a practical project to improve front-end development skills and UI interaction patterns.
