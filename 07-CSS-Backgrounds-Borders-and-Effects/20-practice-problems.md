# 🎨 20. CSS Backgrounds, Borders and Effects — Practice

> **Summary:** Hands-on practice workbook for Phase 06 (Beginner → Intermediate), covering 8 structured drill sections, 3 mini projects (including starter HTML/CSS for Mini Projects 01–02 and a complete starter for Mini Project 03), interview Q&A, and a final landing-page challenge with zero UI frameworks.

## 📚 Table of Contents
- [Level & Goal](#level--goal)
- [Section 01 — Background Color](#section-01--background-color)
- [Section 02 — Background Image](#section-02--background-image)
- [Section 03 — Multiple Backgrounds](#section-03--multiple-backgrounds)
- [Section 04 — Gradients](#section-04--gradients)
- [Section 05 — Borders](#section-05--borders)
- [Section 06 — Shadow and Opacity](#section-06--shadow-and-opacity)
- [Section 07 — Filter Effects](#section-07--filter-effects)
- [Section 08 — Backdrop Filter](#section-08--backdrop-filter)
- [Mini Project 01 — Modern Hero Section](#mini-project-01--modern-hero-section)
- [Mini Project 02 — Glassmorphism Card](#mini-project-02--glassmorphism-card)
- [Mini Project 03 — Product Card](#mini-project-03--product-card)
- [Interview Questions](#interview-questions)
- [Final Challenge](#final-challenge)
- [সহজ বাংলা Practice Guide](#সহজ-বাংলা-practice-guide)

---

## Level & Goal

- **Level:** Beginner → Intermediate
- **Goal:** Practice the CSS properties from Phase 06 without relying on Bootstrap, Tailwind CSS, or other UI libraries.

## Section 01 — Background Color

1. Create a webpage with a light-gray background.
2. Create three cards with different background colors.
3. Create a button using HEX color.
4. Apply an RGBA background color to a card.

## Section 02 — Background Image

1. Add a background image to a hero section.
2. Stop a background image from repeating.
3. Position a background image at the center.
4. Make a background image cover the entire section.
5. Display a complete background image using `contain`.
6. Create a section with a fixed background.

## Section 03 — Multiple Backgrounds

1. Add two background images to one element.
2. Place a decorative image over another background.
3. Create a hero section with multiple background layers.

## Section 04 — Gradients

1. Create a linear gradient from left to right.
2. Create a 45-degree gradient.
3. Create a gradient using four colors.
4. Create a radial gradient.
5. Create a circular radial gradient.
6. Create a conic gradient.
7. Create a pie-chart-style design using conic gradient.

## Section 05 — Borders

1. Create a solid border around a card.
2. Create a dotted border.
3. Apply different border styles to each side.
4. Create a `3px` red border.
5. Apply four different border colors.
6. Create a card with rounded corners.
7. Create a circular profile image.
8. Create a pill-shaped button.
9. Create a gradient border.
10. Experiment with `border-image`.

## Section 06 — Shadow and Opacity

1. Add a soft shadow to a card.
2. Create an inset shadow.
3. Apply multiple shadows to one element.
4. Make an image 50% transparent.
5. Compare `opacity` with RGBA background transparency.

## Section 07 — Filter Effects

1. Convert an image to grayscale.
2. Increase image brightness.
3. Apply blur to an image.
4. Create an image hover effect that changes from grayscale to color.
5. Add a drop shadow to a logo.

## Section 08 — Backdrop Filter

1. Create a glassmorphism card.
2. Create a transparent navbar with blur.
3. Compare `filter` and `backdrop-filter`.

---

## Mini Project 01 — Modern Hero Section

### Requirements
- Full-width background image.
- Dark gradient overlay.
- Centered heading.
- Short description.
- Two buttons.
- Rounded button corners.
- Hover effects.

### Suggested HTML

```html
<section class="hero">
    <div class="hero-content">
        <h1>Build Something Amazing</h1>

        <p>
            Learn, practice and create modern web experiences.
        </p>

        <div class="hero-actions">
            <button type="button" class="btn-primary">Get Started</button>
            <button type="button" class="btn-secondary">Learn More</button>
        </div>
    </div>
</section>
```

### Suggested CSS

```css
*,
*::before,
*::after {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

.hero {
    min-height: 100vh;

    background:
        linear-gradient(
            rgba(0, 0, 0, 0.6),
            rgba(0, 0, 0, 0.6)
        ),
        url("hero.jpg");

    background-size: cover;
    background-position: center;

    display: grid;
    place-items: center;

    color: white;
    text-align: center;
    padding: 20px;
}

.hero-content h1 {
    font-size: 48px;
    margin-bottom: 15px;
}

.hero-content p {
    margin-bottom: 25px;
}

.hero-actions {
    display: flex;
    gap: 12px;
    justify-content: center;
    flex-wrap: wrap;
}

.hero-content button {
    padding: 12px 25px;
    border: none;
    border-radius: 25px;
    background: royalblue;
    color: white;
    cursor: pointer;
    transition: 0.3s;
}

.hero-content .btn-secondary {
    background: transparent;
    border: 2px solid white;
}

.hero-content button:hover {
    opacity: 0.8;
}
```

---

## Mini Project 02 — Glassmorphism Card

### Requirements
- Full-page background image.
- Transparent card background.
- Backdrop blur.
- Rounded corners.
- Border.
- Soft shadow.

### Suggested HTML

```html
<div class="container">
    <div class="glass-card">
        <h2>Welcome Back!</h2>
        <p>Explore modern CSS effects.</p>
        <button type="button">Explore Now</button>
    </div>
</div>
```

### Suggested CSS

```css
*,
*::before,
*::after {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

.container {
    min-height: 100vh;

    background: url("background.jpg") center / cover;

    display: grid;
    place-items: center;
}

.glass-card {
    width: 320px;
    padding: 30px;

    color: white;
    text-align: center;

    background: rgba(255, 255, 255, 0.15);
    border: 1px solid rgba(255, 255, 255, 0.3);

    border-radius: 15px;

    -webkit-backdrop-filter: blur(10px);
    backdrop-filter: blur(10px);

    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.2);
}
```

---

## Mini Project 03 — Product Card

### Requirements
- Product image.
- Gradient background.
- Rounded corners.
- Box shadow.
- Image filter effect.
- Hover interaction.
- Price and button.

### Starter HTML & CSS

```html
<article class="product-card">
    <div class="product-media">
        <img src="product.jpg" alt="Wireless Headphones">
    </div>
    <div class="product-body">
        <h3>Studio Headphones</h3>
        <p class="price">$129</p>
        <button type="button">Add to Cart</button>
    </div>
</article>
```

```css
.product-card {
    width: 300px;
    border-radius: 16px;
    overflow: hidden;
    background: linear-gradient(160deg, #ffffff 0%, #f1f5f9 100%);
    box-shadow: 0 10px 25px rgba(15, 23, 42, 0.12);
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.product-card:hover {
    transform: translateY(-6px);
    box-shadow: 0 18px 35px rgba(15, 23, 42, 0.18);
}

.product-media img {
    display: block;
    width: 100%;
    height: 200px;
    object-fit: cover;
    filter: contrast(105%) saturate(95%);
    transition: filter 0.3s ease;
}

.product-card:hover .product-media img {
    filter: contrast(110%) saturate(120%);
}
```

---

## Interview Questions

**Q1. What is the difference between `background-color` and `background-image`?**  
`background-color` fills the background with a solid color (drawn behind any background images), whereas `background-image` renders images, gradients, or stacked image layers.

**Q2. What is the difference between `cover` and `contain`?**  
`cover` scales the image to fill the container completely (cropping overflowing edges if needed), while `contain` fits the entire image inside without cropping (potentially leaving gaps).

**Q3. What is the difference between linear and radial gradients?**  
Linear gradients transition colors along a straight axis; radial gradients radiate outward from a center point in an ellipse or circle.

**Q4. What is a conic gradient?**  
A gradient whose colors sweep rotationally around a central angle—useful for pie charts, color wheels, and radial meters.

**Q5. What is the difference between `border` and `outline`?**  
`border` participates in the box model (occupies layout space and supports per-side styling/radius), whereas `outline` is drawn outside the border box without affecting layout dimensions or document flow.

**Q6. How does `border-radius` work?**  
It rounds the corners of an element's border box using lengths or percentages (and can also take horizontal/vertical radii separated by `/`).

**Q7. What is `border-image`?**  
A shorthand that uses an image or CSS gradient—sliced and tiled/stretched—as an element's border instead of a standard stroke.

**Q8. What is the difference between `box-shadow` and `drop-shadow()`?**  
`box-shadow` casts shadows from the rectangular box (with `inset` and spread support), while `drop-shadow()` follows non-transparent alpha contours of the rendered content.

**Q9. What happens when `opacity` is set to zero?**  
The element and all of its descendants become fully transparent, but it stays in document flow and still reserves its layout space.

**Q10. What is the difference between `filter` and `backdrop-filter`?**  
`filter` alters the element itself (and its children), whereas `backdrop-filter` alters the content visible behind the element.

---

## Final Challenge

Build a complete responsive landing-page hero section using:

- Background image
- Linear gradient overlay
- Multiple backgrounds
- Background positioning
- Border radius
- Box shadow
- Filter effects
- Backdrop filter

---

## সহজ বাংলা Practice Guide

- প্রতিটি section আলাদা CSS file বা `<style>` block-এ অনুশীলন করুন যাতে property-গুলোর প্রভাব পরিষ্কার বোঝা যায়।
- Mini Project 01 ও 02-এর starter code চালিয়ে প্রথমে layout দেখুন, তারপর hover, gradient এবং `backdrop-filter` মান বদলে নিজের মতো কাস্টমাইজ করুন।
- Final Challenge-এ কোনো CSS framework ছাড়া শুধু Phase 06-এর property দিয়ে একটি responsive hero section তৈরি করুন।
