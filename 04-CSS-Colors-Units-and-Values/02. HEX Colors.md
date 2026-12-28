# 02. HEX Colors

## 📚 Table of Contents
- [What is a HEX Color?](#what-is-a-hex-color)
- [সহজ বাংলা Explanation](#সহজ-বাংলা-explanation)
- [HEX Color Structure](#hex-color-structure)
- [Syntax](#syntax)
- [Code Examples](#code-examples)
- [Expected Output](#expected-output)
- [Short HEX Notation](#short-hex-notation)
- [HEX with Alpha](#hex-with-alpha)
- [Common Mistakes](#common-mistakes)
- [Interview Questions](#interview-questions)
- [Practice Problems](#practice-problems)
- [Summary](#summary)

---

## What is a HEX Color?

HEX is a hexadecimal color format used in CSS to represent colors using red, green, and blue channel values.

### সহজ বাংলা Explanation
HEX color হলো `#` দিয়ে শুরু হওয়া একটি color code।  
সাধারণ HEX color-এ ছয়টি hexadecimal digit থাকে। প্রথম দুইটি red, পরের দুইটি green, এবং শেষ দুইটি blue channel নির্ধারণ করে।

---

## HEX Color Structure

```text
#RRGGBB

RR = Red
GG = Green
BB = Blue
```

Each pair ranges from `00` to `FF`.

| HEX | Meaning |
| :--- | :--- |
| `00` | Minimum intensity |
| `FF` | Maximum intensity |

---

## Syntax

```css
selector {
  color: #ff0000;
  background-color: #0000ff;
}
```

---

## Code Examples

### HTML
```html
<h1>HEX Colors</h1>
<div class="card">CSS Color Practice</div>
```

### CSS
```css
h1 {
  color: #ff0000;
}

.card {
  color: #ffffff;
  background-color: #000000;
}
```

### Expected Output
- Heading is **red**.
- Card background is **black**.
- Card text is **white**.

---

## Short HEX Notation

When each pair has identical digits, a six-digit HEX code can be shortened to three digits.

```css
color: #ffffff;
color: #fff;
```
Both represent **white**.

```css
color: #000000;
color: #000;
```
Both represent **black**.

---

## HEX with Alpha

Eight-digit HEX notation includes alpha transparency.

```text
#RRGGBBAA
```

### Example
```css
.card {
  background-color: #ff000080;
}
```

This creates red with approximately 50% alpha transparency.

---

## Common Mistakes
- Forgetting the `#`.
- Writing invalid hexadecimal digits.
- Confusing the channel order.
- Assuming `#RGB` means red, green, and blue names rather than shorthand channel notation.
- Confusing six-digit HEX with eight-digit HEX.

---

## Interview Questions

**Q1. What does HEX mean in CSS?**  
It is a hexadecimal format for specifying color channels.

**Q2. What does `#RRGGBB` represent?**  
Red, green, and blue channels.

**Q3. What is the difference between `#fff` and `#ffffff`?**  
They represent the same white color.

---

## Practice Problems

1. Write HEX for black, white, and red.
2. Convert `#ffffff` into shorthand.
3. Create a green heading using HEX.
4. Try an eight-digit HEX color with alpha.

---

## Summary

HEX is a compact and popular way to specify precise CSS colors. Six-digit HEX represents RGB channels, while eight-digit HEX also includes alpha.
