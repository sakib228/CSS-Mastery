# 📦 12. Outline

> **Summary:** An outline is a line drawn outside an element's border that does not participate in the Box Model, does not shift layout dimensions, and plays a key role in accessible keyboard focus indicators.

## 📚 Table of Contents
- [1. English Explanation](#1-english-explanation)
- [2. সহজ বাংলা Explanation](#2-সহজ-বাংলা-explanation)
- [3. Syntax](#3-syntax)
- [4. Outline Properties](#4-outline-properties)
- [5. Code Example](#5-code-example)
- [6. Expected Output](#6-expected-output)
- [7. Outline vs Border](#7-outline-vs-border)
- [8. Real-Life Use Cases](#8-real-life-use-cases)
- [9. Accessibility Note](#9-accessibility-note)
- [10. Common Mistakes](#10-common-mistakes)
- [11. Interview Questions](#11-interview-questions)
- [12. Practice Problems](#12-practice-problems)

---

## 1. English Explanation

An **outline** is a line drawn outside an element's border. Unlike a border, an outline does not take up space in the Box Model and usually does not affect the element's dimensions or layout.

## 2. সহজ বাংলা Explanation

- **Outline** হলো border-এর বাইরে আঁকা একটি রেখা।
- Border element-এর size-এর অংশ হতে পারে, কিন্তু outline জায়গা দখল করে না। তাই outline দিলে সাধারণত layout shift হয় না।

## 3. Syntax

```css
.box {
  outline: 3px solid red;
}
```

## 4. Outline Properties

```css
.box {
  outline-width: 3px;
  outline-style: solid;
  outline-color: blue;
  outline-offset: 5px;
}
```

`outline-offset` outline-কে border থেকে দূরে বা কাছে সরাতে পারে।

## 5. Code Example

### HTML
```html
<button class="btn">Click Me</button>
```

### CSS
```css
.btn {
  padding: 12px 24px;
  border: 2px solid navy;
  outline: 3px solid orange;
  outline-offset: 4px;
}
```

## 6. Expected Output

The button has a navy border and an orange outline outside it, separated by `4px`.

## 7. Outline vs Border

| Feature | Border | Outline |
| :--- | :--- | :--- |
| Box Model | Part of the Box Model | Not part of the Box Model |
| Dimensions | Can affect dimensions | Does not affect layout dimensions |
| Sides | Can style individual sides | Drawn around the outline shape |
| Background | Background is inside it | Drawn outside the border |

## 8. Real-Life Use Cases

- Keyboard focus indicators.
- Debugging element boundaries.
- Highlighting interactive controls.
- Accessibility-friendly focus styles.

## 9. Accessibility Note

Avoid removing focus outlines without providing a clear alternative.

```css
button:focus-visible {
  outline: 3px solid royalblue;
  outline-offset: 3px;
}
```

This helps keyboard users see which element is focused.

## 10. Common Mistakes

- Confusing `outline` with `border`.
- Removing focus styles without replacement.
- Assuming `outline` changes element width.

## 11. Interview Questions

**Q1. What is an outline?**  
A line drawn outside an element's border.

**Q2. Does `outline` affect layout dimensions?**  
No, it does not take up space in the Box Model.

**Q3. What is `outline-offset`?**  
It controls the distance between the border and outline.

## 12. Practice Problems

1. Add an outline to a button.
2. Create a `:focus-visible` outline for keyboard navigation.
3. Explain the difference between `border` and `outline`.
