# 🎨 01. CSS Background Color

> **Summary:** `background-color` sets a solid backdrop behind an HTML element (across its content, padding, and—unless clipped—border areas) using named colors, HEX, RGB/RGBA, or HSL/HSLA values.

## 📚 Table of Contents
- [1. What is Background Color?](#1-what-is-background-color)
- [2. Why Do We Use It?](#2-why-do-we-use-it)
- [3. Syntax](#3-syntax)
- [4. Example](#4-example)
- [5. Expected Output](#5-expected-output)
- [6. Different Color Formats](#6-different-color-formats)
- [7. সহজ বাংলা Explanation](#7-সহজ-বাংলা-explanation)
- [8. Real-world Use Cases](#8-real-world-use-cases)
- [9. Common Mistakes](#9-common-mistakes)
- [10. Interview Questions](#10-interview-questions)
- [11. Practice Problems](#11-practice-problems)

---

## 1. What is Background Color?

The `background-color` property sets the background color of an HTML element.

## 2. Why Do We Use It?

- To make sections visually different.
- To highlight buttons and cards.
- To improve readability.
- To create page themes.

## 3. Syntax

```css
selector {
    background-color: color;
}
```

## 4. Example

### HTML
```html
<div class="card">
    <h2>Hello CSS</h2>
    <p>Learning background color.</p>
</div>
```

### CSS
```css
.card {
    background-color: lightblue;
    padding: 20px;
}
```

## 5. Expected Output

A card with a light-blue background containing a heading and paragraph.

## 6. Different Color Formats

```css
.box1 { background-color: red; }
.box2 { background-color: #3498db; }
.box3 { background-color: rgb(52, 152, 219); }
.box4 { background-color: hsl(204, 70%, 53%); }
```

## 7. সহজ বাংলা Explanation

- `background-color` কোনো element-এর পেছনের রং পরিবর্তন করে।
- এখানে `lightblue` হলো background color value।

## 8. Real-world Use Cases

- Website sections.
- Navigation bars.
- Cards.
- Buttons.
- Hero sections.

## 9. Common Mistakes

- `color` এবং `background-color` গুলিয়ে ফেলা।
- Invalid color value ব্যবহার করা।
- Text ও background-এর মধ্যে যথেষ্ট contrast না রাখা।

## 10. Interview Questions

**Q1. What is `background-color`?**  
A CSS property that sets the solid background color of an element.

**Q2. Which CSS color formats can be used?**  
Named colors, HEX (`#rrggbb` / `#rgba`), `rgb()` / `rgba()`, and `hsl()` / `hsla()`.

**Q3. What is the difference between `color` and `background-color`?**  
`color` sets the foreground (text/icon) color, whereas `background-color` sets the color behind the element.

## 11. Practice Problems

1. Create a page with a light-gray background.
2. Create three cards with different background colors.
3. Create a button with a custom background color.
