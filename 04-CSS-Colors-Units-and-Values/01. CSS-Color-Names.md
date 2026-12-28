# 01. CSS Color Names

## 📚 Table of Contents
- [What are CSS Color Names?](#what-are-css-color-names)
- [সহজ বাংলা Explanation](#সহজ-বাংলা-explanation)
- [Why Use Named Colors?](#why-use-named-colors)
- [Syntax](#syntax)
- [Code Examples](#code-examples)
- [Expected Output](#expected-output)
- [Common Color Names](#common-color-names)
- [Common Mistakes](#common-mistakes)
- [Interview Questions](#interview-questions)
- [Practice Problems](#practice-problems)
- [Summary](#summary)

---

## What are CSS Color Names?

CSS supports predefined color names such as `red`, `blue`, `green`, `black`, and `white`.  
These names represent specific colors that can be used in CSS properties.

### সহজ বাংলা Explanation
CSS-এ অনেক color-এর জন্য predefined নাম আছে। যেমন `red`, `blue`, `white`।  
Color code না লিখেও এই নাম ব্যবহার করে element-এর color নির্ধারণ করা যায়।

---

## Why Use Named Colors?
- Easy to read
- Beginner-friendly
- Useful for quick examples
- Suitable for simple color demonstrations

---

## Syntax

```css
selector {
  color: red;
  background-color: blue;
}
```

---

## Code Examples

### HTML
```html
<h1>Welcome to CSS</h1>
<p>Learn CSS colors.</p>
```

### CSS
```css
h1 {
  color: blue;
}

p {
  color: green;
  background-color: lightyellow;
}
```

### Expected Output
- Heading text appears **blue**.
- Paragraph text appears **green**.
- Paragraph background appears **light yellow**.

---

## Common Color Names

| Color Name | Example |
| :--- | :--- |
| `red` | `color: red;` |
| `blue` | `color: blue;` |
| `green` | `color: green;` |
| `black` | `color: black;` |
| `white` | `color: white;` |
| `orange` | `color: orange;` |
| `purple` | `color: purple;` |
| `gray` | `color: gray;` |
| `pink` | `color: pink;` |
| `tomato` | `color: tomato;` |
| `gold` | `color: gold;` |
| `coral` | `color: coral;` |

---

## Common Mistakes
- Writing an unsupported color name.
- Using a named color when a precise brand color is required.
- Forgetting that text and background colors need sufficient contrast.

---

## Interview Questions

**Q1. What are CSS named colors?**  
They are predefined color keywords supported by CSS.

**Q2. Give five examples of named colors.**  
Red, blue, green, black, and white.

**Q3. Are named colors suitable for every design?**  
Not always. HEX, RGB, and HSL provide more precise color control.

---

## Practice Problems

1. Create a heading using `blue`.
2. Set a paragraph background to `lightyellow`.
3. Create a card using `white` and a page background using `gray`.
4. Experiment with `tomato`, `coral`, and `gold`.

---

## Summary

CSS named colors are easy-to-use predefined color keywords. They are helpful for learning and quick styling, but more precise color formats are useful in professional designs.
