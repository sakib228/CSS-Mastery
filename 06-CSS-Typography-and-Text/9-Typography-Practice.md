# ✍️ CSS Typography Practice

> **Summary:** Hands-on practice sheet for CSS Mastery Phase 05 covering conceptual Q&As, core typography snippets, real-world layouts, a variable-driven typography system, and a revision checklist.

### CSS Mastery — Phase 05 | Beginner → Intermediate

এই file-এ CSS Typography-এর concept, styling, readability এবং practical problem-solving নিয়ে practice থাকবে।

## 📚 Table of Contents
- [🧠 Section 01 — Conceptual Questions](#-section-01--conceptual-questions)
- [💻 Section 02 — Basic Coding Problems](#-section-02--basic-coding-problems)
- [🌍 Section 03 — Real-World Challenges](#-section-03--real-world-challenges)
- [🏆 Section 04 — Advanced Challenge](#-section-04--advanced-challenge)
- [🎯 Final Revision Checklist](#-final-revision-checklist)

---

## 🧠 Section 01 — Conceptual Questions

### Q1. What is CSS Typography?

**Answer:**

CSS Typography হলো CSS ব্যবহার করে text-এর font, size, weight, spacing, alignment এবং readability নিয়ন্ত্রণ করার পদ্ধতি।

### Q2. What is the difference between `font-family` and `font-size`?

**Answer:**

- `font-family` font-এর type নির্ধারণ করে।
- `font-size` text কত বড় বা ছোট হবে তা নির্ধারণ করে।

### Q3. What is the difference between `letter-spacing` and `word-spacing`?

**Answer:**

- `letter-spacing` character-এর মাঝের space নিয়ন্ত্রণ করে।
- `word-spacing` word-এর মাঝের space নিয়ন্ত্রণ করে।

### Q4. What is `line-height`?

**Answer:**

`line-height` text-এর line box-এর height নির্ধারণ করে এবং line-এর vertical spacing নিয়ন্ত্রণ করে।

### Q5. What is the difference between `text-align` and `text-indent`?

**Answer:**

- `text-align` container-এর ভেতরে inline content align করে।
- `text-indent` paragraph-এর প্রথম line indent করে।

### Q6. What is `text-overflow`?

**Answer:**

Container-এর বাইরে clipped হওয়া inline text কীভাবে visual indication পাবে তা `text-overflow` নিয়ন্ত্রণ করে।

### Q7. What is the difference between `word-break` and `overflow-wrap`?

**Answer:**

- `word-break` word কোথায় break হতে পারে তা নিয়ন্ত্রণ করে।
- `overflow-wrap` long unbreakable text container-এর বাইরে চলে গেলে প্রয়োজনে break করতে সাহায্য করে।

### Q8. What is a web font?

**Answer:**

Web font হলো এমন font যা website visitor-এর device-এ আগে থেকে install থাকা জরুরি নয়; website সেটি load করতে পারে।

---

## 💻 Section 02 — Basic Coding Problems

### Q9. Create a Typography Style

Requirements:

- Font family: `Arial, sans-serif`
- Font size: `18px`
- Font weight: `400`
- Line height: `1.6`
- Text color: dark gray (`#333`)

**Solution:**

```html
<p class="article">
  CSS Typography makes website content readable and attractive.
</p>
```

```css
.article {
  font-family: Arial, sans-serif;
  font-size: 18px;
  font-weight: 400;
  line-height: 1.6;
  color: #333;
}
```

### Q10. Create a Modern Heading

Requirements:

- Font size: responsive
- Font weight: `700`
- Letter spacing: `-1px`
- Text color: `navy`

**Solution:**

```css
.heading {
  font-size: clamp(2rem, 5vw, 4rem);
  font-weight: 700;
  letter-spacing: -1px;
  color: navy;
}
```

### Q11. Create Uppercase Navigation

**Solution:**

```css
.nav-link {
  font-family: Arial, sans-serif;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 1px;
  text-decoration: none;
}
```

### Q12. Create a Text Shadow Heading

**Solution:**

```css
.heading {
  font-size: 40px;
  font-weight: 700;
  color: navy;
  text-shadow: 2px 3px 5px gray;
}
```

### Q13. Create an Ellipsis Text

Requirements:

- Width: `250px`
- Single line
- Hidden overflow
- Show ellipsis

**Solution:**

```html
<p class="product-title">
  Wireless Headphone with Advanced Noise Cancellation
</p>
```

```css
.product-title {
  width: 250px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
```

### Q14. Make Long URLs Wrap

**Solution:**

```css
.message {
  max-width: 300px;
  overflow-wrap: anywhere;
}
```

### Q15. Create a Google Fonts Style

**HTML:**

```html
<head>
  <link rel="preconnect" href="[https://fonts.googleapis.com](https://fonts.googleapis.com)">
  <link rel="preconnect" href="[https://fonts.gstatic.com](https://fonts.gstatic.com)" crossorigin>
  <link href="[https://fonts.googleapis.com/css2?family=Inter:wght@400;700&display=swap](https://fonts.googleapis.com/css2?family=Inter:wght@400;700&display=swap)" rel="stylesheet">
</head>
```

**CSS:**

```css
body {
  font-family: "Inter", sans-serif;
}

h1 {
  font-weight: 700;
}

p {
  font-weight: 400;
}
```

---

## 🌍 Section 03 — Real-World Challenges

### Q16. Create a Blog Typography Layout

Requirements:

- Readable font family
- Responsive heading
- Comfortable paragraph line-height
- Proper text color
- Maximum content width

**Solution:**

```html
<article class="blog">
  <h1>Learning CSS Typography</h1>

  <p>
    Typography is an important part of web design.
    It helps users read content comfortably and
    understand the visual hierarchy of a webpage.
  </p>
</article>
```

```css
.blog {
  max-width: 700px;
  margin-inline: auto;
  padding: 20px;
  font-family: Arial, sans-serif;
  color: #333;
}

.blog h1 {
  font-size: clamp(2rem, 5vw, 3.5rem);
  line-height: 1.2;
  font-weight: 700;
  letter-spacing: -1px;
}

.blog p {
  font-size: 18px;
  line-height: 1.7;
}
```

### Q17. Create a Product Card Typography

Requirements:

- Product title bold
- Description readable
- Price emphasized
- Button uppercase

**Solution:**

```html
<div class="product-card">
  <h2>Wireless Headphone</h2>

  <p class="description">
    Comfortable headphones with clear sound.
  </p>

  <p class="price">৳2,500</p>

  <button>Buy Now</button>
</div>
```

```css
.product-card {
  font-family: Arial, sans-serif;
}

.product-card h2 {
  font-size: 24px;
  font-weight: 700;
}

.description {
  font-size: 16px;
  line-height: 1.6;
  color: #666;
}

.price {
  font-size: 22px;
  font-weight: 700;
  color: green;
}

button {
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 1px;
}
```

### Q18. Create a Responsive Hero Heading

**Solution:**

```html
<section class="hero">
  <h1>Build Beautiful Websites</h1>
  <p>Learn HTML, CSS, and JavaScript.</p>
</section>
```

```css
.hero {
  text-align: center;
  font-family: Arial, sans-serif;
}

.hero h1 {
  font-size: clamp(2rem, 6vw, 5rem);
  line-height: 1.1;
  letter-spacing: -2px;
}

.hero p {
  font-size: clamp(1rem, 2vw, 1.25rem);
  line-height: 1.6;
}
```

---

## 🏆 Section 04 — Advanced Challenge

### Q19. Build a Complete Typography System

Requirements:

- Consistent font family
- Responsive heading sizes
- Readable body text
- Proper line-height
- Different heading weights
- Reusable CSS variables

**Solution:**

```css
:root {
  --font-primary: Arial, sans-serif;

  --text-color: #333;
  --heading-color: #111;

  --font-small: 0.875rem;
  --font-body: 1rem;
  --font-large: 1.25rem;

  --line-body: 1.7;
  --line-heading: 1.2;
}

body {
  font-family: var(--font-primary);
  font-size: var(--font-body);
  line-height: var(--line-body);
  color: var(--text-color);
}

h1,
h2,
h3 {
  color: var(--heading-color);
  font-weight: 700;
  line-height: var(--line-heading);
}

h1 {
  font-size: clamp(2rem, 5vw, 4rem);
  letter-spacing: -1px;
}

h2 {
  font-size: clamp(1.5rem, 3vw, 2.5rem);
}

h3 {
  font-size: 1.5rem;
}

small {
  font-size: var(--font-small);
}

.lead {
  font-size: var(--font-large);
  line-height: 1.6;
}
```

---

## 🎯 Final Revision Checklist

- [ ] I understand `font-family` and fallback fonts.
- [ ] I can control `font-size` and `font-weight`.
- [ ] I understand `font-style` and `font-variant`.
- [ ] I can improve readability using `line-height`.
- [ ] I understand `letter-spacing` and `word-spacing`.
- [ ] I can align and decorate text.
- [ ] I can use `text-transform` and `text-indent`.
- [ ] I can apply `text-shadow`.
- [ ] I understand `white-space` behavior.
- [ ] I can create `text-overflow: ellipsis`.
- [ ] I can handle long URLs and words.
- [ ] I can load web fonts and Google Fonts.
- [ ] I can build a reusable typography system.

---

**Practice the problems yourself first, then compare your solutions with the examples.**
