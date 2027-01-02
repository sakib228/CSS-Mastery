# 👁️ 07. CSS Visibility Property

> **Summary:** `visibility` controls whether an element is rendered visually (`visible`, `hidden`, or context-sensitive `collapse`)—keeping the element's layout space intact in normal flow, unlike `display: none`.

## 📚 Table of Contents
- [1. What Is Visibility?](#1-what-is-visibility)
- [2. Visibility Values](#2-visibility-values)
- [3. Visibility Hidden](#3-visibility-hidden)
- [4. Visibility Visible](#4-visibility-visible)
- [5. Display None vs Visibility Hidden](#5-display-none-vs-visibility-hidden)
- [6. Code Example](#6-code-example)
- [7. Use Cases](#7-use-cases)
- [8. Common Mistakes](#8-common-mistakes)
- [9. Interview Questions](#9-interview-questions)
- [10. Practice Problems](#10-practice-problems)
- [Quick Revision](#quick-revision)

---

## 1. What Is Visibility?

**English Explanation:**  
The CSS `visibility` property controls whether an element is visually visible while generally preserving its layout space.

**সহজ বাংলা Explanation:**  
`visibility` দিয়ে element দেখা যাবে কি না তা control করা যায়। তবে `visibility: hidden` দিলে element-এর জায়গা layout-এ থেকে যায়।

## 2. Visibility Values

| Value | Meaning |
| :--- | :--- |
| `visible` | Element is visible. |
| `hidden` | Element is hidden but its layout space is preserved. |
| `collapse` | Has special behavior, mainly for table rows, columns, and some other layout contexts. |

## 3. Visibility Hidden

```css
.box {
  visibility: hidden;
}
```

The element:
- Is not visually visible.
- Keeps its layout space.
- Is normally removed from the accessibility tree.
- Cannot be interacted with as a visible control.

## 4. Visibility Visible

```css
.box {
  visibility: visible;
}
```

This makes the element visible.

## 5. Display None vs Visibility Hidden

### Display None

```css
.box {
  display: none;
}
```

No layout space is reserved.

### Visibility Hidden

```css
.box {
  visibility: hidden;
}
```

The layout space is preserved.

## 6. Code Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Visibility Example</title>

  <style>
    .box {
      width: 150px;
      padding: 20px;
      margin: 10px;
      display: inline-block;
      background-color: lightblue;
    }

    .hidden {
      visibility: hidden;
    }
  </style>
</head>
<body>

  <h1>Visibility Example</h1>

  <div class="box">First Box</div>
  <div class="box hidden">Second Box</div>
  <div class="box">Third Box</div>

</body>
</html>
```

**Expected Output:**  
Three positions will remain in the layout, but the second box will not be visible.

## 7. Use Cases

- Temporarily hide content while preserving layout.
- Create visual transitions.
- Hide elements without shifting nearby elements.
- Control visual visibility through JavaScript.

**Example:**

```js
const box = document.querySelector(".box");

box.style.visibility = "hidden";
```

## 8. Common Mistakes

- Assuming hidden elements do not occupy space.
- Confusing `visibility` with `opacity`.
- Assuming `visibility: hidden` is the same as removing an element from the DOM.
- Forgetting that `collapse` has special context-dependent behavior.

## 9. Interview Questions

**Q1. What is the `visibility` property?**  
A CSS property that controls whether a box is painted visually (`visible`, `hidden`, or `collapse`) while keeping its layout footprint in normal flow.

**Q2. What does `visibility: hidden` do?**  
It conceals the element visually so it cannot be seen or interacted with as a visible control, while leaving its reserved space intact.

**Q3. Does hidden visibility preserve layout space?**  
Yes—surrounding elements do not shift to fill the gap.

**Q4. What is the difference between `display: none` and `visibility: hidden`?**  
`display: none` removes the element's layout box entirely (no space reserved), whereas `visibility: hidden` keeps the layout box and reserves its space.

**Q5. What does `visibility: collapse` do?**  
It hides table rows/columns/groups without reserving their space (similar to collapsing them), and behaves like `hidden` in many non-table boxes.

**Q6. Can JavaScript change `visibility`?**  
Yes—by toggling a class or updating `element.style.visibility` (for example, to `"visible"` or `"hidden"`).

## 10. Practice Problems

1. Create three boxes.
2. Hide the second box using `visibility`.
3. Compare it with `display: none`.
4. Change visibility using JavaScript.
5. Test the `collapse` value on a table row.

## Quick Revision

- `visibility` controls visual visibility.
- `hidden` preserves layout space.
- `visible` shows the element.
- `collapse` has special behavior.
- It is different from `display: none`.
