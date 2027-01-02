# 🧩 05. CSS Inline-Block

> **Summary:** `display: inline-block` keeps elements in horizontal inline flow while giving each one a block-like box that accepts `width`, `height`, padding, borders, and margins—subject to HTML whitespace gaps and `vertical-align`.

## 📚 Table of Contents
- [1. What Is Inline-Block?](#1-what-is-inline-block)
- [2. Why Use Inline-Block?](#2-why-use-inline-block)
- [3. Characteristics](#3-characteristics)
- [4. Inline vs Block vs Inline-Block](#4-inline-vs-block-vs-inline-block)
- [5. Code Example](#5-code-example)
- [6. Practical Use Cases](#6-practical-use-cases)
- [7. Common Mistakes](#7-common-mistakes)
- [8. Interview Questions](#8-interview-questions)
- [9. Practice Problems](#9-practice-problems)
- [Quick Revision](#quick-revision)

---

## 1. What Is Inline-Block?

**English Explanation:**  
`inline-block` makes an element participate in inline flow while generating a block-like box that supports width and height.

**সহজ বাংলা Explanation:**  
Inline-block এমন একটি display value, যার element inline-এর মতো পাশাপাশি থাকে, আবার block-এর মতো width, height, padding এবং margin control করা যায়।

## 2. Why Use Inline-Block?

- Display boxes side by side.
- Set explicit width and height.
- Create small navigation items.
- Create badges and labels.
- Build simple card layouts.
- Control spacing without using Flexbox.

## 3. Characteristics

- Participates in inline flow.
- Can appear beside other inline-level content.
- Supports `width` and `height`.
- Supports padding and borders.
- Can wrap to another line when space is insufficient.
- Aligns according to the inline formatting context.

## 4. Inline vs Block vs Inline-Block

| Feature | Block | Inline | Inline-Block |
| :--- | :--- | :--- | :--- |
| Starts new line | Usually yes. | No. | No. |
| Width and height | Yes. | Not normally for non-replaced inline boxes. | Yes. |
| Appears side by side | Not by default. | Yes. | Yes. |
| Padding | Yes. | Yes, with inline layout nuances. | Yes. |
| Margin | Yes. | Horizontal margins affect inline flow; vertical margins do not behave like block margins. | Yes. |

## 5. Code Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Inline Block</title>

  <style>
    .box {
      display: inline-block;
      width: 150px;
      height: 100px;
      padding: 15px;
      margin: 10px;
      background-color: lightblue;
      border: 2px solid steelblue;
      vertical-align: top;
    }
  </style>
</head>
<body>

  <h1>Inline-Block Example</h1>

  <div class="box">Box One</div>
  <div class="box">Box Two</div>
  <div class="box">Box Three</div>

</body>
</html>
```

**Expected Output:**  
Three boxes will appear side by side when enough horizontal space is available. If the available space becomes insufficient, one or more boxes may move to the next line.

## 6. Practical Use Cases

### Navigation Items

```html
<nav>
  <a class="nav-link" href="/">Home</a>
  <a class="nav-link" href="/about.html">About</a>
  <a class="nav-link" href="/contact.html">Contact</a>
</nav>
```

```css
.nav-link {
  display: inline-block;
  padding: 10px 15px;
  background-color: #222;
  color: white;
  text-decoration: none;
}
```

### Small Labels

```html
<span class="badge">New</span>
<span class="badge">Popular</span>
```

```css
.badge {
  display: inline-block;
  padding: 5px 10px;
  background-color: orange;
  border-radius: 5px;
}
```

## 7. Common Mistakes

- Confusing `inline-block` with `block`.
- Forgetting that `inline-block` elements can wrap.
- Ignoring whitespace between `inline-block` elements in HTML.
- Expecting equal-height rows automatically.
- Using `inline-block` for complex layouts better suited to Flexbox or Grid.

### Whitespace Issue

HTML whitespace between `inline-block` elements can create visible gaps.

```html
<div class="box">One</div>
<div class="box">Two</div>
```

The gap may appear because whitespace between the elements participates in inline layout.

## 8. Interview Questions

**Q1. What is `inline-block`?**  
A CSS display value that keeps an element inside inline line flow while giving it a rectangular box that honors `width`, `height`, padding, borders, and margins.

**Q2. What is the difference between `inline` and `inline-block`?**  
Non-replaced `inline` elements ignore explicit `width`/`height` and have vertical margin/line-box quirks, whereas `inline-block` elements accept explicit dimensions and full box-model margins.

**Q3. Can `inline-block` elements have width and height?**  
Yes—both `width` and `height` apply directly to their boxes.

**Q4. Do `inline-block` elements start on a new line?**  
No—they sit alongside neighboring inline content until line space runs out and forces wrapping.

**Q5. Why does whitespace appear between `inline-block` elements?**  
Because line breaks, spaces, or tabs between sibling elements in HTML collapse into a single space glyph inside the inline formatting context.

**Q6. When should we use Flexbox instead of `inline-block`?**  
When you need reliable alignment, gap control without HTML whitespace hacks, equal-height columns, or flexible wrapping/reordering.

## 9. Practice Problems

1. Create three `inline-block` boxes.
2. Give each box a width and height.
3. Add padding and margin.
4. Create navigation links using `inline-block`.
5. Create badge components.
6. Observe what happens when the viewport becomes smaller.
7. Compare the result with Flexbox.

## Quick Revision

- `inline-block` combines inline flow with block-like sizing.
- Width and height can be applied.
- Elements can appear side by side.
- They can wrap when space is insufficient.
- Flexbox and Grid are better choices for many complex layouts.
