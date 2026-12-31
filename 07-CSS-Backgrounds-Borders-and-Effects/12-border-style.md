# 🎨 12. CSS Border Style

> **Summary:** `border-style` sets the line appearance around an element's box (`none`, `solid`, `dotted`, `dashed`, `double`, 3D styles, or `hidden`), and must be set to a visible style before borders render.

## 📚 Table of Contents
- [1. What is Border Style?](#1-what-is-border-style)
- [2. Syntax](#2-syntax)
- [3. Common Values](#3-common-values)
- [4. Example](#4-example)
- [5. Different Styles](#5-different-styles)
- [6. Different Sides](#6-different-sides)
- [7. সহজ বাংলা Explanation](#7-সহজ-বাংলা-explanation)
- [8. Real-world Use Cases](#8-real-world-use-cases)
- [9. Common Mistakes](#9-common-mistakes)
- [10. Interview Questions](#10-interview-questions)
- [11. Practice Problems](#11-practice-problems)

---

## 1. What is Border Style?

The `border-style` property defines the visual style of an element's border.

## 2. Syntax

```css
selector {
    border-style: value;
}
```

## 3. Common Values

| Value | Description |
| :--- | :--- |
| `none` | No borders. |
| `solid` | Single solid line. |
| `dotted` | Dotted line. |
| `dashed` | Dashed line. |
| `double` | Double line. |
| `groove` | 3D groove effect. |
| `ridge` | 3D ridge effect. |
| `inset` | Inset-style border. |
| `outset` | Outset-style border. |
| `hidden` | Hidden border. |

## 4. Example

```css
.box {
    width: 200px;
    padding: 20px;
    border-style: solid;
}
```

## 5. Different Styles

```css
.solid {
    border-style: solid;
}

.dotted {
    border-style: dotted;
}

.dashed {
    border-style: dashed;
}

.double {
    border-style: double;
}
```

## 6. Different Sides

```css
.box {
    border-top-style: solid;
    border-right-style: dashed;
    border-bottom-style: dotted;
    border-left-style: double;
}
```

## 7. সহজ বাংলা Explanation

- `border-style` দিয়ে element-এর চারপাশের border কেমন হবে তা নির্ধারণ করা হয়। যেমন `solid`, `dashed` বা `dotted`।
- **Important:** `border-style: none` থাকলে border দেখা যাবে না।

## 8. Real-world Use Cases

- Card outlines.
- Form input borders.
- Section separators.
- Decorative UI elements.

## 9. Common Mistakes

- শুধু `border-width` দেওয়া, কিন্তু visible border style না দেওয়া।
- `none` এবং `hidden`-এর পার্থক্য উপেক্ষা করা।
- অপ্রয়োজনীয়ভাবে অনেক border style ব্যবহার করা।

## 10. Interview Questions

**Q1. What is `border-style`?**  
A CSS property that specifies the line style for an element's four borders (or individual sides via `border-*-style`).

**Q2. Name five border styles.**  
`solid`, `dashed`, `dotted`, `double`, and `groove` (plus `ridge`, `inset`, `outset`, `none`, and `hidden`).

**Q3. What is the difference between `solid` and `dashed`?**  
`solid` draws a continuous unbroken line, whereas `dashed` draws a series of short dashes.

## 11. Practice Problems

1. Create a solid border.
2. Create a dotted border.
3. Apply different border styles to four sides.
