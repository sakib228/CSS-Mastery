# 📦 03. Padding

> **Summary:** Padding is the inner spacing between an element's content and border; it extends the element's background and cannot be negative.

## 📚 Table of Contents
- [1. English Explanation](#1-english-explanation)
- [2. সহজ বাংলা Explanation](#2-সহজ-বাংলা-explanation)
- [3. Syntax](#3-syntax)
- [4. Individual Sides](#4-individual-sides)
- [5. Shorthand](#5-shorthand)
- [6. Code Example](#6-code-example)
- [7. Expected Output](#7-expected-output)
- [8. Real-Life Use Cases](#8-real-life-use-cases)
- [9. Common Mistakes](#9-common-mistakes)
- [10. Interview Questions](#10-interview-questions)
- [11. Practice Problems](#11-practice-problems)

---

## 1. English Explanation

**Padding** is the space between an element's content and its border. Padding increases the inner spacing of an element. It is part of the element's box, and its background extends through the padding area.

## 2. সহজ বাংলা Explanation

- **Padding** হলো content আর border-এর মাঝখানের ফাঁকা জায়গা।
- এটি element-এর ভেতরের spacing বাড়ায়। Padding দিলে content border থেকে দূরে সরে যায়।

## 3. Syntax

```css
.box {
  padding: 20px;
}
```

## 4. Individual Sides

```css
.box {
  padding-top: 10px;
  padding-right: 20px;
  padding-bottom: 30px;
  padding-left: 40px;
}
```

## 5. Shorthand

```css
.box {
  padding: 10px;                  /* All sides */
  padding: 10px 20px;             /* Top/Bottom, Left/Right */
  padding: 10px 20px 30px;         /* Top, Left/Right, Bottom */
  padding: 10px 20px 30px 40px;    /* Top, Right, Bottom, Left */
}
```

Remember: **TRBL** = Top, Right, Bottom, Left.

## 6. Code Example

### HTML
```html
<div class="card">
  Learn CSS
</div>
```

### CSS
```css
.card {
  background-color: lightblue;
  border: 2px solid navy;
  padding: 25px;
}
```

## 7. Expected Output

The text will have `25px` space on all sides before reaching the border, and the light-blue background will fill that padding area.

## 8. Real-Life Use Cases

- Card content spacing.
- Button inner spacing.
- Form input comfort.
- Navigation link spacing.

## 9. Common Mistakes

- Using `margin` when internal spacing is needed.
- Forgetting `padding` adds to the total width with `content-box`.
- Using negative `padding` (`padding` cannot be negative).

## 10. Interview Questions

**Q1. What is padding?**  
The space between content and border.

**Q2. Can padding be negative?**  
No, `padding` values cannot be negative.

**Q3. Does an element's background extend into padding?**  
Yes.

## 11. Practice Problems

1. Create a button with `10px` vertical and `20px` horizontal padding.
2. Give a card different padding on all four sides.
3. Calculate total width for a `200px` content box with `15px` padding on each side.
