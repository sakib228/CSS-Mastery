# 📦 10. CSS Overflow Layout

> **Summary:** `overflow` controls what happens when content exceeds an element's box—ranging from unrestricted painting (`visible`) and clipping (`hidden` / `clip`) to on-demand or always-present scrollbars (`auto` / `scroll`).

## 📚 Table of Contents
- [1. What Is Overflow?](#1-what-is-overflow)
- [2. Why Overflow Happens](#2-why-overflow-happens)
- [3. Overflow Values](#3-overflow-values)
- [4. Overflow Visible](#4-overflow-visible)
- [5. Overflow Hidden](#5-overflow-hidden)
- [6. Overflow Scroll](#6-overflow-scroll)
- [7. Overflow Auto](#7-overflow-auto)
- [8. Overflow X and Y](#8-overflow-x-and-y)
- [9. Code Example](#9-code-example)
- [10. Common Mistakes](#10-common-mistakes)
- [11. Interview Questions](#11-interview-questions)
- [12. Practice Problems](#12-practice-problems)
- [Quick Revision](#quick-revision)

---

## 1. What Is Overflow?

**English Explanation:**  
Overflow occurs when content is larger than the space available inside an element's box. The CSS `overflow` property controls how overflowing content is handled.

**সহজ বাংলা Explanation:**  
কোনো box-এর ভিতরের content যদি box-এর available জায়গার চেয়ে বড় হয়, তখন সেটাকে Overflow বলে। CSS `overflow` দিয়ে সেই extra content কীভাবে handle হবে তা control করা যায়।

## 2. Why Overflow Happens

Overflow can happen when:
- Content is too large.
- Width is too small.
- Height is fixed.
- Text contains long unbreakable words.
- Images exceed container dimensions.
- Child elements have larger dimensions than their parent.

## 3. Overflow Values

| Value | Behavior |
| :--- | :--- |
| `visible` | Content can overflow visibly. |
| `hidden` | Overflowing content is clipped. |
| `clip` | Overflow is clipped without creating a scroll container. |
| `scroll` | Creates scrolling mechanisms even when content may fit. |
| `auto` | Browser provides scrolling when needed. |

## 4. Overflow Visible

This is the initial value.

```css
.box {
  overflow: visible;
}
```

Content may paint outside the element's box.

## 5. Overflow Hidden

```css
.box {
  overflow: hidden;
}
```

Overflowing content is clipped and not available through scrolling on that box.

## 6. Overflow Scroll

```css
.box {
  overflow: scroll;
}
```

The box provides scrolling mechanisms, even when content does not currently overflow.

## 7. Overflow Auto

```css
.box {
  overflow: auto;
}
```

Scrolling mechanisms are provided when needed.

## 8. Overflow X and Y

You can control horizontal and vertical overflow separately.

```css
.box {
  overflow-x: auto;
  overflow-y: hidden;
}
```

- `overflow-x`: Controls horizontal overflow.
- `overflow-y`: Controls vertical overflow.

**Note:** When one axis uses certain values, the computed behavior of the other axis can be affected by CSS overflow rules.

## 9. Code Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>CSS Overflow</title>

  <style>
    .container {
      width: 300px;
      height: 120px;
      padding: 10px;
      border: 2px solid black;
      margin-bottom: 20px;
    }

    .visible {
      overflow: visible;
    }

    .hidden {
      overflow: hidden;
    }

    .scroll {
      overflow: scroll;
    }

    .auto {
      overflow: auto;
    }
  </style>
</head>
<body>

  <h1>CSS Overflow Examples</h1>

  <h2>Visible</h2>
  <div class="container visible">
    This is a long content example to demonstrate how content can overflow outside the container.
  </div>

  <h2>Hidden</h2>
  <div class="container hidden">
    This is a long content example to demonstrate how overflowing content gets clipped.
  </div>

  <h2>Scroll</h2>
  <div class="container scroll">
    This is a long content example to demonstrate scrolling behavior inside a container.
  </div>

  <h2>Auto</h2>
  <div class="container auto">
    This is a long content example to demonstrate automatic scrolling when required.
  </div>

</body>
</html>
```

**Expected Output:**
- `visible`: content can extend outside the box.
- `hidden`: overflowing content is clipped.
- `scroll`: scrolling is available.
- `auto`: scrolling appears when needed.

## 10. Common Mistakes

- Using `overflow: hidden` without checking clipped content.
- Forgetting to set a constrained size when testing overflow.
- Using `scroll` when `auto` would be better.
- Hiding content that keyboard users need.
- Confusing `overflow: hidden` and `overflow: clip`.
- Ignoring horizontal overflow on mobile.

## 11. Interview Questions

**Q1. What is `overflow`?**  
A CSS property that defines how content exceeding an element's padding/content box is clipped, painted, or scrolled.

**Q2. Why does overflow happen?**  
From fixed/narrow dimensions, oversized media or children, unbreakable strings, or mismatched flex/grid sizing constraints.

**Q3. What is the default `overflow` value?**  
`visible` (on both axes).

**Q4. What is the difference between `hidden` and `scroll`?**  
`hidden` clips overflow with no scroll UI, while `scroll` reserves/provides scrolling mechanisms even when content fits.

**Q5. What is the difference between `auto` and `scroll`?**  
`auto` shows scrollbars only when content actually overflows; `scroll` always enables scrolling tracks/controls.

**Q6. What are `overflow-x` and `overflow-y`?**  
Axis-specific overflow controls for horizontal (inline) and vertical (block) clipping or scrolling.

**Q7. What is `overflow: clip`?**  
A strict clipping mode that does not create a scroll container (and cannot be scrolled programmatically, unlike `hidden`).

**Q8. How can you prevent horizontal scrolling on mobile?**  
Use flexible sizing (`max-width: 100%`, responsive grids/flex wrapping, `overflow-wrap`), fix offending elements first, and apply `overflow-x: clip` (or `hidden`) on the root/wrapper only as a safeguard.

## 12. Practice Problems

1. Create a fixed-width and fixed-height box.
2. Add long content.
3. Test `visible`.
4. Test `hidden`.
5. Test `scroll`.
6. Test `auto`.
7. Create a horizontal scrolling container.
8. Test the result on a small viewport.

## Quick Revision

- Overflow occurs when content exceeds available space.
- `visible` allows content to paint outside the box.
- `hidden` clips overflow.
- `scroll` provides scrolling mechanisms.
- `auto` provides scrolling when necessary.
- `clip` clips without creating a scroll container.
