# 🎨 13. CSS Border Width and Color

> **Summary:** `border-width` sets the thickness of an element's border (keywords or lengths), and `border-color` sets its hue—both require a visible `border-style` and follow clockwise `top right bottom left` ordering.

## 📚 Table of Contents
- [1. What is Border Width?](#1-what-is-border-width)
- [2. Syntax](#2-syntax)
- [3. Border Width Example](#3-border-width-example)
- [4. Available Width Values](#4-available-width-values)
- [5. Different Side Widths](#5-different-side-widths)
- [6. What is Border Color?](#6-what-is-border-color)
- [7. Different Side Colors](#7-different-side-colors)
- [8. সহজ বাংলা Explanation](#8-সহজ-বাংলা-explanation)
- [9. Real-world Use Cases](#9-real-world-use-cases)
- [10. Common Mistakes](#10-common-mistakes)
- [11. Interview Questions](#11-interview-questions)
- [12. Practice Problems](#12-practice-problems)

---

## 1. What is Border Width?

The `border-width` property controls the thickness of an element's border.

## 2. Syntax

```css
selector {
    border-width: value;
}
```

## 3. Border Width Example

```css
.box {
    border-style: solid;
    border-width: 3px;
}
```

## 4. Available Width Values

```css
.thin {
    border: thin solid black;
}

.medium {
    border: medium solid black;
}

.thick {
    border: thick solid black;
}
```

You can also use CSS length values such as `1px`, `2px`, or `5px`.

## 5. Different Side Widths

```css
.box {
    border-style: solid;
    border-width: 2px 4px 6px 8px;
}
```

Order: top, right, bottom, left.

## 6. What is Border Color?

The `border-color` property sets the color of an element's border.

```css
.box {
    border-style: solid;
    border-width: 3px;
    border-color: blue;
}
```

## 7. Different Side Colors

```css
.box {
    border-style: solid;
    border-width: 3px;

    border-color: red blue green orange;
}
```

Order: top, right, bottom, left.

## 8. সহজ বাংলা Explanation

- `border-width`: border কতটা মোটা হবে।
- `border-color`: border-এর রং কী হবে।
- Visible border পেতে `border-style`-ও প্রয়োজন।

## 9. Real-world Use Cases

- Input field outlines.
- Card borders.
- Button borders.
- Table borders.

## 10. Common Mistakes

- `border-style` না দিয়ে width ও color সেট করা।
- Four-value order ভুল করা।
- অতিরিক্ত মোটা border ব্যবহার করা।

## 11. Interview Questions

**Q1. What does `border-width` control?**  
It controls the thickness of an element's border sides using keywords (`thin`, `medium`, `thick`) or CSS lengths (`px`, `rem`, etc.).

**Q2. How do you change border color?**  
Use `border-color` (or side-specific properties like `border-top-color` or the `border` shorthand) with a valid CSS color value.

**Q3. What is the order of four border values?**  
Clockwise starting from the top: `top`, `right`, `bottom`, `left`.

## 12. Practice Problems

1. Create a `2px solid red` border.
2. Apply different border widths to four sides.
3. Apply four different border colors.
