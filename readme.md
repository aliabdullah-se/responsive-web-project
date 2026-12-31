# Nexus Electronics

![Mobile · Compact menu  /  From 768 px · Full navigation  /  From 1024 px · Wide gallery](.github/images/guide.svg)

A responsive product landing page for the fictional Nexus Orb smart speaker. This university assignment uses HTML and CSS for its page layout and interactions.

[Live demo](https://aliabdullah-se.github.io/responsive-web-project/) · [**Download the offline site**](https://github.com/aliabdullah-se/responsive-web-project/releases/tag/v1.0.0)

## Page preview

<img src=".github/images/desktop.png" alt="Nexus page at desktop width with full navigation, a blue hero section and the feature accordion" width="100%">

<img src=".github/images/mobile.png" alt="Nexus page at a narrow width with a hamburger menu and centered hero text" width="320">

The same page at 1280 px and 500 px wide.

## Run locally

Clone the repository and open [`index.html`](index.html) in a browser. The page loads its stylesheet and product images from the checkout.

## What to explore

- **Responsive navigation.** A checkbox controls the mobile menu. The navigation stays visible from 768 px.
- **Feature accordion.** The feature panels share a radio group, so selecting one changes the open panel.
- **Product gallery.** The product cards use a single column on narrow screens and a grid on wider screens.
- **Pre-order form.** The form demonstrates native field validation and CSS-styled choices. It is a front-end demo with a placeholder submission target.

## Product gallery

| Midnight Black | Stellar Silver |
| --- | --- |
| <img src="assets/product-black.jpg" alt="Midnight Black speaker artwork" width="310"> | <img src="assets/product-silver.jpg" alt="Stellar Silver speaker artwork" width="310"> |

Follow the section links in [index.html](index.html) to the gallery and pre-order form. In [style.css](style.css), compare the base layout with the two minimum-width media queries. The navigation checkbox and accordion radio buttons store the interaction state without JavaScript.

## Preview checklist

1. Resize from 767 to 768 CSS pixels. Check that the mobile menu gives way to persistent navigation.
2. Cross the 1024 px breakpoint and inspect the gallery spacing. Repeat at a narrow phone width and check for horizontal overflow.
3. Select two feature headings in succession. Only the most recent panel should stay open.
4. Leave a required field empty and attempt submission to inspect the browser validation message. Use sample values only.

## Project files

| Path | Purpose |
| --- | --- |
| [`index.html`](index.html) | Page sections, gallery, and form |
| [`style.css`](style.css) | Mobile-first layout, breakpoints, and interactive selectors |
| [`assets/`](assets/) | Local product images and source archives |

Created by Ali Abdullah for the SE-1B HTML/CSS coursework.
