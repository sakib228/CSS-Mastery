# 🏋️ 13. CSS Display and Layout Practice

> **Summary:** Hands-on workbook for Phase 07, covering 21 progressive tasks (display modes, visibility, float/clear, overflow, and multi-column layout), a responsive Newspaper Article mini project, challenge tasks, and a self-assessment checklist before CSS Positioning and Z-Index.

## 📚 Table of Contents
- [1. Practice Goals](#1-practice-goals)
- [2. Basic Practice](#2-basic-practice)
- [3. Intermediate Practice](#3-intermediate-practice)
- [4. Float and Clear Practice](#4-float-and-clear-practice)
- [5. Overflow Practice](#5-overflow-practice)
- [6. Multi-Column Practice](#6-multi-column-practice)
- [7. Mini Project — Newspaper Article Layout](#7-mini-project--newspaper-article-layout)
- [8. Challenge Tasks](#8-challenge-tasks)
- [9. Final Self-Assessment](#9-final-self-assessment)
- [Final Goal](#final-goal)

---

## 1. Practice Goals

এই practice file-এর মাধ্যমে তুমি শিখবে:
- `display` property ব্যবহার করতে।
- `block`, `inline` এবং `inline-block` compare করতে।
- Element hide/show করতে।
- `float` এবং `clear` ব্যবহার করতে।
- `overflow` control করতে।
- Multi-column layout তৈরি করতে।

---

## 2. Basic Practice

### Task 01 — Block Elements
Create three boxes.
- **Width:** `200px`
- **Height:** `100px`
- Different background colors
- `15px` margin

### Task 02 — Inline Elements
Create five `<span>` elements.
- Different background colors
- Padding
- Text should flow naturally

### Task 03 — Inline-Block
Create four boxes using `display: inline-block`.
- **Width:** `150px`
- **Height:** `100px`
- Add margin and padding
- Align them at the top (`vertical-align: top`)

### Task 04 — Display None
Create a box and hide it using `display: none;`. Observe what happens to the layout space.

### Task 05 — Visibility Hidden
Hide another box using `visibility: hidden;`. Compare its layout with Task 04.

---

## 3. Intermediate Practice

### Task 06 — Display Comparison
Create the same element three times and apply:
- `display: block;`
- `display: inline;`
- `display: inline-block;`

Observe:
- New line behavior
- Width and height
- Margin and padding
- Wrapping behavior

### Task 07 — Show and Hide
Create a button that toggles a message using JavaScript.
- Initially hidden
- Click button to show
- Click again to hide

---

## 4. Float and Clear Practice

### Task 08 — Float Left
Create an article with an image on the left and text wrapping around it.

### Task 09 — Float Right
Move the image to the right side.

### Task 10 — Clear Both
Add a footer below a floated image and use `clear: both`.

### Task 11 — Flow Root
Create a container with floated children and apply:

```css
.container {
  display: flow-root;
}
```

Observe how the container contains its floats.

---

## 5. Overflow Practice

### Task 12 — Overflow Visible
Create a fixed-size box with long content and `overflow: visible;`.

### Task 13 — Overflow Hidden
Apply `overflow: hidden;` and observe clipped content.

### Task 14 — Overflow Scroll
Apply `overflow: scroll;`.

### Task 15 — Overflow Auto
Apply `overflow: auto;`.

### Task 16 — Horizontal Overflow
Create a horizontal scrolling container:

```css
.container {
  overflow-x: auto;
}
```

---

## 6. Multi-Column Practice

### Task 17 — Two Columns
```css
.article {
  column-count: 2;
}
```

### Task 18 — Three Columns
```css
.article {
  column-count: 3;
}
```

### Task 19 — Column Gap
```css
.article {
  column-gap: 30px;
}
```

### Task 20 — Column Rule
```css
.article {
  column-rule: 1px solid #ccc;
}
```

### Task 21 — Responsive Columns
Use media queries to change the number of columns based on viewport width.

---

## 7. Mini Project — Newspaper Article Layout

### Project Goal
Create a simple newspaper-style article webpage using CSS Multi-column Layout.

### Requirements
- **HTML Structure:** Header, navigation, main content, article title, article image, article paragraphs, footer.
- **CSS Requirements:** Semantic HTML, multi-column article (`column-count`, `column-gap`, `column-rule`), responsive breakpoints, readable typography, and proper spacing.

### Starter HTML

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Newspaper Layout</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <header>
    <h1>Daily News</h1>
  </header>

  <nav aria-label="Main navigation">
    <a href="#">Home</a>
    <a href="#">Technology</a>
    <a href="#">Education</a>
  </nav>

  <main>
    <article>
      <h2>Technology and the Future</h2>

      <div class="article-content">
        <p>
          Technology continues to change the way people
          communicate, learn, and work.
        </p>

        <p>
          Modern web development provides tools that allow
          developers to build interactive and responsive websites.
        </p>

        <p>
          CSS is an important technology for creating attractive
          and user-friendly interfaces.
        </p>

        <p>
          Developers should understand the fundamentals of layout
          before moving into advanced techniques.
        </p>
      </div>
    </article>
  </main>

  <footer>
    <p>&copy; 2026 Daily News</p>
  </footer>

</body>
</html>
```

### Starter CSS

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  line-height: 1.7;
}

header,
nav,
footer {
  padding: 20px;
  text-align: center;
}

header {
  background-color: #222;
  color: white;
}

nav {
  background-color: #eee;
}

nav a {
  display: inline-block;
  margin: 0 10px;
  color: #222;
  text-decoration: none;
}

main {
  width: min(100% - 40px, 1100px);
  margin: 40px auto;
}

.article-content {
  column-count: 3;
  column-gap: 30px;
  column-rule: 1px solid #ddd;
}

footer {
  background-color: #222;
  color: white;
}

@media (max-width: 768px) {
  .article-content {
    column-count: 2;
  }
}

@media (max-width: 480px) {
  .article-content {
    column-count: 1;
  }
}
```

### Expected Output
- Dark header and navigation links.
- Article heading with a 3-column layout on wide screens, 2 columns on medium screens (`<= 768px`), and 1 column on narrow screens (`<= 480px`).
- Footer anchored at the bottom.

---

## 8. Challenge Tasks

Complete these without copying the previous examples:
1. Build a layout using block elements only.
2. Recreate it using `inline-block` and compare both versions.
3. Build an article with a floated image and ensure the footer clears the float.
4. Build an overflow demonstration page.
5. Build a responsive multi-column article.
6. Explain when to use Flexbox instead of `float`.
7. Explain when to use Grid instead of multi-column layout.
8. Inspect the layout using browser DevTools.

---

## 9. Final Self-Assessment

- [ ] I understand CSS layout.
- [ ] I understand normal flow.
- [ ] I can identify block elements.
- [ ] I can identify inline elements.
- [ ] I understand `inline-block`.
- [ ] I understand `display: none`.
- [ ] I understand `visibility`.
- [ ] I can use `float`.
- [ ] I can use `clear`.
- [ ] I understand `overflow`.
- [ ] I can create multi-column layouts.
- [ ] I can use `column-count` and `column-gap`.
- [ ] I completed the newspaper mini project.
- [ ] I can explain the difference between Flexbox, Grid, and Multi-column Layout.

## Final Goal

After completing these exercises, I should be able to understand how CSS display and layout fundamentals work and apply them to practical webpage layouts.

**Next Phase:** CSS Positioning and Z-Index.
